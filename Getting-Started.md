## Getting started with the standalone Kronos web application
The standalone Kronos web application is the simplest to get started with. It runs both the scheduler and executor as part of the same process and uses an in-memory queue to exchange messages.

### Prerequisite
* Ensure java version 8 or above is installed on your local machine.
* SQLite3 database

Follow these steps to get started

* Download a distribution of Kronos from [release page](../releases).
* Unzip the downloaded distribution on your local machine and change directory into it.
* Start the Kronos application.

    ```
    $ ./sbin/kronos.sh start
    ```
* Stopping Kronos application

    ```
    $ ./sbin/kronos.sh stop
    ```

The standalone web app distribution of Kronos contains the following directories.

| FOLDER    | DESCRIPTION                                                       |
|-----------|-------------------------------------------------------------------|
| sbin      | script to start/ stop kronos web application                      |
| conf      | configuration files for kronos web application                    |
| jars      | jars dependencies for kronos and kronos extensions                |
| webapp    | the web files for kronos web server                               |

In the conf directory there will be these files:

* scheduler.yaml - Used by scheduler to configure itself. ([Read more](configuration#scheduler-configuration))
* executor.yaml - Used by executor to configure itself. ([Read more](configuration#executor-configuration))
* queue.yaml - Used to configure the messaging queue used by scheduler and executor. ([Read more](configuration#queue-configuration))
* log4j.properties - Used to configure log4j for logging.

The following properties in `env.sh` located under `sbin` directory is used to configure Kronos web server.
```
export HOST="localhost"
export PORT=8080
export HEAP_OPTS="-Xmx128m -Xms128m"
```

Start the Kronos application and test if the application is running by accessing the web server through a browser.
```
http://localhost:8080/
```

This concludes setting up standalone Kronos web application.