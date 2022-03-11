Selector and XPath rules let you tell the browser how to find an element on the page (such as a Next Link).

You can enter rules to find the following elements:
1. `Next Link`
2. `Prev Link`
3. `Page Element` (applies to Infy Scroll only)
4. `Button`

## What Are Selectors and XPath?
Selectors (or CSS Selectors) are used by developers to help "select" (or target) elements to style on the page. For that reason, they're generally more popular and they're also easier to understand and use.

XPath is a powerful query language that offers more features/functions, but is harder to use. For example, with XPath, you can select an element based on its textContent.

## Selector and XPath Examples
Here are some examples that may help you write your own CSS Selector and XPath expressions.

#### ID
This rule selects an anchor/link `a` element with the id of `foo`:
- Selector: `a#foo`
- XPath: `a[@id="foo"]`

#### Class
This rule selects an anchor/link `a` element with the class name of `foo`:
- Selector: `a.foo`
- XPath: `a[@class="foo"]`

#### Text
This rule selects an anchor/link `a` element that contains the text, `foo`:
- XPath: `a[.="foo"]`

## Selector and XPath Tutorial
My goal is to eventually write a tutorial on these two subjects in this guide when time allows. If you'd like to take a crash course right now, there are several guides and tutorials. Just search for "CSS Selector Tutorial" or "XPath Tutorial" and I'm sure you'll find a decent guide to help start you out!

## Using the Element Picker
You can use the custom-made and built-in Element Picker to do all the dirty work and generate those CSS Selector and XPath expressions for you. Just click the Element Picker button next to the input you need to generate a rule for and click on the element on the page.

## Using DevTools
Your Browser comes equipped with a neat little toolkit called `DevTools`, which allows you to generate Selector and XPath rules. Here's how to use it:

1. On the page you are viewing, right click on the element and click `Inspect` from the Context Menu to enter `DevTools`. This example looks at the next link:

<img src="https://raw.githubusercontent.com/sixcious/infy-scroll/main/assets/help/devtools-inspect.png" height="auto" title="DevTools - Inspect Element">

2. In `DevTools`, under the `Elements` tab, Right-click the next link HTML element you found (next links are usually inside an `a` element) and click `Copy` followed by `Copy selector` or `Copy Xpath` to get the rule:

<img src="https://raw.githubusercontent.com/sixcious/infy-scroll/main/assets/help/devtools-selector.png" height="auto" title="DevTools - Copying the Selector or XPath for the Element">

## A Note About Generated Selector and XPath Rules
When using the EP or DevTools to generate a rule, you may want to alter it if it seems too verbose/specific. For example, if the rule is for a Next Link but the last segment of the Selector uses `nth-of-type(1-9)` or `nth-child(1-9)` or the last segment of the XPath uses `[1-9]`, this may fail on the next page because the link position changes on the next page. In this case, you may need to write a custom rule that takes into account the element's siblings or parent/children.