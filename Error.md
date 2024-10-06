**Sorry for the inconvenience.**

If you're seeing this page, you might have run into an error with the app. As a last resort, you can try uninstalling and reinstalling it again, although this will clear and reset your entire data.

Here are the following types of error codes with links to solutions on how to fix them:

| Code | Error | Solution |
| ---- | ----- | -------- |
| E1C | The chrome object is undefined | [Solution](#chrome-is-undefined) |
| E2I | Your storage items are missing | [Solution](#your-storage-items-is-missing) |
| E3T | Couldn't query for this tab | [Solution](#) |
| E4S | The content script couldn't load | [Solution](#) |
| E5X | An exception was encountered | [Solution](#exception-encountered) |

### Chrome is undefined
The Browser base object, `chrome`, is undefined 
If chrome is undefinedYou may have tried installing it in a private or incognito window and it doesn't yet have permission to run in that context.
To make it work in Private or Incognito Windows, you'll want to go to your Browser's Extension Options. The steps differ depending on the browser you are using:

#### Chrome
1. Navigate your browser to `chrome://extensions`
2. Find **Infy Scroll** in the Extension List and click the **Details** Button
3. Toggle on `Allow in Incognito`

#### Edge
1. Navigate your browser to `edge://extensions`
2. Find **Infy Scroll** in the Extension List and click the **Details** Button
3. Check `Allow in InPrivate`

#### Firefox
1. Navigate your browser to `about:addons`
2. Click **Infy Scroll** and then click the **Details** Tab
3. Check `Run in Private Windows`

### Storage Data Fix
Your storage data somehow got reset or corrupted and needs to be reset. 
To fix storage or data issues, you can try reseting your data normally:
1. Go to the Options Screen; if you notice a lot of empty or blank settings, you likely have missing or corrupt data
2. If you are able to, click on the **DATA** section in the navigation menu
3. Click the **Reset Data Button** and then click **YES** to reset your data

If the Options screen is blank or non-functional and you are unable to reset your data normally, try the following:
1. **Right Click > Inspect** anywhere on the Options screen to open up your browser's DevTools
2. Click on **Console** tab
3. In the Console, type and enter the following command: `Options.resetData();`
4. If successful, the data should be reset and you can try refreshing the page to see if the Options screen is functional again
5. If you are relying on optional data like Databases in Infy Scroll, go to the DATABASES section and re-download them

As a last resort, you can try uninstalling and re-installing it again although this will clear all your data, including any saved data.

### An exception was encountered
This error indicates that the app ran into an exception at runtime. Exceptions can be caused by a wide variety of issues so the best way to resolve this is to [report an issue](#report-an-issue).

### Report an Issue
Remember, you can always [open an issue](https://github.com/sixcious/infy-scroll/issues) and I'll reply to you as soon as I can.
