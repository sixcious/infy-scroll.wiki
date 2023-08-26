Toggle on the `AUTO` switch in the bottom-left area of the Window to start an auto-appending session! Pause or resume Auto anytime by clicking the `orange pause/play` button or by entering the Auto Shortcut command.

`Times` is the number of Pages you want appended. `Seconds` refers to how long it will wait on the page before appending the next page. You usually want to increase the seconds in order to not overburden a website's server. Setting the seconds to somewhere between `2` and `5` is a good starting point for most websites.

You can also enable the `Auto Repeat/Slideshow` checkbox and scroll down to each page automatically and repeat from the top. If you want the scrolling effect to be smooth (instead of instant), you can check the `Smooth scroll` checkbox.

If `Show times left` is checked, the extension's icon badge will show you the `Times` remaining; otherwise it will just display `AUTO`.
Note that when Auto is enabled, you will not see error skipping or other action icon feedback badges (if you have `Debug Mode` enabled in the Options).

## Saved Settings
The Auto settings you set (e.g. the AUTO Switch itself and `Times` and `Seconds`) will be saved and will be set up again for you the next time you open the UI Window. However, for your protection, Saves and Database URLs will never auto-activate with AUTO turned on by default the next time you visit the URL.

## Tab Inactivity (Not Auto Appending Pages)
Recent versions of Chromium browsers (Chrome and Edge) have started to require that the tab be focused for chained timers to continue to work in the background as scheduled. Basically, starting around Chromium 111 (released in 2023), after only 1 minute after the tab has lost focus, the Auto content script will now be throttled and only run once per minute until you bring the tab back in focus. This "tab inactivity grace period" has existed for a while, but only used to be 5 minutes in prior versions. Based on the knowledge I have now, I would recommend opening another window with the tab focused and in view while you browse in the other window. Alternatively, you can try using Firefox (which has a slightly more relaxed grace period) or an older Chromium build (e.g. [Chromium 110](https://commondatastorage.googleapis.com/chromium-browser-snapshots/index.html?prefix=Win_x64/1084030/)) for your auto-appending sessions, although I can't officially support older browser versions.

| Chromium Version | Tab Inactivity Grace Period 
| - | - 
| 1 - 87 | Unlimited
| 88 - 110 | 5 minutes, then only runs every 1 minute after
| 111+ | 1 minute, then only runs every 1 minute after

More information about this (unfortunate) change can be found here:  
https://developer.chrome.com/blog/timer-throttling-in-chrome-88/
