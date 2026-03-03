Training is asynchronous:

1. POST `/models/train/start`
2. Returns `task_id`
3. Poll `/models/train/status/{task_id}`

State storage is currently in-memory.
