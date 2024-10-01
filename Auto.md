To start an AUTO session, you can toggle on the `AUTO Switch` in the bottom-left area of the UI Window, set the Auto Settings, and then click the `ACCEPT Button`.

Infy Scroll Only: You can also quickly enable an AUTO appending session by using the `Auto append ten pages` Keyboard or Context menu shortcut.

## Auto Settings

#### Times
`Times` is the number of times you want to perform the action.

#### Seconds
`Seconds` refers to how long it will wait on the page before performing the action again. You usually want to increase the seconds in order to not overburden a website's server. Setting the seconds to somewhere around `5` is a good starting point for most websites to avoid getting IP banned.

#### Slideshow
You can also enable the `Auto Slideshow` checkbox and scroll down to each page automatically and repeat from the top. If you want the scrolling effect to be smooth (instead of instant), you can check the `Smooth scroll` checkbox.

#### Show Times Left
If `Show times left` is checked, the toolbar icon badge will show you the `Times` remaining; otherwise it will just display `AUTO`.

#### Show Button
If you want to have an Auto Pause/Resume Button appear on the page, check this option.

#### Unlocked Auto Settings
It's possible to set the Times to a higher value than the maximum or the Seconds to a lower value than the minimum, but you must have Special Mode enabled (Heart Button).

## Pausing/Resuming Auto

You can pause or resume Auto in a variety of ways:
1. Click the `orange pause/play` button in the UI Window
2. Click the `orange pause/play` button on the web page itself (if the option is set)
3. Enter the Auto Shortcut command (if set)
4. Select the Auto context menu item (if enabled)

## Stopping Auto

You can stop Auto by:
1. Clicking the Power Off Button in the UI Window
2. Toggle the AUTO Switch off and click ACCEPT Button again in the UI Window
3. Enter the Turn On/Off Shortcut command (if set)
4. Select the Turn On/Off context menu item (if enabled)

## Saving Auto Settings

The Auto settings you set (for example, the AUTO Switch itself being on and `Times` and `Seconds` values) will be saved and will be set up again for you the next time you open the UI Window. However, for your protection, the app will never auto-activate with AUTO turned on by default the next time you visit a URL; you must manually open the UI Window and click the ACCEPT Button to re-enable AUTO.

## Tab Inactivity - Not Auto Appending Pages (Infy Scroll Only)

Recent versions of Chromium browsers (Chrome and Edge) have started to require that the tab be focused for chained timers to continue to work in the background as scheduled. Basically, starting around Chromium 111 (released in 2023), after only 1 minute after the tab has lost focus, the Auto content script will now be throttled and only run once per minute until you bring the tab back in focus. This "tab inactivity grace period" has existed for a while, but only used to be 5 minutes in prior versions. Based on the knowledge I have now, I would recommend opening another window with the tab focused and in view while you browse in the other window. Alternatively, you can try using Firefox (which has a slightly more relaxed grace period) or an older Chromium build (e.g. [Chromium 110](https://commondatastorage.googleapis.com/chromium-browser-snapshots/index.html?prefix=Win_x64/1084030/)) for your auto-appending sessions, although I can't officially support older browser versions.

| Chromium Version | Tab Inactivity Grace Period 
| - | - 
| 1 - 87 | Unlimited
| 88 - 110 | 5 minutes, then only runs every 1 minute after
| 111+ | 1 minute, then only runs every 1 minute after

More information about this (unfortunate) change can be found here:  
https://developer.chrome.com/blog/timer-throttling-in-chrome-88/
