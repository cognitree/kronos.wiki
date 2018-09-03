A workflow is a sequence of tasks necessary to complete a job. Tasks can be dependant on other tasks.
Each task is defined as part of the workflow.  A workflow can then be scheduled for execution by attaching a trigger to it. Multiple triggers can be attached to a workflow.

## Creating a workflow in Kronos

**Step 1:** Create workflow

A [workflow](../blob/master/common/src/main/java/com/cognitree/kronos/model/Workflow.java) in Kronos is defined as:

| KEY              | DESCRIPTION                                                                           | TYPE                | DEFAULT      | MANDATORY |
|------------------|---------------------------------------------------------------------------------------|---------------------|--------------|-----------|
| name             | name of the workflow                                                                  | string              | None         | yes       |
| namespace        | namespace the workflow belongs to (used in multi-tenancy)                             | map                 | None         | yes       |
| description      | a short description about workflow                                                    | map                 | None         | no        |
| tasks            | list of tasks part of the workflow defined as workflow task(see below)                | list<workflow task> | None         | yes       |

A [workflow task](../blob/master/common/src/main/java/com/cognitree/kronos/model/Workflow.java) in Kronos is defined as:

| KEY                | DESCRIPTION                                                                         | TYPE         | DEFAULT      | MANDATORY |
|--------------------|-------------------------------------------------------------------------------------|--------------|--------------|-----------|
| name               | name of the task                                                                    | string       | None         | yes       |
| type               | type of task (used to identify the task handler for executing the task)             | string       | None         | yes       |
| properties         | properties required by the task handler to execute the task                         | map          | None         | no        |
| dependsOn          | list of tasks (name) current task depends on                                        | list<string> | None         | no        |
| maxExecutionTime   | max allowed time for the task to finish execution                                   | string       | 1d           | no        |
| timeoutPolicy      | policy to apply in case of timeout                                                  | string       | None         | no        |
| isEnabled          | enable/ disable a task, disabled tasks won’t be picked for execution                | boolean      | true         | no        |

**Step 2:** Create a trigger for the workflow

A [workflow trigger](../blob/master/common/src/main/java/com/cognitree/kronos/model/WorkflowTrigger.java) in Kronos is defined as:

| KEY              | DESCRIPTION                                                                           | TYPE         | DEFAULT      | MANDATORY |
|------------------|---------------------------------------------------------------------------------------|--------------|--------------|-----------|
| name             | name of the trigger                                                                   | string       | None         | yes       |
| workflow         | name of the workflow to assign the trigger                                            | string       | None         | yes       |
| namespace        | namespace the workflow trigger belongs to (used in multi-tenancy)                     | map          | None         | yes       |
| startAt          | time in millis to start the scheduling of workflow                                    | long         | None         | no        |
| schedule         | cron string representing the task schedule                                            | string       | None         | yes       |
| endAt            | time in millis to stop the scheduling of workflow                                     | long         | None         | no        |
| isEnabled        | enable/ disable a trigger, disabled trigger won’t be picked for scheduling            | boolean      | true         | no        |

Sample task definitions and workflow definitions is available [here](../blob/master/samples) in yaml format for reference.