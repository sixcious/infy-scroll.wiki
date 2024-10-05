**Sorry for the inconvenience.**

If you're seeing this page, you might have run into an error with the app.

This can be caused by a variety of issues, here are some possible reasons and solutions that can fix them:
1. `storage items is undefined` - Your storage data somehow got reset or corrupted and needs to be reset. [Solution](#storage-data-fix)
2. `chrome is undefined` - You may have tried installing it in a private or incognito window and it doesn't yet have permission to run in that context. [Solution](#private-window-fix)
3. As a last resort, you can try uninstalling and reinstalling it again, although this will clear and reset your entire data.

### Report an Issue
If none of these solutions work, you can also [open an issue](https://github.com/sixcious/infy-scroll/issues) I'll reply to you with a fix as soon as I can.

### Storage Data Fix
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

### Private Window Fix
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