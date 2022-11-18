Infy Scroll can activate itself in a variety of ways because it supports multiple collections of URLs. Here's how Infy prioritizes the order of the collections and URLs and how it chooses which one to activate on.

## Collection Priority
Infy checks the following collections in this order until it finds a match:
1. Saved URLs
2. Databases

In other words, Saved URLs have higher priority over Database URLs. This essentially allows you to override a Database URL with your own Saved URL, even if they both have the same exact URL pattern.

## URL Priority
URLs inside each collection are sorted and checked by their length, with the longest URLs being checked first. This allows Infy to prioritize URLs based on how specific (or long) they are. This strategy also helps to ensure that the Generic Database URL patterns (for example, `^https?://.`) are checked last since they tend to have the shortest URL length.