Toggle on the `AUTO` switch in the bottom-left area of the Window to start an auto-appending session! Pause or resume Auto anytime by clicking the `orange pause/play` button or by entering the Auto Shortcut command.

`Times` is the number of Pages you want appended. `Seconds` refers to how long it will wait on the page before appending the next page. You usually want to increase the seconds in order to not overburden a website's server. Setting the seconds to somewhere between `2` and `5` is a good starting point for most websites.

You can also enable the `Auto Repeat/Slideshow` checkbox and scroll down to each page automatically and repeat from the top. If you want the scrolling effect to be smooth (instead of instant), you can check the `Smooth scroll` checkbox.

If `Show times left` is checked, the extension's icon badge will show you the `Times` remaining; otherwise it will just display `AUTO`.
Note that when Auto is enabled, you will not see error skipping or other action icon feedback badges (if you have `Debug Mode` enabled in the Options).

## Persistence
The Auto settings you set (e.g. the AUTO Switch itself and `Times` and `Seconds`) will be remembered and will be set up again for you the next time you open the UI Window. However, Saves and Database URLs will never auto-activate with AUTO turned on by default.

## Focus (Not auto appending pages)
Recent versions of Chromium browsers (Chrome and Edge) -- starting around Version 114, or June 2023 -- have started to require that the tab be focused for Auto to continue to work in the background. Eventually, after a set period of time (~1 minute), it will stop appending pages until you bring the tab back in focus. Based on the knowledge I have now, I would recommend using Firefox or another browser (e.g. pre 114 Chromium) for your auto-appending sessions, or to open another window with the tab focused and in view while you browse in the other window. Although I did not find it to help, you could also try disabling the "Memory Saver" setting found here to see if it helps: `chrome://settings/performance`.