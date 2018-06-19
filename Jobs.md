## A Job scopes a set of tasks.

A user must join a Job to start receiving tasks

Some properties of Jobs:
+ All tasks are scoped under a job
+ Jobs have configurable, dynamic, parameters
+ Every data-extraction instance will have a single job
+ A Job may or may not ever complete

```typescript
interface Job<T> {
  type: string
  id: string
  task_expiry_time: string
  tasks_upon_join: number
  max_tasks_per_user: number
  tasks: Task[]
  body: T
}

interface EncodingJob {
  instance_id: string
  target_encoding_multiplicity: number
}
```