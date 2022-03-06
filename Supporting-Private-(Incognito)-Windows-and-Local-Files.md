If you want Infy to work in Private / Incognito Windows or on your own local files on your computer (useful for `Append Media` mode), you'll want to go to your Browser's Extension Options. The steps differ depending on the browser you are using:

##### Chrome
1. Navigate your browser to `chrome://extensions`
2. Find **Infy Scroll** in the Extension List and click the **Details** Button
3. Toggle on `Allow in Incognito` or `Allow access to file URLs`

##### Edge
1. Navigate your browser to `edge://extensions`
2. Find **Infy Scroll** in the Extension List and click the **Details** Button
3. Check `Allow in InPrivate` or `Allow access to file URLs`

##### Firefox
1. Navigate your browser to `about:addons`
2. Click **Infy Scroll** and then click the **Details** Tab
3. Check `Run in Private Windows`

### Appending Local HTML Files
In addition to appending local media/image files on your computer (using the `Media` Append Mode), it's also technically possible to load local HTML files (using the `URL List` or `Increment URL` Action and the `Page` or `Element` Append Modes, but you need to tell your browser it's OK to do so. It's a complex security issue, primarily because browsers don't want JavaScript code to be able to load your other local files without your permission.

So, the way you tell your browser to disable the security constraint is:

- Chrome/Edge: Start the browser from the command line with the [`--allow-file-access-from-files` flag](https://stackoverflow.com/a/18587027)
- Firefox: Navigate to `about:config` and set `privacy.file_unique_origin` to `false`

(Note: I obviously can't recommend leaving this setting on permanently!)