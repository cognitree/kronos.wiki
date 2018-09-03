This section explains Kronos configuration.

## Scheduler Configuration
Scheduler configuration is defined in `scheduler.yaml` file and is picked by the Kronos from classpath to initialize and start the scheduler.

### Store
A pluggable persistence store to maintain the state of the system.

#### Namespace Store
A namespace store is configured in the `scheduler.yaml` file under `namespaceStoreConfig` section and is used to store namespaces. The user can also provide a [custom implementation of namespace store](extensions#store).

| KEY          | DESCRIPTION                                                               | TYPE         | DEFAULT      | MANDATORY |
|--------------|---------------------------------------------------------------------------|--------------|--------------|-----------|
| storeClass   | fully qualified class name of the NamespaceStore implementation           | string       | None         | yes       |
| config       | additional configuration required by the store during instantiation       | objectnode   | None         | no        |

```
namespaceStoreConfig:
  storeClass: com.cognitree.kronos.store.SQLiteNamespaceStore
  config:
    connectionURL: jdbc:sqlite:kronos.db
    username:
    password:
```

In the above sample, a [sqlite namespace store](../tree/master/extensions/sqlite-store) is configured.

#### Workflow Store
A workflow store is configured in the `scheduler.yaml` file under `workflowStoreConfig` section and is used to store workflows. The user can also provide a [custom implementation of workflow store](extensions#store).

| KEY          | DESCRIPTION                                                               | TYPE         | DEFAULT      | MANDATORY |
|--------------|---------------------------------------------------------------------------|--------------|--------------|-----------|
| storeClass   | fully qualified class name of the WorkflowStore implementation            | string       | None         | yes       |
| config       | additional configuration required by the store during instantiation       | objectnode   | None         | no        |

```
workflowStoreConfig:
  storeClass: com.cognitree.kronos.store.SQLiteWorkflowStore
  config:
    connectionURL: jdbc:sqlite:kronos.db
    username:
    password:
```

In the above sample, a [sqlite workflow store](../tree/master/extensions/sqlite-store) is configured.

#### Workflow Trigger Store
A workflow trigger store is configured in the `scheduler.yaml` file under `workflowTriggerStoreConfig` section and is used to store the workflow triggers. The user can also provide a [custom implementation of workflow trigger store](extensions#store).

| KEY          | DESCRIPTION                                                               | TYPE         | DEFAULT      | MANDATORY |
|--------------|---------------------------------------------------------------------------|--------------|--------------|-----------|
| storeClass   | fully qualified class name of the WorkflowTriggerStore implementation     | string       | None         | yes       |
| config       | additional configuration required by the store during instantiation       | objectnode   | None         | no        |

```
workflowTriggerStoreConfig:
  storeClass: com.cognitree.kronos.store.SQLiteWorkflowTriggerStore
  config:
    connectionURL: jdbc:sqlite:kronos.db
    username:
    password:
```

In the above sample, a [sqlite workflow trigger store](../tree/master/extensions/sqlite-store) is configured.

#### Job Store
A job store is configured in the `scheduler.yaml` file under `jobStoreConfig` section and is used to store the runtime instance of workflows i.e jobs. The user can also provide a [custom implementation of job store](extensions#store).

| KEY          | DESCRIPTION                                                               | TYPE         | DEFAULT      | MANDATORY |
|--------------|---------------------------------------------------------------------------|--------------|--------------|-----------|
| storeClass   | fully qualified class name of the JobStore implementation                 | string       | None         | yes       |
| config       | additional configuration required by the store during instantiation       | objectnode   | None         | no        |

```
jobStoreConfig:
  storeClass: com.cognitree.kronos.store.SQLiteJobStore
  config:
    connectionURL: jdbc:sqlite:kronos.db
    username:
    password:
```

In the above sample, a [sqlite job store](../tree/master/extensions/sqlite-store) is configured.

#### Task Store
A task store is configured in the `scheduler.yaml` file under `taskStoreConfig` section and is used to store the runtime instances of workflow tasks. The user can also provide a [custom implementation of task store](extensions#store).

| KEY          | DESCRIPTION                                                               | TYPE         | DEFAULT      | MANDATORY |
|--------------|---------------------------------------------------------------------------|--------------|--------------|-----------|
| storeClass   | fully qualified class name of the TaskStore implementation                | string       | None         | yes       |
| config       | additional configuration required by the store during instantiation       | objectnode   | None         | no        |

```
taskStoreConfig:
  storeClass: com.cognitree.kronos.store.SQLiteTaskStore
  config:
    connectionURL: jdbc:sqlite:kronos.db
    username:
    password:
```

In the above sample, a [sqlite task store](../tree/master/extensions/sqlite-store) is configured.

### Timeout Policy
Define policies to apply in case of task timeout. A timeout policy is configured in the `scheduler.yaml` file under `timeoutPolicyConfig` section. The user can also provide [custom implementation of timeout policy](extensions#timeout-policy).

| KEY              | DESCRIPTION                                                                   | TYPE         | DEFAULT      | MANDATORY |
|------------------|-------------------------------------------------------------------------------|--------------|--------------|-----------|
| policyClass      | fully qualified class name of the TimeoutPolicy implementation                | string       | None         | yes       |
| config           | additional configuration required by the timeout policy during instantiation  | objectnode   | None         | no        |

```
timeoutPolicyConfig:
  notifyOnTimeout:
    policyClass: com.cognitree.examples.tasks.scheduler.policies.NotifyOnTimeoutPolicy
    config:
      smtp.host: "smtp.gmail.com"
      smtp.port: 587
      sender.name:
      sender.email:
      sender.password:
      email.subject: "Task Timeout notification"
      recipient.name:
      recipient.email:
```

In the above sample, `notifyOnTimeout` is the policy identifier that is to be used while configuring the timeout policy in the workflow task.

### Task Purge Interval
Periodically, tasks older than the specified interval and status in one of the final state are purged from memory. The task purge interval is configured in the `scheduler.yaml` file under `taskPurgeInterval` section.

| KEY               | DESCRIPTION                     | TYPE         | DEFAULT      | MANDATORY |
|-------------------|---------------------------------|--------------|--------------|-----------|
| taskPurgeInterval | purge interval (1d, 1h 15m etc) | string       | 1d           | no        |

```
taskPurgeInterval: 6h
```

In the above sample, the task purge interval period is configured as 6 hours.

## Executor Configuration
Executor configuration is defined in `executor.yaml` file and is picked by the Kronos from classpath to initialize and start the executor. 

### Task Handler
For each type of task, a handler needs to be configured to execute the task. A handler is configured in the `executor.yaml` file under `handlerConfig` section. The user can also implement and configure a [custom task handler](extensions#task-handler) to handle tasks.

| KEY              | DESCRIPTION                                                                                     | TYPE         | DEFAULT      | MANDATORY |
|------------------|-------------------------------------------------------------------------------------------------|--------------|--------------|-----------|
| handlerClass     | fully qualified class name of the TaskHandler implementation                                    | string       | None         | yes       |
| config           | additional configuration required by the handler during instantiation                           | objectnode   | None         | no        |
| maxParallelTasks | max number of tasks allowed to be executed in parallel                                          | string       | max cores/2  | no        |

```
# configure task handlers
taskHandlerConfig:
  # type of task to be handled by the handler
  shellCommand:
    # handler implementation used to handle the task of type shellCommand
    handlerClass: com.cognitree.kronos.executor.handlers.ShellCommandHandler
    # max parallel tasks handler is allowed to execute at any point in time
    maxParallelTasks: 4
```

In the above sample, [Shell Command Handler](../tree/master/extensions/shell-handler) is configured to handle tasks of type `shellCommand`.

## Queue Configuration
The queue is used by the scheduler and executor to exchange messages. A producer and a consumer for the queue is to be configured in `queue.yaml`. The user can provide a [custom implementation of queue](extensions#queue).

**Producer**

| KEY              | DESCRIPTION                                                             | TYPE         | DEFAULT      | MANDATORY |
|------------------|-------------------------------------------------------------------------|--------------|--------------|-----------|
| producerClass    | fully qualified class name of the Producer implementation               | string       | None         | yes       |
| config           | additional configuration required by the producer during instantiation  | objectnode   | None         | no        |

**Consumer**

| KEY              | DESCRIPTION                                                             | TYPE         | DEFAULT      | MANDATORY |
|------------------|-------------------------------------------------------------------------|--------------|--------------|-----------|
| consumerClass    | fully qualified class name of the Consumer implementation               | string       | None         | yes       |
| config           | additional configuration required by the consumer during instantiation  | objectnode   | None         | no        |

```
# configure producer and consumer for the queue
producerConfig:
  producerClass: com.cognitree.kronos.queue.producer.InMemoryProducer
consumerConfig:
  consumerClass: com.cognitree.kronos.queue.consumer.InMemoryConsumer
  pollInterval: 100
# topic to use to publish task status reported by executor and consumed by scheduler
taskStatusQueue: taskstatus
```

In the above sample, an in-memory queue is configured.