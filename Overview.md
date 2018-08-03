Kronos was implemented at Cognitree to run and manage analytics workflows.

**Workflow**: A workflow is a sequence of tasks necessary to complete a job on a regular basis. Tasks can be dependant on other tasks. The tasks in a workflow can be a simple Java job, Spark job, Shell job, Python job etc...

Kronos is a Java framework that can run as a servlet-container or can be embedded into existing code base as a library.

Kronos consists of three key components:

* Scheduler
* Executor
* Messaging Queue

![](https://github.com/cognitree/kronos/blob/master/images/kronos.png)

## Scheduler
A key component of Kronos responsible for
- resolving workflow definition
- scheduling tasks defined in workflow for execution

**Workflow Scheduler Service**

A workflow scheduler service validates the workflow definition and submits the tasks within a workflow for scheduling to task scheduler service.

**Task Scheduler Service**

A task scheduler service submits the tasks for execution once all dependent tasks are successfully executed. If a task has an unmet dependency (missing dependent task or failed dependent task) then the task is marked failed.

It also listens for task status updates and performs necessary actions including updating the task state in the store and scheduling the next set of tasks ready for execution.

**Store**

A pluggable persistence store to maintain the overall state of the system.

## Executor

**Task Execution Service**

A task execution service periodically polls for new tasks and assigns it to the appropriate handler for execution. It also reports task execution status back to the task scheduler service.

**Task Handler**

A task handler executes the task. The user needs to configure a task handler for each task type.

## Queue
Task scheduler service and Task execution service are decoupled using a configurable queue to communicate between them. This enables multiple deployment options including running them separately by using a distributed queue like Kafka to exchange messages.