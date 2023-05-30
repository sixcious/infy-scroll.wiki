Infy Scroll can activate itself in a variety of ways because it supports multiple collections of URLs. Here's how Infy prioritizes the order of the collections and URLs and how it chooses which one to activate on.

## Collection Priority
Infy checks the following collections in this order until it finds a match for the current URL:
1. Saves
2. InfyScroll Database
3. AutoPagerize Database

In other words, Saved URLs have higher priority over Database URLs. This essentially allows you to override a Database URL with your own Saved URL, even if they both have the same exact URL pattern.

## URL Priority
URLs inside each collection are sorted and checked by their length, with the longest URLs being checked first. This allows Infy to prioritize URLs based on how specific (or long) they are. This strategy also helps to ensure that the Generic Database URL patterns (for example, `^https?://.`) are checked last since they tend to have the shortest URL length.

If multiple saves have the same URL length, then they are sorted by ID from lowest to highest as a tie-breaker. The following are the compare functions that are used to sort the saves and databases.

#### Saves Compare Function
````
saves.sort((a, b) => b.url?.length - a.url?.length || a.id - b.id);
````

#### Database Compare Function
````
database.sort((a, b) => b.url?.length - a.url?.length);
````

## Activation
In order for Infy to activate itself (turn itself on), there's essentially three tests that need to pass validation:
1. The URL pattern must match the URL you're on
2. The action settings must validate
3. The append mode settings must validate

For example, if the action is `next`, then a next link must be found on the page. If the append mode is `element`, then the page must have the specified page elements on the page.

However, it should be noted that certain actions and append modes don't have any settings that require any validation; for example, the `list` action and `page`, `iframe`, `media`, and `none` append modes don't require validation on their settings.

## Recognition
If a website matches one of your saves by its URL pattern, but fails to match by its action or append mode settings (for example, the site got redesigned and the next link path changed), Infy will still recognize that save and try to at least bring it up for you in the UI Window so you can edit it to make it work again.

There's one "small" exception to this recognition rule: URL patterns that are 13 characters or smaller will never be recognized in the UI Window because those are assumed to be generic URL patterns and would otherwise always be recognized on every new URL you try to save. In order to provide a balanced approach for recognition, if you have shorter generic URL patterns, you should edit them in the Options screen if you need to make changes.