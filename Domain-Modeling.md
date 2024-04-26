# Overview

Since there are a lot of transformations happening from the github api to our internal `domain` model, here is a quick overview of it. The intermediary layer in the `github-adapter` serves to map the response json directly to java classes which then know how to transform themselves into actual `domain` classes. Aside from the whole classes, we are also mapping things like possible statuses. We do this because it reduces the cardinality of the resulting prometheus metric. Look below for more details.

<p align="center">
   <img src="https://github.com/github-insights/github-metrics/assets/57358338/3b1d7ea5-553c-4b4a-8ef2-41c7b624865d" />
</p>


# Workflow Run

## Status

### Grouping
```java
"completed", "success"                                                                -> WorkflowRun.RunStatus.DONE;
"action_required", "cancelled", "failure", "neutral", "skipped", "stale", "timed_out" -> WorkflowRun.RunStatus.FAILED;
"in_progress", "queued", "requested", "waiting", "pending"                            -> WorkflowRun.RunStatus.PENDING;
```

# Jobs

## Status

### Grouping
```java
"requested", "queued", "pending" -> Job.JobStatus.PENDING;
"in_progress"                    -> Job.JobStatus.IN_PROGRESS;
"completed"                      -> Job.JobStatus.DONE;
```

## Conclusion

### Grouping
```java
"success"                                              -> Job.JobConclusion.SUCCESS;
"neutral", "skipped", "null"                           -> Job.JobConclusion.NEUTRAL;
"failure", "cancelled", "timed_out", "action_required" -> Job.JobConclusion.FAILURE;
```
