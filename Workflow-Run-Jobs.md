## Grouping Job status' as:
* "requested", "queued", "pending" -> PENDING
* "in_progress" -> IN_PROGRESS;
* "completed" -> DONE;

## Grouping Job Conclusions as:
* "success" -> SUCCESS
* "failure", "cancelled", "timed_out", "action_required" -> FAILURE
* "neutral", "skipped", null -> NEUTRAL
