While Infy was designed to work with as many websites as possible, some websites use techniques that make it hard or impossible to work with. The following are a few types of these incompatible websites:

- Single-page Applications
- JavaScript Links
- Forms
- Un-mirrorable Pages

## Single-page Applications
Some sites are intentionally designed to not be viewed as multiple pages, but rather as a [Single-page Application (SPA)](https://developer.mozilla.org/docs/Glossary/SPA). These sites typically don't feature links, so it makes it difficult to append pages for them.

###### Example Website
It's difficult to give just one example website because this type encompasses a *lot* of sites, such as:
- Complex [AJAX Websites](https://developer.mozilla.org/docs/Glossary/AJAX)
- Manga or Comic Readers
- Novel Readers

###### Example Code
This is a pretty broad category that encompasses a lot of different types of websites, so it's hard to give just one example. However, if you inspect their Next buttons and it doesn't look like it's a link, it might be an SPA, like the following:

````
<button>Next</button>
````

###### Possible Solution
Starting with Version 0.8, which introduces the new AJAX append mode, Infy should be compatible with many of these sites. SPAs and AJAX sites work by you clicking on a button and by removing elements on the page and replacing them with the next page's elements. Try using Infy's Click Button action in conjunction with the new AJAX append mode. If the site is an SPA, check the AJAX/SPA option in the UI Window so that Infy will auto-activate and de-activate itself.

## JavaScript Links
Some sites have a next link that doesn't point to a normal URL, but rather a `javascript:` protocol URL. Alternatively, the next link may use an [onclick event handler](https://developer.mozilla.org/docs/Web/API/GlobalEventHandlers/onclick), either declared inline in its HTML or added separately in a script. The JavaScript code usually calls a function that navigates you to the next link. This style of link is generally considered bad web design practice and dated by today's standards.

###### Example Website
https://www.fanfiction.net

###### Example Code
````
<a href="javascript:navigateToNextURL('foo', 2);">Next</a>
````

````
<a href="#" onclick="self.location='/foo/2'; return false;">Next</a>
````

###### Possible Solution
Starting in Version 0.8, you should be able to make most of these sites work by using the new AJAX append mode. Alternatively, you can try making it work in other ways. For example, try clicking the Next link and see what the final URL is in your browser's address bar; if it's just doing something simple like incrementing a page number, you can try using the Increment URL action.

## Forms
Some sites use forms as their next buttons, not links. The `form` usually uses the `post` method, so it doesn't update the URL in your address bar with the inputs it used to find the next page.

###### Example Website
https://www.startpage.com

###### Example Code
````
<form method="post" action="/search">
  <input type="hidden" name="query" value="foo">
  <input type="hidden" name="page" value="2">
  <button type="submit">Next</button>
</form>
````

###### Possible Solution
Starting in Version 0.8, you can make most of these sites work by using the new AJAX Iframe append mode. You'll need to also check the `Mirror this page` setting found in the UI Window's Scripts dialog. This will clone the page (and its form), allowing it to start on the same page you're on before it starts clicking the form's submit button.

Alternatively, you may be able to make it work by using the Increment URL action to construct a URL that contains both the form's action with the inputs the form is expecting. Try using DevTools to inspect the website and look at the HTML of the `form`. For example, if the form's `action` is `/search` and you can see the inputs inside the form's HTML are `query` and `page`, you could construct a URL like `https://www.example.com/search?query=foo&page=2` and have it keep incrementing the page number. This may not work if the website requires the form to be submitted via the `post` method, but is worth a try.

## Un-mirrorable Pages
This is technically a sub-category of SPAs, but is likely to be the main type of incompatible site still "left" to support. Some sites are not only SPAs, but hide their page content in a way that requires some form of manual clicking to load the content you want to load.

Examples include sites that load their content asynchronously in:
- Dialogs or Popups
- Collapsible elements (Accordions)

When a site does this, Infy may not be able to see the content in the AJAX Iframe. This would require some form of [Puppeteering](https://pptr.dev/) to mimic the clicks you performed to get the AJAX Iframe in the same "state" you're currently seeing it in. While this is *technically* possible to achieve by adding even more complex settings (for example, a sequence of elements to click on to load the content in question), this is far beyond the scope of what Infy Scroll was intended for and not something I am currently interested in pursuing.

###### Possible Solution
Try mirroring the page by either importing or adopting the nodes. This most likely won't work, but is always worth a try. You may also wish to try the AJAX Native append mode.