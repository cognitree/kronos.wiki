### Terminologies

* **Task Definition**: Definition of a piece of work. Includes properties required to schedule and execute the work.
* **Task**: A task is a runtime instance of task definition which runs periodically on a defined schedule.
* **Workflow**: A collection of one or more dependent task definitions.

## Architecture

![](https://github.com/cognitree/kronos/blob/master/images/architecture.png)

At a high-level Kronos consists of three components as depicted in the diagram above.

### Scheduler
A key component of Kronos responsible for
- loading task definitions
- resolving task dependencies
- scheduling tasks for execution

* **Task Reader Service**
A task reader service periodically retrieves task definitions from the configured readers and updates the scheduler. This service leverages Quartz to schedule the cron based task.

* **Task Definition Reader**
A pluggable task definition reader responsible for loading the task definitions from a given source. The framework provides a file-based source as part of extensions. The user can also provide a custom source of [task definition reader](#).

* **Task Store**
A pluggable persistence store to maintain the runtime state of the scheduled tasks. If none defined, the state is retained only in memory with no fault tolerance on application restart.

* **Task Scheduler Service**
A task scheduler service resolves task dependencies and submits the tasks for execution once all dependent tasks are successful. If a task has an unmet dependency (missing dependent task or failed dependent task) then the task is marked failed.

It also listens for task status updates and performs necessary actions including updating the task state in the task store and scheduling the next set of tasks ready for execution.

### Executor

* **Task Execution Service**
A task execution service periodically polls for new tasks and assigns it to appropriate handler for execution. It also listens for task status update and reports them back to task scheduler service.

* **Task Handler**
A task handler executes the task and reports task completion status. The user needs to [implement a task handler](#) for each configured task type.

### Message Bus
Task scheduler service and Task execution service are decoupled using a configurable message bus (queue) to communicate between them. This enables multiple deployment options including running them separately by using a distributed message bus like [Kafka](#) to exchange messages.

## Dependency Management

The frameworks allow both the task and its dependants to follow a different schedule. Traditional workflow managers execute the dependent tasks once their dependencies are executed successfully and do not allow a flexible schedule for the dependent task.

For example, a simple DAG could consist of two tasks A and B where A has to run successfully before B can run. B is said to be dependant on A and here B is the dependent task.
A is to be scheduled everyday midnight. But what if B has a different schedule than A and needs to be run every noon. Defining such dependency among task is trickier or not possible with the existing framework/ tools available.

**Multiple task dependancies**

In case a task has dependencies on multiple tasks, say a task that executes weekly depends on a different set of tasks that execute daily.

Let’s say we want to build a data aggregation pipeline which is composed of two tasks
* Daily Aggregation: Runs daily and aggregate the data over a day.
* Weekly Aggregation: Runs weekly and aggregates the data over the week and should run only if all the previous daily aggregation tasks for that week are successful.

One way to solve this is to have 7 different tasks for each day in a week and then add these tasks as a dependency for the weekly aggregation task. This approach results in multiple tasks to be defined and gets cumbersome when the interval is very small let’s say 15 min instead of daily which makes it difficult to add and manage dependencies.

In order to solve this use case, Kronos takes an approach where we define just two tasks namely daily aggregation and weekly aggregation. The daily aggregation task is scheduled to run every day and weekly aggregation is scheduled to run at the end of the week. Before the weekly aggregation task is executed, it will ensure that all of its dependent tasks for the defined schedule are successfully executed.

```
- name: Daily Aggregation
  # task type
  type: aggregation
  schedule: 0 0 0 1/1 * ? *
  properties:
    key: value
    ...

- name: Weekly Aggregation
  # task type
  type: aggregation
  schedule: 0 0 0 ? * SUN *
  dependsOn:
    - name: Daily Aggregation
      duration: 7d
      mode: all
  properties:
    key: value
    ...
```

According to schedule definition above, `Daily Aggregation` runs daily and `Weekly Aggregation` runs weekly on Sunday and is dependent on `Daily Aggregation` task.

Here, In `Weekly Aggregation` while defining dependency on `Daily Aggregation` task, `duration` is set as `7d` and mode as `all` which implies that `Weekly Aggregation` depends on the task execution status of all the `Daily Aggregation` task that ran in the last 7 days.

Available option while configuring task dependency is explained in detail [here](#).

## State Transition

A scheduled task in Kronos goes through a series of state transition while it is being executed.

* **CREATED**: An instance of the task is created from task definition.
* **WAITING**: Task is ready to be queued for execution.
* **SUBMITTED**: Task is queued for execution.
* **RUNNING**: Task is submitted by the executor to a handler for execution.
* **SUCCESSFUL**: Task is executed successfully.
* **FAILED**: Task failed to resolve its dependencies or execution failed.