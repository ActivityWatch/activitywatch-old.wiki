## Architecture

The application consists of 3 types of **agents**, all handled by the module manager.

 - **Watchers** deliver raw data (such as active window or keyboard/mouse input)
 - **Filters** transform the data (with the [chain of responsibility pattern (https://en.wikipedia.org/wiki/Chain-of-responsibility_pattern))
 - **Loggers** save the data locally or to an external source (such as a file, database or external service).



Requirements to consider for future architectural decisions:
 - Support for different OS's (Linux, Windows, OS X, Android, iOS)
 - Some platforms might need a custom implementation of a watcher which can report to a server with a RESTWatcher, this solution is easier but not very user friendly.
