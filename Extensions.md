Kronos enables custom implementations of its pluggable components. There are few out of the box extensions that are available. Please refer these before implementing a custom one.

## Out of the box extensions

* Task Handler
    - [Shell Command Handler](../tree/master/extensions/shell-handler)
    - [Spark Handler](../tree/master/extensions/spark-handler)
* Queue
    - [Kafka Queue](../tree/master/extensions/kafka-queue)
* Store
    - [SQLite store](../tree/master/extensions/sqlite-store)

## Building a custom extension

The user needs to download the release package and add it to the development environment (IDE) during the custom implementation.
The following components are available for user implementation.

### Task Handler

A handler is used to execute the submitted task. At runtime, a singleton instance of a handler is created per executor and is used to execute the submitted tasks.

A custom handler needs to implement the [TaskHandler](../blob/master/executor/src/main/java/com/cognitree/kronos/executor/handlers/TaskHandler.java) interface. To configure the handler refer [link](configuration#task-handler).

**Note:** A handler instance is created only once and then used to execute the submitted tasks. While writing a custom handler user needs to assure that the handler is not maintaining any state. If required, handlers need to take care of distinguishing state across these submitted tasks.

### Queue

A queue is used to exchange message between the scheduler and executor.

Custom queue needs to implement two interfaces - [Producer.java](../blob/master/common/src/main/java/com/cognitree/kronos/queue/producer/Producer.java) and [Consumer.java](../blob/master/common/src/main/java/com/cognitree/kronos/queue/consumer/Consumer.java) used by kronos to produce and consume messages. To configure a custom queue refer [link](configuration#queue).

### Store

A store is used to persist the current state of Kronos.

A custom store needs to implement :

* [NamespaceStore](../blob/master/scheduler/src/main/java/com/cognitree/kronos/scheduler/store/NamespaceStore.java)
* [TaskStore](../blob/master/scheduler/src/main/java/com/cognitree/kronos/scheduler/store/TaskStore.java) interface.
* [WorkflowStore](../blob/master/scheduler/src/main/java/com/cognitree/kronos/scheduler/store/WorkflowStore.java)
* [WorkflowTriggerStore](../blob/master/scheduler/src/main/java/com/cognitree/kronos/scheduler/store/WorkflowTriggerStore.java)
* [JobStore](../blob/master/scheduler/src/main/java/com/cognitree/kronos/scheduler/store/JobStore.java)

To configure a custom store refer [link](configuration#store).

### Timeout Policy

Policies can be defined to apply in case of task times out.

A timeout policy needs to implement the [TimeoutPolicy](../blob/master/scheduler/src/main/java/com/cognitree/kronos/scheduler/policies/TimeoutPolicy.java) interface. To configure a timeout policy refer [link](configuration#timeout-policy).