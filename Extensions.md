Kronos enables custom implementations of its pluggable components. 

## Out of the box extensions
* Task Definition Reader
    - [File Reader](../tree/master/extensions/file-reader)
* Task Handler
    - [Shell Command Handler](../tree/master/extensions/shell-handler)
* Message Bus
    - [Kafka Message Bus](../tree/master/extensions/kafka-message-bus)
* Task Store
    - [SQLite Task store](../tree/master/extensions/sqlite-store)

## Building a custom extension
The user needs to download the release package and add it to development environment (IDE) during the custom implementation.
The following components are available for user implementation.

### Task Definition Reader

A task definition reader is used to provide a custom source of task definitions. 

Implementing a custom task definition reader is as simple as implementing [TaskDefinitionReader](../blob/master/scheduler/src/main/java/com/cognitree/kronos/executor/readers/TaskDefinitionReader.java) interface. To configure a custom task definition reader check this [link](configuration#task-definition-reader).

### Task Handler

A handler is used to execute the submitted task.

Implementing a custom task handler is as simple as implementing [TaskHandler](../blob/master/scheduler/src/main/java/com/cognitree/kronos/executor/handlers/TaskHandler.java) interface. To configure a custom task handler check this [link](configuration#task-handler).

### Message Bus

A message bus is used to exchange message between the scheduler and executor.

Implementing a custom message require used to implement [Producer.java](../blob/master/scheduler/src/main/java/com/cognitree/kronos/queue/producer/Producer.java) and [Consumer.java](../blob/master/scheduler/src/main/java/com/cognitree/kronos/queue/consumer/Consumer.java) interface for the task and task status queue. To configure a custom message bus check this [link](configuration#message-bus).

### Task Store

A task store is used to keep the current state of the tasks.

Implementing a custom task store is as simple as implementing [TaskStore](../blob/master/scheduler/src/main/java/com/cognitree/kronos/store/TaskStore.java) interface. To configure a custom task store check this [link](configuration#task-store).

### Timeout Policy

Custom policies can be defined to apply to the task in case of timeout.

Implementing a custom timeout policy is as simple as implementing [TimeoutPolicy](../blob/master/scheduler/src/main/java/com/cognitree/kronos/scheduler/policies/TimeoutPolicy.java) interface. To configure a custom timeout policy check this [link](configuration#timeout-policy).