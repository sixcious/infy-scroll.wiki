By far, the most common problem you'll run across is when image thumbnails or video previews aren't loading in the appended pages. This will usually only happen when the Append Mode is either `Element` or `Page`.

Here's an example:

<img src="https://raw.githubusercontent.com/sixcious/infy-scroll/main/assets/help/images-not-loading.png" height="auto" title="Images Not Loading">

#### The Best Solution - Scripts and Styles
The `Scripts and Styles` settings can help fix missing images and broken HTML. Click the `</> Button` in the bottom-right corner of Infy's Window to access these settings.

Try each one of these settings one at a time (separately):
1. `Fix lazily loaded images and media (Automatically or Manually)`
2. `Append each page's scripts (JavaScript)`

The `Append each page's styles (CSS)` option is almost never needed, so you can ignore that setting.

**Just Note:** Script and Style changes will only take effect on the **next page** that is appended. You can `Save` the URL so that Infy will auto-activate with the setting on the next time you reload the page.

#### The Next-Best Solution - Iframe and Element Iframe Modes
If the Scripts and Styles settings didn't help, the next best solution is to change the Append Mode to `Iframe` or `Element Iframe` (if already on `Element` mode). This will force each appended page to run its scripts and styles in an isolated environment and set the images. If that fixes it, you can then `Save` the URL so it will auto-activate in Iframe mode the next time you visit.