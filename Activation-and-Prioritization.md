Infy Scroll can activate itself in a variety of ways because it supports multiple collections of URLs. Here's how Infy prioritizes the order of the collections and URLs and how it chooses which one to activate on.

## Collection Priority
Infy checks the following collections in this order until it finds a match:
1. Saves
2. Databases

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
In order for Infy to activate itself (turn itself on), there's essentially three components that need to be checked: the url pattern must match the URL you're on and both the action and the append mode must be validated. For example, if the action is `next`, then a next link must be found on the page. If the append mode is `element`, then the page must have the specified page elements on the page.

Certain actions and append modes don't need any validation; for example, the `page`, `iframe`, `media`, and `none` append modes don't require any type of validation on the append mode itself.