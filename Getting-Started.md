This section will allow the user to gather a quick understanding of Kronos through a working example. In this example, we will schedule a task which writes to a file on a regular interval. Later, we will update the task with dependencies and schedule it.

### Download and Setup
* Ensure java version 8 or above is installed on your local machine.
* Download a distribution of Kronos from [release page](../releases/download/v1.0/kronos.zip).
* Unzip the downloaded distribution (kronos.zip) on your local machine and change directory into it.
* rename `sample-conf` dir to `conf`.
* Start the Kronos application.
    ```
    $ java -cp "scheduler-1.0-jar-with-dependencies.jar:conf/:ext/*" com.cognitree.kronos.Application
    ```

Once running, Kronos reads task definition from `task-definitions.yaml` file available under `conf` directory, creates tasks and schedules them for execution.

**task-definition.yaml**
```
- name: task one
  # task type
  type: shellCommand
  schedule: 0 0/5 * 1/1 * ? *
  properties:
    # set working dir before executing the command
    workingDir: /tmp/
    # command to execute
    cmd: echo
    # command args if any
    args: task one says Hello World
    # dir to used to dump the command logs
    logDir: /tmp/
```

In the above task definition, we have configured a shell command task to be executed every 5 min. The output of the shell command is written into a file that starts with `taskOne` and is available at `/tmp` dir. The output file location is specified as `logDir` in the above definition.

**Add a dependent task dynamically**

Keep the application running and update the `task-definition.yaml` to add task `taskTwo` which depends on the existing task `taskOne`.

```
- name: task one
  # task type
  type: shellCommand
  schedule: 0 0/5 * 1/1 * ? *
  properties:
    # set working dir before executing the command
    workingDir: /tmp/
    # command to execute
    cmd: echo
    # command args if any
    args: task one says Hello World
    # dir to used to dump the command logs
    logDir: /tmp/

- name: task two
  # task type
  type: shellCommand
  schedule: 10 0/5 * 1/1 * ? *
  properties:
    # set working dir before executing the command
    workingDir: /tmp/
    # command to execute
    cmd: echo
    # command args if any
    args: task two says Hello World
    # dir to used to dump the command logs
    logDir: /tmp/
  dependsOn:
    - name: task one
      mode: all
      duration: 5m
```

Here, `taskTwo` is running a shell command similar to `taskOne` but has a dependency on `taskOne` specified in the `dependsOn` section. The `dependsOn` section will be explained in detail later, till then, leave the mode to `all` and ensure that the duration is same as the interval between successive execution of the task `taskTwo`.

Once the changes are saved, wait for Kronos to detect the changes in `task-definitions.yaml` file. Kronos updates the task definition every one min and once updated notice that `taskTwo` is executed after its dependant task `taskOne`'s execution. The output of the `taskTwo` shell command is also written into a file that starts with `taskTwo` and is available at `/tmp` dir. The output file location is specified as `logDir` in the above definition. Also, note that there is another file(s) that starts with `taskOne` which has the output of the dependent task.

Note: Any changes in `task-definitions.yaml` will be picked up by Kronos after a min.

This concludes the quick introduction to Kronos.