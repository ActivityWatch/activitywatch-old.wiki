#### Guidelines to picking stories

Which stories to pick largely depends on what scope the application will have in the future. This is basically a "do everything" vs "do one thing and do it well". The application is obviously likely to go in the latter direction, the question then becomes which thing it is that we should do well. That thing should probably be collection of raw data, transforming and aggregating that data could always be done in the future (by the coming super-intelligent AI of your imagination), while collecting data from the past is not possible.

In the cases where logging all raw data becomes prohibitively storage-expensive we could do in-application transformations of the data. An example is the AFKWatcher which takes mouse & keyboard input and tries to figure out directly if the user is AFK instead of collecting all mouse & keyboard activity for a future program to infer if the user is AFK or not. But even in this case it wouldn't be prohibitively expensive to simply log all input (or at least mouse-movement/sec (in px) or keyboard-presses/sec)

#### Must have
 - Log activity
 - Label AFK/away time
    - No activity for 15 min -> T-00:15 and beyond is AFK until activity resumes
 - Activity detector needs to be extendable with details (for browser activity, terminal multiplexers, bash/zsh, etc.)

#### Nice to have
 - Aggregate activity clientside (by hour/minute) to reduce upload size to Zenobase for people who aren't subscribers
   - Acts as an incentive for people to subscribe by allowing for easily upgrading by reuploading at a higher resolution.
 - Controller support (so controller usage is detected as activity)
 - Detect if media is playing (VLC, YouTube, Netflix, Plex, etc.)
    - Could this be done by checking for audio + if window title indicated media?
 - Log tmux activity (Use `tmux server-info` and others to get data)
 - Log console commands
 - Android & iOS support

 - Application identification
    - Using Wikidata/Wikipedia?
    - Using crowdsourced reporting?
    - Detect category. 
    - Website etc. (using Wikidata/Freebase?)
    - *Wikimedia Commons* has a great set of categories. Google Chrome for example has the category [Google Chrome](https://commons.wikimedia.org/wiki/Category:Google_Chrome), with parent category [Web Browsers](https://commons.wikimedia.org/wiki/Category:Web_browsers) with parent category [Application software by type](https://commons.wikimedia.org/wiki/Category:Google_Chrome) which should be considered the root directory of all categories.
    - Not all applications have easily identifiable categories via Wikidata, for those it might be easiest to parse the first sentence(s) of the Wikipedia article and check for clues.
 - Productivity score
    - Assign discrete or continuous productivity scores to categories, then rate activities according to their category.
    - The ability to manually add productivity 
