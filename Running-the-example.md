# Kronos Examples

In this guide will schedule a workflow which runs periodically every 5 mins. The workflow consists of a single task executing shell command printing "Hello World" which will be later modified to show how to configure dependent tasks.

**Prerequisite**

* Kronos up and running (Refer [getting started guide](getting-started))

**Note:** The getting started guide configures a [ShellCommandHandler](../tree/master/extensions/shell-handler/src/main/java/com/cognitree/kronos/executor/handlers/ShellCommandHandler.java) which executes tasks of type `shellCommand`. We will be using this handler in the example below. The handler configuration is defined in `executor.yaml`.

### Running the sample workflow

* Create task definition to be used in a workflow.

POST /kronos/taskdefs

```
{
    "name": "echo",
    "type": "shellCommand",
    "properties": {
        "cmd": "echo",
        "workingDir": "/tmp/",
        "logDir": "/tmp/"
    }
}
```

Here, we have defined task definition by name `echo` which is of type `shellCommand`. The task of type `shellCommand` is configured to be handled by [ShellCommandHandler](../tree/master/extensions/shell-handler/src/main/java/com/cognitree/kronos/executor/handlers/ShellCommandHandler.java) in `executor.yaml`. Available properties to configure for ShellCommandHandler is detailed out [here](../tree/master/extensions/shell-handler).

* Create workflow

POST /kronos/workflowdefs

```
{
    "name": "TestWorkflow",
    "namespace": "default",
    "description": "sample workflow",
    "schedule": "0 0/5 * 1/1 * ? *",
    "tasks": [
        {
            "name": "TaskOne",
            "taskDefinitionName": "echo",
            "properties": {
                "args": "Hello World"
            }
        }
    ]
}
```

We have created a workflow which will be scheduled by Kronos every 5 min. The workflow contains only 1 task namely `TaskOne` which uses task definition namely `echo`. Before scheduling `TaskOne` for execution Kronos will club the properties defined at the task definition level and while defining tasks in a workflow. Properties defined at workflow level takes precedence.

* Wait for the workflow to be triggered. The workflow will be triggered every 5 min. The next trigger can be viewed by using the [cronmaker](http://www.cronmaker.com) utility.

* On trigger Kronos creates an instance of workflow from the provided definition and schedules it for execution. A unique id is assigned every time a workflow is triggered which can be used to query back the status of the workflow.

GET /kronos/workflows

Response:
```
[
    {
        "id": "12cd27a7-9215-4ed9-ab3c-4dadd0857e75",
        "namespace": "default",
        "name": "TestWorkflow",
        "createdAt": 1534147440011
    }
]
```

The response is a list of all the workflow scheduled/ executed in a descending order of `createdAt` field.

* Copy the unique id from the above response and execute to get the status of tasks executed by the workflow

GET /kronos/workflows/12cd27a7-9215-4ed9-ab3c-4dadd0857e75/tasks

Response:
```
[
    {
        "id": "463bdfce-835b-41c2-8a0c-9304eeb828f7",
        "workflowId": "12cd27a7-9215-4ed9-ab3c-4dadd0857e75",
        "namespace": "default",
        "name": "TaskOne",
        "type": "shellCommand",
        "timeoutPolicy": null,
        "maxExecutionTime": "1d",
        "dependsOn": [],
        "properties": {
            "args": "Hello World",
            "cmd": "echo",
            "logDir": "/tmp/",
            "workingDir": "/tmp/"
        },
        "status": "SUCCESSFUL",
        "statusMessage": null,
        "createdAt": 1534147440011,
        "submittedAt": 1534147440014,
        "completedAt": 1534147440016
    }
]
```

### Dependant Tasks in a Workflow

* Create one more task definition to be used in a workflow.

POST /kronos/taskdefs

```
{
    "name": "sleep",
    "type": "shellCommand",
    "properties": {
        "cmd": "sleep",
        "args": 10,
        "workingDir": "/tmp/",
        "logDir": "/tmp/"
    }
}
```

Here, we have defined task definition by name `sleep` which is again of type `shellCommand`.

* Update existing workflow `TestWorkflow` to define tasks with dependency.

PUT /kronos/workflowdefs/TestWorkflow

```
{
    "name": "TestWorkflow",
    "namespace": "default",
    "description": "sample workflow",
    "schedule": "0 0/5 * 1/1 * ? *",
    "tasks": [
        {
            "name": "TaskOne",
            "taskDefinitionName": "echo",
            "properties": {
                "args": "Hello World"
            }
        },
        {
            "name": "TaskTwo",
            "taskDefinitionName": "sleep",
            "properties": {
                "args": 120
            }
        },
        {
            "name": "TaskThree",
            "taskDefinitionName": "echo",
            "properties": {
                "args": "Hello World from TaskThree"
            },
            "dependsOn": [
                {
                    "name": "TaskTwo"
                }
            ]
        }
    ]
}
```

Here, we update `TestWorkflow` with two more tasks namely `TaskTwo` and `TaskThree`. Also, there is a dependency added between `TaskTwo` and `TaskThree` where `TaskThree` dependsOn `TaskTwo`.

`TaskThree` will be scheduled for execution only if `TaskTwo` is scheduled and executed successfully.

**Repeat the steps mentioned above to query the status of updated workflow**

Kronos exposes a Swagger UI listing all the available API at `http://localhost:8080`.