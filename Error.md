**Sorry for the inconvenience.** If you're seeing this page, you might have run into an error with the app. Here are the following types of error codes with links to solutions on how to fix them:

| Code | Error | Solution |
| ---- | ----- | -------- |
| E1C | The chrome object is undefined | [Solution](#e1c-the-chrome-object-is-undefined) |
| E2I | Your storage items are missing | [Solution](#e2i-your-storage-items-are-missing) |
| E3T | Couldn't query for this tab | [Solution](#e3t-couldnt-query-for-this-tab) |
| E4S | The content script couldn't load | [Solution](#e4s-the-content-script-couldnt-load) |
| E5P | This is a protected page | [Solution](#e5p-this-is-a-protected-page) |
| E0X | An exception was encountered | [Solution](#e5x-an-exception-was-encountered) |

### E1C The chrome object is undefined
This error indicates that the browser base object, `chrome`, is undefined, which is a severe/catastrophic error. If chrome is undefined, you may have tried installing it in a private or incognito window and it doesn't yet have permission to run in that context. To make it work in Private or Incognito Windows, you'll want to go to your Browser's Extension Options. The steps differ depending on the browser you are using:

**Chrome**
1. Navigate your browser to `chrome://extensions`
2. Find **Infy Scroll** in the Extension List and click the **Details** Button
3. Toggle on `Allow in Incognito`

**Edge**
1. Navigate your browser to `edge://extensions`
2. Find **Infy Scroll** in the Extension List and click the **Details** Button
3. Check `Allow in InPrivate`

**Firefox**
1. Navigate your browser to `about:addons`
2. Click **Infy Scroll** and then click the **Details** Tab
3. Check `Run in Private Windows`

### E2I Your storage items are missing
This error indicates that your storage data somehow got cleared or corrupted and needs to be rebuilt.

To fix storage or data issues, you can try reseting your data.

To reset your data normally:
1. Go to the Options Screen; if you notice a lot of empty or blank settings, you likely have missing or corrupt data
2. If you are able to, click on the **DATA** section in the navigation menu
3. Click the **Reset Data Button** and then click **YES** to reset your data

If the Options screen is blank or non-functional and you are unable to reset your data normally, try the alternative way:
1. Go to the Options Screen and **Right Click > Inspect** anywhere to open up your browser's DevTools
2. Click on **Console** tab
3. In the Console, type and enter the following command: `Options.resetData();`
4. If successful, the data should be reset and you can try refreshing the page to see if the Options screen is functional again
5. If you are relying on optional data like Databases in Infy Scroll, go to the DATABASES section and re-download them

As a last resort, you can try uninstalling and re-installing it again although this will clear all your data, including any saved data.

### E3T Couldn't query for this tab
This error is unlikely to ever occur. The app needs to query the tab to see the URL you are currently on and if this fails, this error will be displayed. There is no solution for fixing this so please [report an issue](#report-an-issue) if you see this error.

### E4S The content script couldn't load
This error indicates the content script could not be injected on the page. It is possible that the page is a protected page and it does not have permission to work on this page. If you feel like the app should be working on the page, please [report an issue](#report-an-issue).

### E5P This is a protected page
This error is the most common error you'll see. It occurs whenever you try invoking the toolbar icon on protected browser pages, extension pages, the new tab page, or any URL in which it doesn't have permission to work on. For example, this can also include pages like your browser's web stores (e.g. the Chrome Web Store or AMO). If you feel like the app should be working on the page, please [report an issue](#report-an-issue).

### E0X An exception was encountered
This error indicates that the app ran into an exception at runtime. Exceptions can be caused by a wide variety of issues so the best way to resolve this is to [report an issue](#report-an-issue).

### Report an issue
Remember, you can always [report an issue](https://github.com/sixcious/infy-scroll/issues) and I'll reply to you as soon as I can.

### Last resort option
Important: As a last resort, you can try uninstalling and reinstalling it again, although this will clear and reset your entire data.