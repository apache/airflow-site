---
title: "Cap metered API calls before dynamic task mapping in Airflow"
linkTitle: "Cap API calls before dynamic task mapping"
authors:
  - name: "Zhang Bo"
    github: "Mr-ZhangBo"
description: "Deduplicate lookup inputs and apply a per-run budget before Airflow expands metered API tasks."
tags: [Community, Tutorial]
date: "2026-12-03"
---

<!--
Licensed to the Apache Software Foundation (ASF) under one
or more contributor license agreements.  See the NOTICE file
distributed with this work for additional information
regarding copyright ownership.  The ASF licenses this file
to you under the Apache License, Version 2.0 (the
"License"); you may not use this file except in compliance
with the License.  You may obtain a copy of the License at

  http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an
"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
KIND, either express or implied.  See the License for the
specific language governing permissions and limitations
under the License.
-->

Dynamic Task Mapping lets a DAG turn a list of inputs into separate task instances. For a metered API, that list also describes how many lookups a run can start. If upstream discovery returns duplicates or a much bigger batch than expected, a preparatory task can make the request budget visible before any mapped lookup runs.

I maintain EasyDown, a paid API for retrieving media information from supported public posts. The [EasyDown API documentation](https://easydown.org/docs/en/api) illustrates a per-lookup use case. The example uses synthetic post IDs and a local function in place of an API request.

## Treat the mapping input as a plan

Use one input per lookup. Deduplicate by a stable ID before applying the limit. This sample preserves the first occurrence, so rerunning it with the same list gives the same ordering of mapped tasks. In a multi-platform workflow, use a provider-and-ID pair or another identifier whose scope matches your lookup semantics.

This DAG accepts a small list and a per-run limit as Params. The `plan_lookups` task checks the number of distinct posts before returning the list to `expand`. Raising `AirflowFailException` prevents the over-budget run from creating individual lookup tasks. An empty plan flows through normally and the mapped task is skipped.

Save this as `bounded_media_lookup.py`.

```python
from datetime import datetime, timezone

from airflow.sdk import Param, dag, get_current_context, task
from airflow.sdk.exceptions import AirflowFailException


@dag(
    dag_id="bounded_media_lookup",
    schedule=None,
    start_date=datetime(2026, 1, 1, tzinfo=timezone.utc),
    catchup=False,
    default_args={"retries": 0},
    params={
        "post_ids": Param(
            ["post-a", "post-a", "post-b"],
            type="array",
            items={"type": "string", "minLength": 1, "maxLength": 64},
            maxItems=100,
        ),
        "max_lookups": Param(2, type="integer", minimum=1, maximum=20),
    },
)
def bounded_media_lookup():
    @task
    def plan_lookups():
        params = get_current_context()["params"]
        ids = list(dict.fromkeys(params["post_ids"]))
        limit = params["max_lookups"]
        if len(ids) > limit:
            raise AirflowFailException(
                f"{len(ids)} unique posts exceed the limit of {limit} lookups"
            )
        return ids

    @task
    def lookup(post_id):
        return {"post_id": post_id, "media_count": 1}

    lookup.expand(post_id=plan_lookups())


workflow = bounded_media_lookup()
```

## Try three run configurations

For a local Airflow 3.2 environment, put `bounded_media_lookup.py` in the configured DAGs folder. I initialized a fresh SQLite metadata database with `airflow db migrate` and loaded the DAG with `airflow dags reserialize`. From the local DAGs folder, import and run the DAG with `dag.test()`.

```python
from datetime import datetime, timezone

from bounded_media_lookup import workflow

workflow.test(
    logical_date=datetime(2026, 1, 4, tzinfo=timezone.utc),
    run_conf={"post_ids": ["post-a", "post-a", "post-b"], "max_lookups": 2},
)
workflow.test(
    logical_date=datetime(2026, 1, 5, tzinfo=timezone.utc),
    run_conf={"post_ids": ["post-a", "post-b", "post-c"], "max_lookups": 2},
)
workflow.test(
    logical_date=datetime(2026, 1, 6, tzinfo=timezone.utc),
    run_conf={"post_ids": [], "max_lookups": 2},
)
```

| Inputs | Planned lookups | DAG result |
| --- | --- | --- |
| A, A, B with a limit of 2 | A and B run at map indexes 0 and 1 | Success |
| A, B, C with a limit of 2 | No lookup instances are expanded | Failed in `plan_lookups` |
| Empty list with a limit of 2 | Mapped task is skipped | Success |

Inspect the task instances for each run. In the local test, the rejected run showed a planner failure and zero lookup instances with a nonnegative map index. Seeing the planner fail is useful, and checking the indexes verifies the behavior at the boundary that matters to the service.

## Keep the budget consistent with the API contract

The planner caps how many distinct lookup tasks one DAG run can create. Keep retries disabled while testing that bound. In production, an enabled task retry or a manually cleared task can generate another API attempt. The number of mapped task instances measures the size of the plan. Use a separate policy to account for actual attempts across runs.

Airflow pools and concurrency settings can limit simultaneous work. The budget check here limits how much work a run may start. You can use both together when you need predictable spend and a cap on concurrent requests.

*I verified all three cases locally on Airflow 3.2.0 using synthetic data. AI assisted with drafting.*
