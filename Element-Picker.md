Infy comes equipped with its own custom-made Element Picker ("EP" for short). The EP lets you pick an element on the page and then it generates a CSS Selector or XPath expression. You can then click the `Check Button` to save the Selector or XPath rule. Afterwards, click on the Toolbar Icon again to see the rule you saved and make any adjustments if needed. Finally, click the `ACCEPT` Button to finalize your settings.

## General Tips and Tricks
- Have a favorite corner for the EP Window? The EP remembers the last-used corner you moved it to so it will always launch there. It will also remember if you minimized it or not.
- You can zoom out via `CTRL -` to make the EP Window take up a smaller space on the page and zoom back in `CTRL 0` or `CTRL +` when done. You can also use this to gauge how big an element is if it's taking up more vertical space on your screen.

## How to find the Next Link using the EP
Finding a rule for the next link might prove to be tricky. The problem is that the next link's position generally "moves" around from page to page, so your rule needs to be robust enough for it to work on *any* possible page, not just the current page you're on.

Important: When finding the next link, you almost always want to be looking for `A` elements. If you click on a "link" and it isn't an `A` (perhaps it's an `SVG` or `SPAN`), try using the DOM Traversal Buttons to move up or down until you reach the `A`. If there simply isn't an `A`, the website may not be using links, but rather its own JavaScript code to navigate you to the next page, in which case you won't be able to generate a Next Link rule.

#### Strategy 1 - Generate a rule for the next link directly
Your first strategy should be to click on what you "think" is the next page's link. So, if you're on Page 1, and you click on the `>` Link or `Next` Link, look closely at the Selector or XPath. If you see `nth-of-type(1-9)` or `nth-child(1-9)` (for Selector) or `[1-9]` (for XPath) anywhere in the last segment of the generated rule, this will probably fail eventually, because the rule is trying to use the position of the link, and the website is likely going to be moving that around as you go from page to page. If the website is using unique class names for the next link, the generated rule should hopefully be robust enough to work.

#### Strategy 2 - Generate a rule for the current page and then modify it to go to the next sibling
Instead of trying to generate a rule for the next link directly, try generating one for the current page. So if you're on Page 1, click on the `1` in the paginated list. Now, look at the generated rule for the `1`. Does it point to a different tag name (anything that's not an `A`) or have a unique class name in its rule? If so, and if it doesn't have the `nth-of-type(1-9)` or `nth-child(1-9)` (for Selector) or `[1-9]` (for XPath) try accepting that.

Important: Before settling on the current page rule, make sure you can go to the next link via the EP's `Next Element` DOM Traversal Button (otherwise you may not be on the right "level" and may need to go up or down a level using the buttons).

We now have a rule for the current page number. Now, when you go back to Infy's UI, you'll want to modify the rule as follows to point it to its sibling (the next link) like so:
- Selector: Add ` + a` to the end of the rule.
- XPath: Add `/following-sibling::a` to the end of the rule.

By using this strategy, our rule is basically saying: "Choose the link that follows whatever the current page number is." Since the rule for the current page number is robust, this should hopefully work well enough as we go from page to page.

## How to find the Page Element using the EP
TODO

## How to find a Button using the EP
TODO

## A Note About Generated Selector and XPath Rules
When using the EP or DevTools to generate a rule, you may want to alter it if it seems too verbose/specific. For example, if the rule is for a Next Link but the last segment of the Selector uses `nth-of-type(1-9)` or `nth-child(1-9)` or the last segment of the XPath uses `[1-9]`, this may fail on the next page because the link position changes on the next page. In this case, you may need to write a custom rule that takes into account the element's siblings or parent/children.