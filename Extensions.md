Kronos enables custom implementations of its pluggable components. There are few out of the box extensions that are available. Please refer these before implementing a custom one.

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

A task definition reader is used to read task definitions from a custom source. 

A custom task definition reader needs to implement the [TaskDefinitionReader](../blob/master/scheduler/src/main/java/com/cognitree/kronos/executor/readers/TaskDefinitionReader.java) interface. To configure the reader refer [link](configuration#task-definition-reader).

### Task Handler

A handler is used to execute the submitted task.

A custom handler needs to implement the [TaskHandler](../blob/master/scheduler/src/main/java/com/cognitree/kronos/executor/handlers/TaskHandler.java) interface. To configure the handler refer [link](configuration#task-handler).

### Message Bus

A message bus is used to exchange message between the scheduler and executor.

Custom message bus needs to implement two interfaces - [Producer.java](../blob/master/scheduler/src/main/java/com/cognitree/kronos/queue/producer/Producer.java) and [Consumer.java](../blob/master/scheduler/src/main/java/com/cognitree/kronos/queue/consumer/Consumer.java) for both task and task status queue. To configure a custom message bus refer [link](configuration#message-bus).

### Task Store

A task store is used to persist the current state of the tasks.

A custom task store needs to implement the [TaskStore](../blob/master/scheduler/src/main/java/com/cognitree/kronos/store/TaskStore.java) interface. To configure a custom task store refer [link](configuration#task-store).

### Timeout Policy

Policies can be defined to apply to the task in case of timeout.

A timeout policy needs to implement the [TimeoutPolicy](../blob/master/scheduler/src/main/java/com/cognitree/kronos/scheduler/policies/TimeoutPolicy.java) interface. To configure a timeout policy refer [link](configuration#timeout-policy).