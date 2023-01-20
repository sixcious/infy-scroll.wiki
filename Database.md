After you install Infy, it should automatically download the AutoPagerize (AP) Database, allowing it to work out of the box on thousands of websites.

## What is the AutoPagerize Database?
The AP Database is a user-curated list of URLs with the settings needed to find the next link and page element to append. The database is what allows AutoPagerize extensions and Infy to work automatically on lots of websites. Under Infy's Database Options section, you can check the database stats, including how many database URLs there are and the last time it was updated/downloaded. You can also manually update/download it at any time or even delete it from your storage space.

The database is essentially a very large text file and served and stored in [JSON](https://wikipedia.org/wiki/JSON) format. If you'd like to view the database, you can visit the Wedata website where it's stored and maintained:
http://wedata.net/databases/AutoPagerize/items

To contribute and add or update a database URL, please check the contributing section below.

## The Most Important Database Setting
The single-most important setting in Infy Scroll is that little itty bitty checkbox called `Auto-activate on all Database URLs`, which is checked on by default. This controls if Infy should activate on all those thousands of Database URLs by default, and how you filter the URLs. Depending on how it is checked, you will have two types of filters: a blacklist or a whitelist.

## Database Blacklist
When you have the `Auto-activate` checkbox checked, you'll have a `Database Blacklist.` **This lets you allow all Database URLs by default, but specify a small "blacklist" of URLs that Infy should never auto-activate on.** This is useful for entering websites that you simply don't want to enable infinite scrolling for, or where the website no longer work right in AutoPagerize mode (for example, missing images or if it's using the wrong page element or next link).

## Database Whitelist
When you uncheck the `Auto-activate` checkbox, you'll instead have a `Database Whitelist`. **This lets you disallow all Database URLs by default, but specify a small "whitelist" of URLs that Infy is allowed to auto-activate on.** This is useful if you only need Infy to auto-activate on just a **few URLs**. For example, you could just enter `www.google.com/search` in your Database Whitelist, and Infy will only activate on Google Search. You could also have no URLs in the whitelist, and Infy simply won't activate on any Database URL whatsoever.

## Example Blacklist/Whitelist URLs
You can enter URLs to blacklist or whitelist in five different ways: Substring Patterns, Wildcard Patterns, Regular Expressions, Exact URLs, and Database URLs. Substring Patterns are the easiest to match against, as it only checks to see if the URL contains the pattern/text you enter anywhere in it.

Below is an example of each type:

1. `www.google.com/search` - This `Substring Pattern` will match any URL that has the substring `www.google.com/search` in it
2. `*google.com/*` - This `Wildcard Pattern`, as indicated by the `*` characters in it, will match any URL that has `google.com/` in it
3. `/^https?://www\.google(\.com|\.co\.jp)/search/` - This `Regular Expression`, as indicated by the surrounding `/` characters, matches multiple domains like google.com and google.co.jp
4. `"https://www.google.com/search?q=this-exact-url"` - This `Exact` URL, as indicated by the surrounding `"` characters, will only match this one (single) URL
5. `(^https?://.)` - This `Database` URL, as indicated by the surrounding `( )` characters, will only match the generic database URL `^https?://.` so you can disallow it specifically from ever being used while still keeping all the other Database URL rules

## Generic Database URL Patterns
Inside the AP Database are what's known as generic (short) URL patterns that cover a wide range of URLs -- essentially, any URL that starts with `http`. You may wish to exclude these generic `http` Database URLs inside your Blacklist, as they sometimes get the wrong page element. For example, you may notice the page element is something inside a footer at the bottom, and you may find this incorrect behavior to be annoying.

There is also something called a `Microformat` which has a URL pattern of `.*`, or virtually any URL. However, the Microformat only applies when a website decides to go out of its way to use a specific AP class name for its page element (specifically, `autopagerize_page_element`). Therefore, you generally don't need to worry about excluding the Microformat.

Here's a selected list of the Generic Database URL Patterns you may want to exclude. Parenthesis have been added for your convenience so you can copy and paste them in your Blacklist or Whitelist:
1. `(^https?://.)`
2. `(^https?://..)`
3. `(^https?://...)`
4. `(^https?://.+)`

###### Generic Database URLs - Why are the parenthesis needed?
When targeting generic database URLs in your Blacklist/Whitelist, you'll want to surround them in `(` and `)`. So, for example `^https?://.` would become `(^https?://.)`. This lets you exclude just the one database URL `^https?://.` specifically without excluding every other database URL that matches the generic regular expression.

## Database Auto-Update Schedule
Infy lets you specify how often it should auto-update the database, from 1-7 Days. It's recommended to keep this at 1 or 2 days, as websites can change their settings at any time. You can set it to 0 to disable auto-updating.

## Database Download Locations
Infy uses the following domains to download the database from. If your database appears to be empty, please check to make sure you can access the following URLs. It may be that your ISP has blocked access to them, or even your browser (for example, Firefox is now blocking requests to non `https` URLs, such as wedata).

- http://wedata.net
- https://github.io

## Custom Database*
If you have a custom database of URLs you'd like Infy to use, you can check the checkbox at the bottom of the section and paste your database in. The database must be in the same format as the AP Database; that is, an array `[]` of objects `{}`. This is essentially the same thing as saving URLs individually inside Infy, though you are restricted to the keys the AP Database uses:

- `url` A Regular Expression that provides the URL pattern that should be activated on
- `nextLink` An XPath expression that selects the next link on the page
- `pageElement` An XPath expression that selects the element on the page to append
- `insertBefore` (Optional) An XPath expression that adjusts the insertion point (rarely used)

*Note the Custom Database will be merged into Saves in Version 0.8.

## Contributing to the AutoPagerize Database
If you'd like to add a new URL to the database (or update one that is no longer working), you can contribute to it. The Database settings use XPath and Regular Expressions.

The AP Database is located at:
http://wedata.net/databases/AutoPagerize/items

Unfortunately, the Login API that Wedata uses is OpenID, which is slowly being phased out. However, there are still a couple of OpenID providers available that you can use to create an account. Although not intended for this purpose, the provider I last used and recommend is this one:
https://openid.dbcls.jp/

If you know a little XPath and would like to help out, I hope you'll consider contributing!