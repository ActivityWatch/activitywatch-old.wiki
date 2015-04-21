## Architecture
**Watchers** deliver raw data, **filters** transform the data (with the [chain of responsibility pattern](https://en.wikipedia.org/wiki/Chain-of-responsibility_pattern)) and **loggers** save the data locally or to an external source (such as a file, database or external service).

 - Support for different OS's (Linux, Windows, OS X, Android, iOS)
 - Some platforms might need a custom implementation of a watcher which can report to a server with a RESTWatcher, this solution is easier but not very user friendly.
