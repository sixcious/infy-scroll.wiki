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