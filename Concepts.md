### Workflow

In Kronos, a workflow is a sequence of tasks necessary to complete a job on a regular basis. Tasks can be dependant on other tasks.

For example, a simple Workflow could consist of three tasks: TaskA, TaskB, and TaskC. It could say that TaskA has to run successfully before TaskB can run, but TaskC can run anytime. The workflow is to be scheduled to run everyday midnite.

In this way, a workflow defines how you want to carry out the execution of these (in)dependent tasks. When we say tasks, they could be anything from a simple Java job to Spark job. Maybe TaskA prepares data for TaskB to analyze where TaskC simply sends an email. The important thing is that the workflow isn’t concerned with what its constituent tasks do; its job is to make sure that whatever they do happens at the right time, in the right order, with the right handling of any unexpected issues.

### Workflow Instance

A workflow instance represent a specific run of a workflow at a point in time. Workflow instance have an unique identifier which is used to identify a specific run of a workflow.

### Task

Tasks in a workflow are specified while defining (creating) a workflow.

Each task is defined independently of the workflow to enable reuse called as task definition. These definitions are then referred in the workflow as part of workflow tasks.

**Task Definition**: A task definition is composed of a set of attributes required by the Kronos during execution like type of task and default properties.

**Workflow Task**: A workflow task is an extension of task definition containing execution properties like the policy to apply in case of timeout, max execution time etc.

### Task Instances

A task instance represents a specific run of a task in a workflow and is characterized as the combination of a task definition, a workflow task, and a point in time. Task instances also have an unique identifier and an indicative state, which could be "CREATED", "WAITING", "SCHEDULED", "SUBMITTED", "RUNNING", "SUCCESSFUL", "FAILED" etc.

### Task Handler

While workflow defines the execution order of tasks, a task handler defines how the task is executed.

A Task handler is configured to execute a specific type of task. While Kronos assures that the task is always submitted to appropriate task handler for execution based on the type.

Kronos provides task handler for many common type of task as an extension.

* **Shell Command Handler**- executes a bash command.
* **Spark Handler** - submits a Spark job to a Spark cluster for execution and tracks the status.

In addition to these pre-built handlers, Kronos allows user to plug in a [custom handler](extensions#task-handler) to execute a specific type of task.
