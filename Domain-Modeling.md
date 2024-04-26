# Overview

Since there are a lot of transformations happening from the github api to our internal domain model, here is a quick overview of it.

<p align="center">
   <img src="https://github.com/github-insights/github-metrics/assets/57358338/3b1d7ea5-553c-4b4a-8ef2-41c7b624865d" />
</p>




# Workflow Run Jobs

## Grouping Job status' as:
* "requested", "queued", "pending" -> PENDING
* "in_progress" -> IN_PROGRESS;
* "completed" -> DONE;

## Grouping Job Conclusions as:
* "success" -> SUCCESS
* "failure", "cancelled", "timed_out", "action_required" -> FAILURE
* "neutral", "skipped", null -> NEUTRAL
