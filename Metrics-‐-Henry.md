# Metrics
|                  | Metric             | Labels | Description                                                                                                       |
|------------------|--------------------|--------|-------------------------------------------------------------------------------------------------------------------|
| **Repositories** | repositories_count | -    | Retrieves all Repositories that the Github Installation token has access to and exposes a total current count metric. |
|                  |                    |        |                                                                                                               |
| **Workflow Runs** | workflow_runs     | status {DONE, IN_PROGRESS, PENDING, FAILED} | For all Repositories retrieves all workflow runs from the start of yesterday until time of export  and display a count of them for every status.|
| | active_workflow_runs  | status {DONE, IN_PROGRESS, PENDING, FAILED} | For all Repositories retrieves all active workflow runs and display a count of them for every status. |
|| workflow_runs_total_build_times | status {DONE, IN_PROGRESS, PENDING, FAILED} | For all Repositories retrieves the total build time of the workflow runs from the start of yesterday until the time of export. |
|| workflow_runs_average_build_times | status {DONE, IN_PROGRESS, PENDING, FAILED} | For all Repositories retrieves the average build time of the workflow runs from the start of yesterday until the time of export   |




## Jobs

## Pull Requests

## Self Hosted Runners
