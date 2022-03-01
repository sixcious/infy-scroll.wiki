<img src="https://raw.githubusercontent.com/sixcious/assets/main/infy.png" height="600" align="left" title="Infy">

## Report a Problem
Is something not working right, or is there a feature that you'd like to see in Infy?
Please, before leaving a low rating or review, you can [open an Issue on GitHub](https://github.com/sixcious/infy-scroll/issues). I'll be notified about it immediately and reply to you with a fix as soon as I can!

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

## No Toolbar Icon
After installing Infy, you should see its `Infinity` icon show up on your toolbar. If you aren't seeing it, please follow these steps (depending on your browser).

##### Chrome
1. Click the `Puzzle Piece` icon on your toolbar next to the browser's menu
2. Find the extension in the list and click the `Pin` button

<img src="https://raw.githubusercontent.com/sixcious/infy-scroll/main/assets/help/toolbar-chrome.png" height="auto" title="Chrome Toolbar">

##### Firefox
1. From the main `Browser Menu`, click `Customize (Paintbrush Icon)`
2. You will be taken to a new tab (`Customize Firefox`) containing the `Overflow Menu`, which contains various browser icons and extension icons mixed in
3. Drag the extension icon to your toolbar
4. Click the `Done` button
5. **Note:** If that doesn't work, you may have to click the `>>` (Overflow Menu Icon) to find the extension and right click it and select `Unpin from Overflow Menu`

<img src="https://raw.githubusercontent.com/sixcious/infy-scroll/main/assets/help/toolbar-firefox-overflow-menu.png" height="auto" title="Firefox Toolbar - Overflow Menu">

## Android Support
Chrome and Edge for Android currently don't support extensions; however, Infy can work on Android using the Firefox Nightly browser!

Here's how:
1. Install [Firefox Nightly from the Google Play Store](https://play.google.com/store/apps/details?id=org.mozilla.fenix)
2. Follow the directions in this [Blog Post](https://blog.mozilla.org/addons/2020/09/29/expanded-extension-support-in-firefox-for-android-nightly/) and create a Firefox Account with a `Collection` of your favorite extensions
3. Add [Infy Scroll](https://addons.mozilla.org/firefox/addon/infy-scroll/) to your `Collection` and then install it in Firefox Nightly using the above directions

Just Note: Some Database URLs may not work correctly on your device because the mobile version of the website is coded differently than the desktop version. This is notably the case with Google Search, so you'll need to configure Infy to work on some of these mobile websites manually.

## Getting Started
The first couple things you will want to do after adding Infy are to:
1. Setup the AutoPagerize Database
2. Learn how to Save a few URLs **(Optional)**
3. Allow Access to Incognito/Private Windows or Local File Access **(Optional)**

## AutoPagerize Database
After you install Infy, it should automatically download the AutoPagerize Database, allowing it to work out of the box on thousands of websites. You can then proceed to setting the single-most important setting in Infy:

#### The Most Important Setting: "Auto-activate on all Database URLs"
The single-most important setting in Infy Scroll is that little itty bitty checkbox called `Auto-activate on all Database URLs`, which is checked on by default. This controls if Infy should activate on all those thousands of Database URLs by default, and how you filter the URLs. Depending on how it is checked, you will have two types of filters: a blacklist or a whitelist.

#### Database Blacklist ("Allow all Database URLs except these ones...")
When you have the `Auto-activate` checkbox checked, you'll have a `Database Blacklist.` **This lets you allow all Database URLs by default, but specify a small "blacklist" of URLs that Infy should never auto-activate on.** This is useful for entering in sites that have outdated Database settings, or where the websites no longer work right in AutoPagerize mode (e.g. missing images).

#### Database Whitelist ("Disallow all Database URLs except these ones...")
When you uncheck the `Auto-activate` checkbox, you'll instead have a `Database Whitelist`. **This lets you disallow all Database URLs by default, but specify a small "whitelist" of URLs that Infy is allowed to auto-activate on.** This is useful if you only need Infy to auto-activate on just a **few URLs**. For example, you could just enter `www.google.com/search` in your Database Whitelist, and Infy will only activate on Google Search. You could also have no URLs in the whitelist, and Infy simply won't activate on any Database URL whatsoever.

#### Example Blacklist/Whitelist URLs
1. `www.google.com/search` - This `Substring Pattern` will disallow (or allow) any URL that has the substring `www.google.com/search` in it
2. `*google.com/*` - This `Wildcard Pattern` is a more general form of the above
3. `/^https?://www\.google(\.com|\.co\.jp)/search/` - This `Regular Expression`, as indicated by the surrounding `/` characters, gives a more fine-tuned restriction of the above Patterns
4. `"https://www.google.com/search?q=this-exact-url"` - This `Exact` URL, as indicated by the surrounding `"` characters, will only match this one (single) URL
5. `(^https?://.)` - This `Database` URL, as indicated by the surrounding `( )` characters, will only match the generic database URL `^https?://.` so you can disallow it specifically from ever being used while still keeping all the other Database URL rules

#### About Generic Database URL Patterns and the Microformat
Inside the AP Database are what's known as generic (short) URL patterns that cover a wide range of URLs -- essentially, any URL that starts with `http`. You may wish to exclude these generic `http` Database URLs inside your Blacklist, as they sometimes get the wrong page element. For example, you may notice the page element is something inside a footer at the bottom, and you may find this incorrect behavior to be annoying.

There is also something called a `Microformat` which has a URL pattern of `.*`, or virtually any URL. However, the Microformat only applies when a website decides to go out of its way to use a specific AP class name for its page element (specifically, `autopagerize_page_element`). Therefore, you generally don't need to worry about excluding the Microformat.

Here's a selected list of the Generic Database URL Patterns you may want to exclude:
1. `.*` (The Microformat)
2. `^https?://.`
3. `^https?://..`
4. `^https?://...`
5. `^https?://.+`

#### Database Auto-Update Schedule
Infy lets you specify how often it should auto-update the database, from 1-7 Days. It's recommended to keep this at 1 or 2 days, as websites can change their settings at any time. You can set it to 0 to disable auto-updating.

#### Contributing to the AutoPagerize Database
The AP Database is located at: [http://wedata.net/databases/AutoPagerize/items](http://wedata.net/databases/AutoPagerize/items).

Unfortunately, the Login API that Wedata uses is OpenID, which is slowly being phased out. However, there are still a couple of OpenID providers available that you can use to create an account. Although not intended for this purpose, the provider I last used and recommend is this one: https://openid.dbcls.jp/

If you know a little XPath and would like to help out, I hope you'll consider it!

## Saving URLs
If there's a website that's not supported by the AutoPagerize Database, or if you want to override a Database URL with your own settings, you can manually save it. This lets Infy remember the settings you saved and auto-activate using those settings. Saved URLs will always have higher priority over Database URLs.

You can save URLs by clicking the `Heart Button` in the top-right corner of Infy's Window.

You can then enter the URL to save, and choose between three types:
1. `Pattern`
2. `Regular Expression`
3. `Exact`

#### Saving URLs - An Important Reminder
In order to actually save the URL, you must click the `YES` in the dialog and then also click the `ACCEPT` Button in the UI Window to finalize the save.

#### Pattern
Saving a Pattern lets you match multiple URLs easily in two ways:

1. As `Substring Patterns`
2. Or as `Wildcard Patterns`

For example, you could save a `Substring Pattern` like `www.example.com/pictures/` to match all URLs that have the characters `www.example.com/pictures/` included anywhere in them (hence, as a substring). This allows you to easily shorten a URL to match multiple URLs. For example, say you're on `https://www.google.com/search?q=my-cool-search-term`. You could shorten the URL to the substring `https://www.google.com/search?` to match all Google Search URLs.

If you include at least one `*` character, your pattern will be treated as a `Wildcard Pattern.` For example, you could save a `Wildcard Pattern` like `*www.example.com/*/*` to match both `https://www.example.com/pictures/` and `https://www.example.com/videos/`.

#### Regular Expression
Save a regular expression for more fine-tuned matching and wildcard matching.

Important: When entering Regular Expressions, you must escape (prepend) the following special characters with a backslash character `\` if you want to match them literally:

`. ? \ ^ $ * + | ( ) [ ] { }`

For example, if you wanted to match `.com` literally you would need to write it as `\.com` and not `.com` because `.` is a special regex character and is assumed to mean "any character" unless you escape it.

##### An Example Regular Expression
`^https?://www\.example\.com/.*/`

This Example Regular Expression will match any URL that is like `https://www.example.com/*/`.

Here are some notes explaining the regex:

1. The `^` at the beginning indicates the URL must start with `http`
2. The `?` after the `s` indicates that the preceding `s` character is optional (i.e. `http` or `https` would both match)
3. We escaped the dots in the URL with a backslash character so we can match them literally as dots i.e `\.example` and `\.com`
4. Finally we then used the dot in `.*` as a regex special character (not escaped) so we can use the `.` to mean "any character" followed by the `*` (0 or more "any characters")

##### Regular Expression Practice
Regular Expressions can be some complex stuff! If you need help practicing regular expressions, the following website is very helpful: [https://regex101.com](https://regex101.com).

Here are two important things to keep in mind when using it:

1. Make sure you set the `Flavor` to `ECMAScript (JavaScript)`
2. Normally, you also need to escape the forward slash `/` character with a `\` (i.e. `https?:\/\/`, but you don't have to escape those forward slash characters in Infy Scroll because Infy uses the [RegExp Constructor](https://javascript.info/regexp-escaping#new-regexp) instead of the [Literal / Slash](https://javascript.info/regexp-escaping#a-slash) method to compile your regular expressions, which doesn't require this character to be escaped

#### Exact
This is the least commonly used option and is only used to match an exact URL (single URL) or, more commonly, when using the `Increment URL` action and when you manually changed the selection in the URL to increment. In the latter case, Infy will actually remember the URL as a "pattern" and ignore the selection you selected, so it will match against multiple URLs. For example, say you wanted to save a URL like `https://www.example.com/page1/section1` and Infy pre-selected the second `1`, but you wanted to increment the first `1` instead. You can paste in the URL exactly like this, and Infy will know that it should auto-activate on any URL that is like `https://www.example.com/page?/section1` where the `?` can be any number.

### Whitelist
Don't need to save each URL individually with its own settings? You can go into Infy's Options under `SAVES` and check the `Whitelist Checkbox` to enable this. Infy will auto-activate itself using the Default Infinite Scroll (Action and Append) settings. The URLs in your Whitelist can be full URLs like `https://www.google.com/search` or even shortened URLs like `google.com/search`. Just note that Infy will activate on any URL that matches what you enter!

## Backup and Restore Data
You may wish to backup (export) and restore (import) your data if you're transferring to another device, another browser, or as a general precaution. Starting in Version 0.7, you may backup your data by going to `Options` > `Backup`. You will see two buttons:
1. Backup Data ...
2. Restore Data ...

#### Backup Data
Click the `Backup Data ...` button to open a dialog that can let you download your data to a text file in JSON format. If for some reason you can't download the file, copy and paste the data from the text input into a text file manually. (Be sure that the data starts with `{` and ends with `}`.

#### Restore Data
Click the `Restore Data ...` button to open a dialog that can let you upload your data. Select, copy, and paste the entire contents of the backup text file into the text input and click the button. This will restore your data.

#### Backup and Restore FAQ
Q: Can I backup/restore data between different browsers (e.g. Chrome to Edge)? A: Yes.

Q: Can I restore an older version's data into a newer version (e.g. Version 0.7 to Version 0.8)? A: Yes.

Q: Can I do a combination of 1 and 2 (e.g. Chrome 0.7 to Edge 0.8)? A: Yes.

## Supporting Private (Incognito) Windows and Local Files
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

## Turning Infy On and Off
Infy has a "global" on/off state. This lets you basically turn the extension on/off without having to disable it through your browser. When Infy is off, it will never auto-activate on Saved URLs or Database URLs. This is useful so you can refresh the page and keep it from auto-activating when you don't want it to, without having to delete your saves or uncheck the Database Auto-activate checkbox.

##### Turning Infy Off - Important Note 1
When you turn Infy off, **Infy sends a message to all other tabs telling them to stop.** This includes other tabs that may be running in Auto mode. Therefore, think of this as a "global" on/off switch, and not as an individual tab function. (However, when you turn Infy back on, it does not send a message to the other tabs telling them to start again. You'll need to go to the tab and turn it back on again or refresh the page.)

##### Turning Infy Off - Important Note 2
When you turn Infy off, it will still "remember" its current state of what you were doing on that page. So when you try turning it back on, it will pick up right where you last left off on the last page (except in the case of AUTO)! So, don't be scared of that Red Turn Off Button, and use it when you need to.

#### Turning Infy Off
There are three ways to turn Infy off:
1. Click the `Red Turn Off Button` in the Button Controls UI
2. Click the `Toggle Switch` in the `UI` section of Infy's Options
3. Enter the `Off` keyboard shortcut (See the `Shortcuts` section in the Options)

#### Turning Infy On
Likewise, there are three ways to turn Infy back on:
1. Click the `Accept Button` in the Setup UI
2. Click the `Toggle Switch` in the `UI` section of Infy's Options
3. Enter the `Down` keyboard shortcut (See the `Shortcuts` section in the Options)

## Element Picker
Infy comes equipped with its own custom-made Element Picker ("EP" for short). The EP lets you pick an element on the page and then it generates a CSS Selector or XPath expression. You can then click the `Check Button` to save the Selector or XPath rule. Afterwards, click on the Toolbar Icon again to see the rule you saved and make any adjustments if needed. Finally, click the `ACCEPT` Button to finalize your settings.

### How to find the Next Link using the EP
Finding a rule for the next link might prove to be tricky. The problem is that the next link's position generally "moves" around from page to page, so your rule needs to be robust enough for it to work on *any* possible page, not just the current page you're on.

Important: When finding the next link, you almost always want to be looking for `A` elements. If you click on a "link" and it isn't an `A` (perhaps it's an `SVG` or `SPAN`), try using the DOM Traversal Buttons to move up or down until you reach the `A`. If there simply isn't an `A`, the website may not be using links, but rather its own JavaScript code to navigate you to the next page, in which case you won't be able to generate a Next Link rule.

#### Strategy 1 - Generate a rule for the next link directly
Your first strategy should be to click on what you "think" is the next page's link. So, if you're on Page 1, and you click on the `>` Link or `Next` Link, look closely at the Selector or XPath. If you see `nth-child` (for Selector) or `[1-9]` (for XPath) anywhere in the last segment of the generated rule, this will probably fail eventually, because the rule is trying to use the position of the link, and the website is likely going to be moving that around as you go from page to page. If the website is using unique class names for the next link, the generated rule should hopefully be robust enough to work.

#### Strategy 2 - Generate a rule for the current page and then modify it to go to the next sibling
Instead of trying to generate a rule for the next link directly, try generating one for the current page. So if you're on Page 1, click on the `1` in the paginated list. Now, look at the generated rule for the `1`. Does it point to a different tag name (anything that's not an `A`) or have a unique class name in its rule? If so, and if it doesn't have the `nth-child` (for Selector) or `[1-9]` (for XPath) try accepting that.

Important: Before settling on the current page rule, make sure you can go to the next link via the EP's `Next Element` DOM Traversal Button (otherwise you may not be on the right "level" and may need to go up or down a level using the buttons).

We now have a rule for the current page number. Now, when you go back to Infy's UI, you'll want to modify the rule as follows to point it to its sibling (the next link) like so:
- Selector: Add ` + a` to the end of the rule.
- XPath: Add `/following-sibling::a` to the end of the rule.

By using this strategy, our rule is basically saying: "Choose the link that follows whatever the current page number is". Since the rule for the current page number is robust, this should hopefully work well enough as we go from page to page.

### How to find the Page Element using the EP
TODO

### How to find a Button using the EP
TODO

## Selector and XPath Rules
Selector and XPath rules let you tell Infy how to find an element on the page (such as a Next Link).

You can enter rules to find the following elements in Infy:
1. The Next Link Action's `Next Rule` (or `Prev Rule`)
2. The Element Append Mode's `Page Element Rule`
3. The Click Button Action's `Button Rule`

#### Using DevTools
Your Browser comes equipped with a neat little toolkit called `DevTools`, which allows you to generate Selector and XPath rules. Here's how to use it:

1. On the page you are viewing, right click on the next link and click `Inspect` from the Context Menu to enter `DevTools`

<img src="https://raw.githubusercontent.com/sixcious/infy-scroll/main/assets/help/devtools-inspect.png" height="auto" title="DevTools - Inspect Element">

2. In `DevTools`, under the `Elements` tab, Right-click the next link HTML element you found (next links are usually inside an `a` element) and click `Copy` followed by `Copy selector` or `Copy Xpath` to get the rule

<img src="https://raw.githubusercontent.com/sixcious/infy-scroll/main/assets/help/devtools-selector.png" height="auto" title="DevTools - Copying the Selector or XPath for the Element">

##### A Note About Generated Selector and XPath Rules
You may want to alter the rule if it seems too verbose/specific. For example, if the rule is for a Next Link but it uses `nth-child`, this may fail on the next page because the link position (`nth-child`) changes on the next page. In this case, you will need to write a custom rule that takes into account `sibling` and/or `parent` relationships.

## Using Infy Manually
If you decide to use Infy manually (by clicking its toolbar icon), there's basically two components in the UI that you'll be dealing with: Actions and Append Modes:

1. Actions - Lets Infy find the next page
2. Append Modes - How the page should be appended

## Actions
In order to find the next page, Infy features 4 different actions at your disposal. Generally, you'll be using either the `Next Link` or `Increment URL` actions most of the time.

1. Next Link
2. Increment URL
3. Click Button
4. URL List

### Next Link
Finding the next link requires an algorithm. Infy's algorithm first attempts to look at the `Next Rule` (Selector or XPath). If it can't find a link using the rule, it then defaults to looking at the `Next Keywords` (found in Infy's Options Page) and trying to parse the page for a link that has one of those keywords. You can edit the rule in Infy's Window and Infy will re-try to find the next link automatically, giving you total control.

#### Prev Link
Need to follow the Previous Link instead? You can change the `Link Type` from Next to Prev and Infy will start using the Prev Rule and Keywords.

#### Finding the Next Link Rule
1. On the page you are viewing, right click on the link
2. `Inspect` to open your Browser's `DevTools`
3. In `DevTools`, under the `Elements` tab, Right-click the HTML link element you found. Hint: next links are usually inside an `a` element
4. `Copy selector` or `Copy Xpath` to get the rule for the link element. You may want to alter the rule if it seems too verbose/specific

##### A Note on Generated Next Links
If you generated the rule using `DevTools` and it uses `nth-child` (Selector) or `[Number]` (XPath), this rule may fail to find the link on the next page in the HTML Markup. For example, imagine a paginated list of numbered links like `Page 1, Page 2, Page 3, ...`. Now, say you're on Page 1 and the generated Selector rule found `Page 2` to be the 2nd element in the list and therefore used `nth-child(2)`. While this will work to find Page 2, it won't work to find Page 3 (and future pages) because Page 3 is the 3rd element, or `nth-child(3)`, and your rule, which was using `nth-child(2)`, won't work anymore. In this case, you will need to write a custom rule that takes into account `sibling` and/or `parent` relationships.

#### Next Prev Link Algorithm (Rules and Keywords)
Infy's algorithm is designed to try to find the next or prev link first via the Selector or XPath rule, and then fall back to parsing the page using the Keywords. However, this "test" on whether to use the keywords is only done the first time it tries to find the link.

##### Next Link Algorithm: An Example
For example, say Infy found the next link using the rule initially (on page 1), and then fails to find the next link using the rule on page 2. Infy **won't** fall back on the keywords in that situation and will give up. **In other words, Infy will only try using Keywords if it failed to find the next page the very first time on page 1** (but it will continue to keep using the keywords on subsequent pages since it knows it failed to do it using the rule on page 1).

After spending several hours testing several websites, I found this strategy to hit that "just right" Goldilocks approach and keep it from being too aggressive.

##### Database URLs Won't Default to Keywords
This principle also applies to Database URLs, which are always designed to have an XPath rule to find the next link. You'll never see Infy fall back to using keywords on these URLs.

##### Overriding The Algorithm
That said, you can always override this and have Infy always fall back on Keywords no matter what. You can do this by manually going into Infy's Popup Window and entering the Setup and checking the `Look for links using Keywords if the Rule fails` checkbox.

### Increment URL
Incrementing a URL is fairly straightforward: simply select the part of the URL you want incremented, and Infy will increment it based on the settings you set. The `Base Type` should be `Default` (or `Base 10`) for most numbers, however Infy can increment all sorts of things, from Dates to Roman Numerals and even Custom Alphabets.

#### Decrementing URLs
Need to decrement instead? Just negate the `Interval` and use a negative number like -1.

### Click Button
If the website you're dealing with doesn't have a next link or incrementable URL, this will be your next-best option. Some websites have an annoying `Load More Button`, and Infy can click that button for you as you scroll. You'll need to provide the rule for the button the same way you did for finding the next link.

##### Finding the Button Rule
1. On the page you are viewing, right click on the button
2. `Inspect` to open your Browser's `DevTools`
3. In `DevTools` under the `Elements` tab, Right-click the HTML button element you found. It's usually going to either be a `button` or `a` element
4. `Copy selector` or `Copy Xpath` to get the rule for the button element. You may want to alter the rule if it seems too verbose/specific

### URL List
Already have a list of URLs you want Infy to append? Simply paste them in the input and Infy will append each one as you scroll down. Just make sure the following requirements are met:
1. The page you are currently on matches the same domain of all the pages in your list. Infy can only append URLs that belong to one domain, and you need to be already on that domain. In other words, your list can't feature URLs from two different domains like `google.com` and `microsoft.com`, it's only one or the other.
2. The URLs must be full URLs and start with a protocol, like `https://`. This is so Infy doesn't get confused and treat your URLs like they're relative URLs. For example, a full URL should look something like: `https://www.google.com/page1`, *not* `www.google.com/page1` or `google.com/page1`.
3. The URLs must be separated by line breaks.

Infy can also auto-append all the URLs if you toggle on `Auto`. In this case, you can put any value in the `Times` input since Infy will automatically use the length of your URL List as the `Times`.

## Append Modes
Infy features the following 4 append modes:
1. Page
2. Iframe
3. Element (AutoPagerize)
4. Media

### Page
Both Page and Iframe modes are similar and will append the full page (including header and footer). Generally, you should try using the Page append mode first as it's the fastest/simplest option to use. This will simply append the next page's HTML to the existing document as is. However, you may notice some broken HTML or images, in which case you will want to try the Iframe mode instead.

### Iframe
As mentioned, Iframe mode is similar to Page mode and appends the full page. The difference is that the Iframe mode wraps *each* page in an [Inline Frame](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe). This puts each page in its own separate "environment" so that styles and scripts work properly for each appended page. The net effect is that this will *usually* help keep the HTML or images from breaking, but it will run a bit slower and consume more memory. If you notice broken HTML or images when using Page mode, you should try Iframe mode instead. If this fixes the issue, consider saving the URL so it always activates in Iframe mode the next time you visit or refresh the page.

#### Wrapping Page 1 in an Iframe
This setting is useful on some websites where there may be a sticky header or nav bar that keeps following you as you scroll the page. Wrapping Page 1 in an Iframe will encapsulate it so that Page 1 will not affect the other appended pages as you scroll. Note though that this setting will only work if Infy hasn't yet been enabled ("ON") on the page, so you may need to turn it off and then refresh the page first before enabling it.

#### A Quirk About Iframe Mode (Clicking Links):
If you click a link from one of the appended pages in Iframe mode, that one single appended page will navigate to the linked page, without affecting your other appended pages. In other words, the **entire browser tab you are viewing won't refresh**, so you'll still be able to scroll back up and down and view more appended pages.

However, if the link you clicked on points to a different domain, **you won't see the new page at all.** For example, say you are on `Google Search` and have Iframe mode on. If you click on one of the search result links, and it points to, say, `Amazon.com`, the new Amazon Page won't show up. This is because we can't serve content from two different domains on the same "tab page." If the Google Search link had instead pointed to a page on `Google.com`, the page would load fine.

To combat this click-link behavior, you can right-click the link and have it open in a new tab. This is a little annoying, but it's one of the few compromises in Iframe mode.

#### Sites that don't support Iframes
Unfortunately, some websites won't work in Iframe mode. Infy will try and let you know when this happens by displaying a message in red on the bottom of the page. This is almost always because the site cautiously set their [X-Frame Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options) to `DENY` instead of `SAMEORIGIN`. It is possible to install an extension to override this behavior so that the site's X-Frame Options change to SAMEORIGIN, which will then allow it to "frame" itself, so to speak. If there is demand for it, I can create such a separate extension that can do this.

### Element (AutoPagerize)
The Element mode basically mimics the AutoPagerize extension. This mode only appends specific elements on the page (like a specific div's child elements or a table's rows) instead of the entire page. This requires you to enter a `Page Element Rule`, but it provides the most seamless appending experience compared to the two other Full Page modes (Page and Iframe).

##### Finding the Page Element Rule
1. Right-click somewhere on the page
2. `Inspect` to open your Browser's `DevTools`
3. In `DevTools`, under the `Elements` tab, observe the HTML structure of the page and try to find the nearest "parent" element that contains all the child elements that you want to append. For example, a parent div or table that contains all the child image thumbnails or data rows you want appended
4. Right-click the HTML "parent" element you found
5. `Copy selector` or `Copy Xpath` to get the rule for the parent element. You may want to alter the rule if it seems too verbose/specific
6. You can simply add `> *` (Selector) or `/*` (XPath) to the rule for the parent to target all its child elements

##### Page Element Rule - A Real Example
URL: [https://safebooru.org/index.php?page=post&s=list](https://safebooru.org/index.php?page=post&s=list)

On Safebooru, we'd like to append just the thumbnail image elements. Following the above instructions, we inspected the page and found that the "parent" element containing the child elements with the thumbnail images to be the `div` with the following Selector and XPath:
- Parent Element Rule (Selector): `#post-list > div.content > div:nth-child(1)`
- Parent Element Rule (XPath): `//*[@id="post-list"]/div[2]/div[1]`

We now have our parent element. Since we simply want all the child elements of the parent, we can simply add the `> *` (Selector) or `/*` (XPath) to the parent rule and get our final page element rule:
- Page Element Rule (Selector): `#post-list > div.content > div:nth-child(1) > *`
- Page Element Rule (XPath): `//*[@id="post-list"]/div[2]/div[1]/*`

##### Element Iframe Mode
The `Element Iframe Mode` Checkbox offers you a hybrid approach of the Iframe and Element append modes. If you notice blank or empty pages, images that aren't being loaded, or other issues, give this setting a try. It just might be what you need.

##### What About the Insert Before Rule?
The Insert Before rule is completely optional and not something you really need to worry about in most cases. It simply allows you to adjust the insertion point of the page elements. It's useful for keeping some annoying footers or paginated dividers out of view on some websites. However, to give you an idea of how uncommonly used it is, out of all 3,000+ AutoPagerize Database URLs, only about 40 had Insert Before rules written for them (and several of them weren't even working). So, that's only about 1% of all URLs.

### Media
Media mode is for when you are viewing media/image files directly, e.g. the URL ends in `001.jpg` and is pointing directly to the file. This mode can only be used when you are using the following actions:
1. Increment URL
2. URL List

In other words, the URL must be sequential (either incrementable, or you provide the list yourself). The reason why you can't use Next Link or Click Button is because those actions need to find an HTML element on the page (a link or a button), and if you are directly viewing an image, there obviously won't be an HTML element besides the image.

In this mode, Infy will attempt to fetch the next image (e.g. `002.jpg`) and append it directly on the page, below the previous image, and keep doing so as you scroll down

#### Viewing Local Media Files
This mode can also be useful when you are viewing images on your computer locally in a directory. For example, you can navigate to `file:///C:/Users/My/Pictures/001.jpg` in your browser and use Infy's Increment URL action to append all your pictures starting from `001.jpg` to `100.jpg` (or however many you have) all on the same page. Just ensure you have [Allow access to file URLs](#supporting-private-incognito-windows-and-local-files) toggled on in your Browser's Extensions Options for Infy Scroll. You can also use Auto and Slideshow modes while doing this.

## Scripts and Styles
The `Scripts and Styles` settings can help fix missing images and broken HTML. Click the `</> Button` in the bottom-right corner of Infy's Window to access these settings.

<img src="https://raw.githubusercontent.com/sixcious/infy-scroll/main/assets/help/scripts-and-styles.png" height="auto" title="Scripts and Styles">

These settings allow you to append each individual page's scripts or styles or fix lazily loaded images. Unfortunately, built-in Custom Scripts are currently not yet supported, but the Custom Scripts section provides a workaround.

## Example Website
.

## Missing Images
By far, the most common problem you'll run across is when image thumbnails or video previews aren't loading in the appended pages. This will usually only happen when the Append Mode is either `Element (AutoPagerize)` or `Page`.

Here's an example:

<img src="https://raw.githubusercontent.com/sixcious/infy-scroll/main/assets/help/images-not-loading.png" height="auto" title="Images Not Loading">

### The Best Solution - Scripts and Styles
The `Scripts and Styles` settings can help fix missing images and broken HTML. Click the `</> Button` in the bottom-right corner of Infy's Window to access these settings.

Try each one of these settings one at a time (separately):
1. `Fix lazily loaded images and media (Automatically or Manually)`
2. `Append each page's scripts (JavaScript)`

The `Append each page's styles (CSS)` option is almost never needed, so you can ignore that setting.

**Just Note:** Script and Style changes will only take effect on the **next page** that is appended. You can `Save` the URL so that Infy will auto-activate with the setting on the next time you reload the page.

### The Next-Best Solution - Iframe and Element Iframe Modes
If the Scripts and Styles settings didn't help, the next best solution is to change the Append Mode to `Iframe` or `Element Iframe` (if already on `Element` mode). This will force each appended page to run its scripts and styles in an isolated environment and set the images. If that fixes it, you can then `Save` the URL so it will auto-activate in Iframe mode the next time you visit.

### Infy's Custom Scripts - An Attempt to Fix Missing Images So You Don't Have To
For some popular websites, Infy has some `Custom Scripts` built into it that will fix the images so you don't have to go into `Scripts and Styles` or change the Append Mode to `Iframe` yourself. For example, there are two scripts already included just for Google Search and Microsoft Bing Search. If you wish, you can disable these scripts in Infy's Options Page under the `Extra` section.

## Blank Pages
.

## Custom Scripts
Sometimes you might want to execute custom JavaScript code when Infy appends a new page. For example, you may want to write custom code that fixes missing images or manipulate elements that are being appended to each page.

There's three ways to write a custom script.

### Built-in Custom Scripts (TBD)
The ideal scenario would be to simply paste a custom script inside Infy Scroll's `Scripts and Styles` Dialog. Unfortunately, Chrome is being extremely restrictive about allowing extensions to execute custom JavaScript code in their new Manifest V3 (MV3). Therefore, I'm currently taking a wait-and-see approach to see if they'll permit it. Perhaps wishful thinking, but it could be something as simple as an optional permission/toggle you have to enable. You could then just paste the custom script inside Infy's `Scripts and Styles` Dialog and be done.

### Custom Events
It's possible to write an external custom script that simply listens for a [Custom Event](https://developer.mozilla.org/en-US/docs/Web/Events/Creating_and_triggering_events) to be triggered. AutoPagerize extensions trigger several events like `AutoPagerize_DOMNodeInserted`.

First, make sure you have Custom Events enabled by going into Infy's `Options` > `Extra` section and enabling the following checkbox:

`Trigger Custom Events when new nodes or pages are appended`

Infy supports the three custom events that the original AutoPagerize uses, and for backwards compatibility, the event names are the exact same in case there's a userscript that you want to use (for example, help with lazy loading images). Here's an example userscript from Greasy Fork: [AutoPagerize LazyLoad Assistant](https://greasyfork.org/en/scripts/416710-autopagerize-lazyload-assistant).

Supported Events:
1. AutoPagerize_DOMNodeInserted
2. GM_AutoPagerizeNextPageLoaded
3. GM_AutoPagerizeLoaded

##### AutoPagerize_DOMNodeInserted
This event is probably the most useful of the three, as it gives you access to the actual node that was appended.

Example:
````
document.addEventListener("AutoPagerize_DOMNodeInserted", function(event) {
  const node = event.target;
  const detail = event.detail;
  console.log("AutoPagerize_DOMNodeInserted - A new node was inserted. Its type is: " + node.nodeName);
  console.log("And the node is from the URL: " + detail.url);
  // Do something with this specific node, e.g. fix lazy loading or make it have a border:
  node.style.setProperty("border", "4px solid purple", "important");
}, false);
````

##### GM_AutoPagerizeNextPageLoaded
This event is useful if you want to write a script that does something special when all the nodes have been appended to the page, but you won't have direct access to the individual nodes unless you can query for them specifically.

Example:
````
document.addEventListener("GM_AutoPagerizeNextPageLoaded", function(event) {
  console.log("GM_AutoPagerizeNextPageLoaded - A new page has been appended.");
  // Do something with the nodes, e.g. remove a class or modify their opacity (for demonstration purposes)
  const doc = event.target || document;
  doc.querySelectorAll(".ajax-hide").forEach(node => {
    node.classList.remove("ajax-hide");
    node.style.setProperty("opacity", "1", "important");
  });
}, false);
````

##### GM_AutoPagerizeLoaded
This event triggers whenever Infy simply turns itself `ON`, in case you need to execute a custom script for that type of situation. For example, you could use this event to do one-time initialization work, such as appending a custom stylesheet that will apply to the root document and all the appended pages (assuming they aren't in iframes).

Example:
````
document.addEventListener("GM_AutoPagerizeLoaded", function (event) {
  console.log("GM_AutoPagerizeLoaded - The extension is now \"ON.\"");
  // Create and append a custom stylesheet to the document, e.g. make all the imgs have a pink border and hide the footer!:
  const style = document.createElement("style");
  style.textContent = "img { border: 8px solid pink !important; } footer { display: none !important; }";
  (document.head || document.body || document.documentElement).appendChild(style);
}, false);
````

### MutationObserver
Instead of listening for custom events to be triggered by Infy, you can execute custom JavaScript code via the [MutationObserver](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver) API. This is a bit more crude because it will trigger every time a node is added to the DOM (e.g. every time Infy appends an element). To mitigate this, you could check that the node is the one you want before doing anything with it (for example, checking the node is an `img` or has a specific class name you're targeting).

This is a bit of a generic and rough example, but here's an outline to start with:

```
// 1. Create the MutationObserver
const observer = new MutationObserver(callback);

// 2. Create the callback function the MutationObserver will call
function callback(mutations, observer) {
  for (const mutation of mutations) {
    if (mutation.type === "childList" && mutation.addedNodes.length > 0) {
      const node = mutation.target;
      // Do something with this node and/or its child nodes e.g. change the opacity
      node.querySelectorAll("img").forEach(img => {
        img.style.opacity = "0.5";
      });
    }
  }
}

// 3. Start observing the document
observer.observe(document.body, { childList: true, subtree: true });
```

### Executing Custom Scripts
Since "built-in" scripts are not currently possible, you'll need to write your custom scripts outside of Infy Scroll. There's three ways to do this:

From simplest to complex:
1. Paste the script in your browser's console (`Right Click > Inspect` or `Ctrl+Shift+J`). This won't persist when you refresh the page but is a quick way to test your code
2. Add a new userscript via a Userscript Manager extension like [Violentmonkey](https://github.com/violentmonkey/violentmonkey). (You'll need to tell it which URL you want it to activate on.)
3. Write your own extension. You can develop a local/unpublished extension by enabling your Browser's `Developer Mode` and then have it load alongside Infy Scroll

## Auto
Toggle on `AUTO` in the bottom-left area of the Window to start an auto-appending session! Pause or resume Auto anytime by clicking the `orange pause/play` button or by entering the Auto Shortcut command.

`Times` is the number of Pages you want appended. `Seconds` refers to how long it will wait on the page before appending the next page. You usually want to increase the seconds in order to not overburden a website's server. Setting the seconds to somewhere between `2` and `5` is a good starting point for most websites.

You can also enable the `Auto Repeat/Slideshow` checkbox and scroll down to each page automatically and repeat from the top. If you want the scrolling effect to be smooth (instead of instant), you can check the `Smooth scroll` checkbox.

If `Show times left` is checked, the extension's icon badge will show you the `Times` remaining; otherwise it will just display `AUTO`.
Note that when Auto is enabled, you will not see error skipping or other action icon feedback badges (if you have `Debug Mode` enabled in the Options).

## Multi Incrementing
Multi lets you increment up to 3 parts of the URL individually, simultaneously, or in ranges. You can even increment the same selection in multiple ways (for example, different intervals)! Select the part as normal and optionally adjust the interval or base, then click the Multi `+++` button near Selection. Repeat for each additional part, then click `ACCEPT`. You'll then see a new set of color-coded Increment Decrement buttons allowing you to increment just that one part or simultaneously increment all parts.

Note: You can always reset the multi parts by just clicking on the `+++` button again (after three parts have been selected).

Here are some of the neat things you can do with Multi:

#### Multi Selections (Does not apply to Infy Scroll)
This is the most common use for multi. Select the different parts in the URL to increment and you will have a set of + - buttons for each selection.
Each pair of buttons will be labeled  by a `1`, `2`, or `3` depending on the order of your selections.

#### Multi Intervals (Does not apply to Infy Scroll)
Select the **same** part multiple times, but change the interval each time before clicking the `+++` button. This will let you have multiple buttons that can increment/decrement the selection by different amounts (e.g. a +1 Button, a +10 Button, and a +100 button)!

#### Multi-Simultaneous Incrementing
This will increment all the parts of the URL simultaneously. A pair of `S` labeled Increment Decrement buttons will appear allowing you to simultaneously increment all the parts together in one click (the `S` labeled buttons do not apply to Infy Scroll; the `Down` and `Up` buttons will assume you are doing a simultaneous increment).

##### Multi-Simultaneous Incrementing Example
URL: `https://www.example.com/1/1/1`

If you start on the above URL and selected all three 1s to increment, the next page will go to `https://www.example.com/2/2/2`.

#### Multi-Range Incrementing
The most complicated multi function allows you to edit the URL and enter ranges for each selection. This performs a "compounded" increment for each part. This also works with AUTO.

##### Multi-Range Incrementing Example
URL: `https://www.example.com/1/1/1`

Say you want to increment all three of the `1`s in the above URL in different ranges (2, 3, 4 from left to right).
First, you would edit the URL to be:

`https://www.example.com/[1-2]/[1-3]/[1-4]`

Note that the format is `[selection-times]` (using `[]` bracket characters).
This way you can even use this with non-number objects like dates and custom bases.
For example, a date could be edited to be `[12/25/2018-7]` and would start at 12/25 and go all the way to 12/31 (a total of 7 days).

Next, you would highlight and select each part fully (e.g. `[1-2]`) and click on the `+++` button one by one.
Note that you must finish all your edits to the URL and then start to click the `+++` button to do your selections (do not edit, click, edit, click ...).
Note also that your selections' order matters. You usually want to select them in left-to-right order.
This will perform a compounded increment, such that it starts from `1/1/1`, and goes to `1/1/2`, `1/1/3`, `1/1/4`, `1/2/1`, ... and finally ends at `2/3/4`, performing 2 * 3 * 4 = 24 total increments:

    1/1/1 1/1/2 1/1/3 1/1/4

    1/2/1 1/2/2 1/2/3 1/2/4

    1/3/1 1/3/2 1/3/3 1/3/4

    2/1/1 2/1/2 2/1/3 2/1/4

    2/2/1 2/2/2 2/2/3 2/2/4

    2/3/1 2/3/2 2/3/3 2/3/4


#### Multi + Auto
You can use Multi Incrementing with AUTO as well. It will either do a multi-simultaneous increment or a multi-range increment (if you edited the URL to have ranges).

## Date Time Incrementing
Increment dates and times in URLs by changing the `Base` to `Date Time` and providing a date format that is based on the selection!
The "smallest" part of the date you selected will then be incremented.
For example, if you selected a pattern like month/day/year, then day will be incremented by the interval.

Important: Each part of the date needs to be separated by a non date-format character (like a `/` or a `-`, e.g. `2018/01/25`) or the format needs to contain only fixed-width date formats without any separators (e.g. `20180125`).

*The following formats are variable-width and are **not** allowed without separators: `mmmm`, `Mmmm`, `MMMM`, `m`, `d`, `h`, `i`, `s`,`l`.*

#### Date Selection / Format Examples

**Valid Examples**

| Selection  | Format     |
| ---------  | ---------- |
| 01/25/2018 | mm/dd/yyyy |
| Jan-2018   | Mmm-yyyy   |
| 18_1_25    | yy_m_dd    |
| 20180125   | yyyymmdd   |
| 12:30:05   | hh:ii:ss   |
| 1-25_12:30 | m-d_hh:ii  |

**Invalid Examples**

| Selection   | Format     | Reason                                                                    |
| ----------  | ---------- | ------------------------------------------------------------------------- |
| /01/25/2018 | mm/dd/yyyy | Selection has an unnecessary leading / and does not match format |
| 01-252018   | mm-ddyyyy  | Mixed usage of separators and non-separators between date parts           |
| 1252018     | mddyyyy    | Uses a non fixed-width date part without separators ("m" instead of "mm") |
| Sept-2018   | Mmm-yyyy   | "Sept" not in supported short month names ("Sep" only is)                 |

#### Date Formats
This is a table of all the allowable parts you can use in the format.

| Format | Component   | Presentation | Examples   |
| ------ | ----------- | ------------ | ---------- |
| yyyy   | Year        | 4 Digits     | 2000, 2010 |
| yy     | Year        | 2 Digits     | 00, 10     |
| mm     | Month       | 2 Digits     | 01, 12     |
| m      | Month       | 1-2 Digits   | 1, 12      |
| mmm    | Month       | Short Name Lowercased  | jan, dec |
| Mmm    | Month       | Short Name Capitalized | Jan, Dec |
| MMM    | Month       | Short Name Uppercased  | JAN, DEC |
| mmmm   | Month       | Long Name Lowercased   | january, december |
| Mmmm   | Month       | Long Name Capitalized  | January, December |
| MMMM   | Month       | Long Name Uppercased   | JANUARY, DECEMBER |
| dd     | Day         | 2 Digits     | 01, 31     |
| d      | Day         | 1-2 Digits   | 1, 31      |
| hh     | Hour        | 2 Digits     | 01, 23     |
| h      | Hour        | 1-2 Digits   | 1, 23      |
| ii     | Minute      | 2 Digits     | 01, 59     |
| i      | Minute      | 1-2 Digits   | 1, 59      |
| ss     | Second      | 2 Digits     | 01, 59     |
| s      | Second      | 1-2 Digits   | 1, 59      |
| ll     | Millisecond | 3 Digits     | 001, 999   |
| l      | Millisecond | 1-3 Digits   | 1, 999     |

* For the `yy` format (2 Digit Year), if the year is less than 70, we assume the 2000s (2000 - 2069). Otherwise, we assume the 1900s (1970-1999).

#### Short and Long Month Names
Only the the en-US language is currently supported.

- Jan - January
- Feb - February
- Mar - March
- Apr - April
- May - May
- Jun - June
- Jul - July
- Aug - August
- Sep - September
- Oct - October
- Nov - November
- Dec - December

## Error Skipping
This checks if the next URL will return an HTTP error code (like 404) and increments again, skipping it up to 100 times, or until it finds the next good URL. If an error is encountered, the extension icon will flash with the error code (or flash \"RED\" for redirects). Set it to 0 to disable it. Important: This will make a request to the server each time to check the status code, and setting this value too high might cause the server to issue a \"Too Many Requests\" response. A value of 10 or less should be reasonably OK.

You may notice a minor delay (~1 second) when incrementing with error skipping due to the time it takes to wait for a response from a server.

#### An Error-Skipping Example
You are on page=1 and increment with error skip set to 10. If the next 3 pages (page=2 thru page=4) don't exist, they'll be skipped and you'll be taken to the next valid page, page=5 automatically. If more than 10 consecutive pages don't exist, it will "give up" checking since error skip is set to 10, and take you to page=12. You can then manually increment again to repeat the process.

#### Error Skipping: An Important Note!
1. You must have `Enhanced Mode` enabled in the `Options` to use Error Skipping (Does not apply to Infy Scroll)
2. Some websites may not send an error code and "swallow" it, instead returning HTTP Response Code 200 ("OK"), even while still displaying an error page. Error Skipping won't work on these websites.

## Shuffle URLs
In the `Increment URL` Action settings, click the `red crossed-arrows` icon to turn this mode on.
You can enable Shuffling with `AUTO` toggled on as well, but note that Shuffle only works when using the `Increment URL` Action (i.e. you can't shuffle next links).

Think of this feature like how you would shuffle a deck of cards. It shuffles the URLs you'll see next. For example, say you start Auto Incrementing at page=1 with a `Times` of `9`; every page from page=2 to page=10 will be shuffled randomly and you will be guaranteed to see each page only once -- just in a random order.

Here's an example:

    page=5,4,9,10,7,2,8,3,6

Please note that the starting URL (page=1) is not included in the shuffled array; just the incremented URLs.

You can also turn on `Auto Repeat/Slideshow` mode at the same time and it will re-shuffle the URLs after it repeats and goes back to the starting URL. But since the starting URL (e.g. page=1) is not part of the shuffled URLs, you'll always know when it repeats and goes back to the start.

Also, you can adjust the `Shuffle Limit` in the Options to set a max upper bound in Normal Incrementing mode, which will apply in both directions.
For example, a `Shuffle Limit` of `1000` means it will pre-calculate and shuffle 500 incremented URLs and 500 decremented URLs (in relation to the starting URL).

In Auto mode, the shuffle limit value is not used since it is simply the Auto `Times` value you set (see the above Auto example).

We use the [Durstenfeld algorithm](https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle#The_modern_algorithm) to perform the shuffling in an extremely efficient *O(n)* time.

## Bases and Custom Bases
Bases are the "types" of numbers we can increment. Think of them like different alphabets. You can increment all sorts of bases, even your own made-up custom ones. :)

Some common bases are:
- 2 Binary - 0s and 1s
- 8 Octal - 0-7 Was popular, but is not commonly used anymore
- 10 Decimal - 0-9 Our default number system
- 16 Hexadecimmal - 0-9 A-F Used in Hex Colors, Hashing, Cryptography
- 32 Hexatrigesimal - 0-9 A-Z The full alphanumeric alphabet (After 9, it goes to A, then every letter till Z and back to 0)
- Base 62 - 0-9 A-Z a-z Similar to Hexatrigesimal except it also contains lowercase alphabet as well
- Base 64 - Similar to Base 62 except additional characters are added like +/ Extremely popular, Hashing, Cryptography

For a good visual showing bases 2-36, please see the [Table of Bases on Wikipedia](https://en.wikipedia.org/wiki/Table_of_bases).

#### Custom Bases
Change the `Base` to `Custom` and instantly define a custom alphabet to increment!
The alphabet can contain special characters, including !@#$%^&*()_+=-.
You can even use normal alphabets and just exclude certain letters.
The order of characters in the alphabet matters; also the first character is treated like "0" in our decimal number system.

Example:
Say you have defined a 5-character custom `Alphabet` of `aB!9?`. This is how it would look like when you start at `a` and increment with an interval of 1:

    a  B  !  9  ?
    Ba BB B! B9 B?
    !a !B !! !9 !?
    9a 9B 9! 99 9?
    ?a ?B ?! ?9 ??
    
Here are some common bases you can copy/paste into the `Alphabet` input:

##### Base 62
`0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz`

##### Base 64 (Standard Non-URL Friendly +/ Version Without = Padding)
`ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/`

##### Base 64 (Modified URL Friendly -_ Version Without = Padding)
`ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-_`