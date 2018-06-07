A task definition is composed of a set of attributes some required by the Kronos and some required by the task itself during execution.

| KEY              | DESCRIPTION                                                                           | TYPE         | DEFAULT      | MANDATORY |
|------------------|---------------------------------------------------------------------------------------|--------------|--------------|-----------|
| name             | name of the task                                                                      | string       | None         | yes       |
| group            | name of the task group that includes all its dependent tasks                          | string       | default      | no        |
| type             | type of task                                                                          | string       | None         | yes       |
| isEnabled        | enable/ disable a task, disabled tasks won’t be picked by the Kronos for execution    | boolean      | true         | no        |
| schedule         | cron string representing the task schedule                                            | string       | None         | yes       |
| maxExecutionTime | max allowed time for the task to finish execution                                     | string       | 1d           | no        |
| timeoutPolicy    | policy to apply in case of timeout                                                    | string       | None         | no        |
| dependsOn        | list of tasks current task depends on                                                 | list         | None         | no        |
| properties       | properties required by the task handler to execute the task                           | map          | None         | no        |

**name**:
   Identifies the task within a group.

**group**:
    name of the group that the task belongs to. This is similar to a namespace and can be used to isolate tasks across workflows. This feature is useful in a multi-tenant deployment where the workflow definition is same across tenants. Defining the group name same as the tenant id or name allows the same workflow definition to be re-used across tenants avoiding the need for separate deployment of Kronos across tenants.

**type**:
    Tasks of the same type are executed by the same handler. The task type is associated with a handler as part of the [handler configuration](configuration#task-handler).

**isEnabled**:
    By default enabled, can be turned off to remove the definition out of the Kronos. Note that if a task is disabled, all other tasks that depend on this task are marked failed.

**schedule**:
    Defines the time at which the task is to be scheduled for execution, represented as a cron string. One can use [cronmaker](http://cronmaker.com) to build simple cron string. For more details on supported cron string format check out this [link](http://www.quartz-scheduler.org/documentation/quartz-1.x/tutorials/crontrigger).

**maxExecutionTime**
    The user can define a maximum time a task is allowed to take for its execution. Post the defined time, the task is marked as failed and if a timeout policy is configured then it is executed. Note, the task already scheduled for execution is not affected either by this configuration or the timeout policy.

**timeoutPolicy**
    The user can specify a policy to execute on task timeout. A task is said to be timed out if it fails to respond back within the specified max execution time.

**dependsOn**
    Defines a list of tasks it depends on. The dependant tasks are identified by their names.
    Dependency between two task is defined as -

| KEY           | DESCRIPTION                                                                        | TYPE         | DEFAULT      | MANDATORY |
|---------------|------------------------------------------------------------------------------------|--------------|--------------|-----------|
| name          | name of the task it depends on                                                     | string       | None         | yes       |
| duration      | look for the tasks with the specified name in the specified duration               | string       | None         | yes       |
| mode          | specify if it depends on the first, last or all tasks found in the duration period | enum         | all          | no        |

mode can be

* `first` which means the first instance in the specified duration
* `last` means the last instance in the specified duration
* `all` means all the instance in the specified duration.

Duration can be defined as 5`s/m/h/d`, where `m` stand for minutes, `h` for hour, `s` for seconds and `d` for days. If none is passed it is assumed to be in milliseconds.

Sample task definitions where weekly aggregation task depends on daily and hourly aggregation task.
```
- name: Hourly Aggregation
  # task type
  type: aggregation
  schedule: 0 0 0/1 1/1 * ? *
  properties:
    key: value
    ...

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
    - name: Hourly Aggregation
      duration: 7d
      mode: all
  dependsOn:
    - name: Daily Aggregation
      duration: 7d
      mode: all
    ...
  properties:
    key: value
    ...

```

Note: These YAML based task definitions are read by the [file based task reader](../tree/master/extensions/file-reader) extension.

**properties**

Additional properties might be required by the handler to execute this task. These properties will be passed on to the handler as part of task properties. Properties is a map of key-value pairs, where the key is string and value can be any object.