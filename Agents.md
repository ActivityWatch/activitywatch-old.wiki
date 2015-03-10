### Watchers
These are the (planned) official watchers.

 - **AFKWatcher** Checks if user if AFK by monitoring keyboard and mouse
 - **X11Watcher** - Watches current window (Linux/X11)
 - **WindowsWatcher** - Watches current window (Windows)
 - **OSXWatcher** - Watches current window (OS X)
 - **RESTWatcher** - Can be used to log activities from outside the application process (Watcher with REST-API interface)
 - **ChromeWatcher** - Watches the current tab (Depends on the RESTWatcher)
 - **FirefoxWatcher** - Watches the current tab (Uses the RESTWatcher, *Will only be done if there is enough interest*)

### Loggers
These are the official loggers.

 - **JSONLogger** - Logs to JSON file
 - **MongoDBLogger** - Logs to MongoDB database
 - **ZenobaseLogger** - Logs to Zenobase

### Filters
 - Filters act as loggers/listeners and watchers/reporters, taking input from watchers and/or filters and sending their output to loggers and/or filters.
 - Filters could be adding labels by some form of clustering
 - It should be possible to filters away all idle/afk entries before export (or not create them to begin with)
 - Zenobase viewer buckets could be used as external filters

Official filters:
 - **AFKFilter** filters away all events which occurred when the user was AFK. Events which the user was partially AFK from has only their AFK time cut away.
 - **IntervalFilter** clusters activities into intervals (several activities during the same interval get merged).
 - **DurationFilter** filters away activities with short duration.

### Extensions
Core **EventWatch** package should only include basic loggers (which?), no event handlers.

Standard **ActivityWatch** package should include core and X11Watcher/WindowsWatcher/OSXWatcher.

Extensions may include extra watchers and loggers. Such as ChromeWatcher or FTPLogger.
