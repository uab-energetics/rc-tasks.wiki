### A task represents the most basic unit of work.
A task is assigned a single user, and has life-cycle events like: 
**started, updated, expired, completed, and stopped.**

A task can be created to represent just about anything, so long as it has an underlying **driver**.
A **task driver** is necessary for creating, distributing, and updating tasks.

#### The task driver must adhere to the following interface:
```typescript
interface TaskDriver {
  pickTaskDynamic({ job, user, userTasks, requestParams = {} })
  createTask({ job, user, requestParams = {} })
  killTask({ task })
  loadTask({ task })
}
```
#### ...and emit the following events:

`**tasks.<id>.(updated|completed)**`