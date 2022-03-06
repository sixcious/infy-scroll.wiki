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