Kronos enables custom implementations of its pluggable components.
The user needs to download the [release package](#) and add it to development environment (IDE) during the custom implementation.

The following APIs are available for user implementation.

* [Task Definition Reader](#)
* [Task Handler](#)
* [Message Bus](#)
* [Task Store](#)
* [Timeout Policy](#)

## Out of the box extensions
* Task Definition Reader
    - [File Reader](#)
* Task Handler
    - [Shell Command Handler](#)
* Message Bus
    - [Kafka Message Bus](#)
* Task Store
    - [SQLite Task store](#)