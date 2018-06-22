Increasing need for insights from vast data sources has given rise to data-driven business intelligence products which build and execute complex data workflows.

A data workflow is a set of inter-dependent data-driven tasks. Simple solutions use `cron` based approach which works well for simple workflows with few or no task dependencies. However, `cron` fails if there are complex dependencies between tasks.

At Cognitree, we develop large data workflows for our customers to gather data insights. We built an effective scheduling tool **Kronos** for our data pipelines which adds more features on top of `cron`.

## What is Kronos

Kronos is a java based replacement for `cron` to build, run and monitor complex data pipelines with flexible deployment options. It handles dependency resolution, workflow management, failures. Kronos is built on top of [Quartz](http://www.quartz-scheduler.org) and uses DAG (Directed Acyclic Graph) to manage the tasks.

Examples of data pipelines include batch jobs, chaining multiple tasks, machine learning job etc.

Kronos can be compared with [Oozie](http://oozie.apache.org/) and [Azkaban](https://azkaban.github.io/). The major difference is they are built specifically for Hadoop workflows whereas Kronos can run any workflow including big data pipelines.

The architecture is flexible and extensible with each component of the Scheduler Framework designed to be pluggable.

## Why Kronos

* **Dependency Management**: Define/manage dependency among tasks.
* **Dynamic**: Define/modify workflow and task dependencies at runtime.
* **Extensible**: Define custom source of tasks, task handlers and the persistence store.
* **Policy Driven**: Define custom policies to handle timeouts.
* **Fault Tolerant**: Handle system/process faults.
* **Flexible**: Multiple deployment options. Can be embedded or deployed in standalone or distributed mode.