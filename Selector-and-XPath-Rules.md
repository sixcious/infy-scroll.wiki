Selector and XPath rules let you tell the browser how to find an element on the page (such as a Next Link).

You can enter rules to find the following elements:
1. `Next Link`
2. `Prev Link`
3. `Page Element` (applies to Infy Scroll only)
4. `Button`

## What Are Selectors and XPath?
Selectors (or CSS Selectors) are used by developers to help "select" (or target) elements to style on the page. For that reason, they're generally more popular.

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

## Generating Selector and XPath Rules Automatically
There's a couple of tools available for you to do all the dirty work and generate those CSS Selector and XPath expressions. You can use the custom built-in Element Picker or use your Browser's DevTools:
1. [Element Picker](https://github.com/sixcious/infy-scroll/wiki/Element-Picker)
2. [DevTools](https://github.com/sixcious/infy-scroll/wiki/DevTools)