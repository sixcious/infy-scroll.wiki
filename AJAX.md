AJAX is Infy's most complex append mode and it comes in two versions. This is the append mode you'll want to use when you're dealing with [Complex Websites](https://github.com/sixcious/infy-scroll/wiki/Complex-Websites). There's a lot going on under the hood with this append mode, so it really warrants its own section.

We'll use Pixiv as the example website, specifically the following Example URL:

https://www.pixiv.net/tags/オリジナル/illustrations

Here's an example of the AJAX Native append mode:

<img src="https://raw.githubusercontent.com/sixcious/infy-scroll/main/assets/ajax.gif">

# Iframe
This is the default AJAX mode as it's the most stable and safest. This appends a hidden iframe on the page that continually clicks the next button and imports the elements to the page. It also scrolls the iframe very carefully to ensure that all images/media have fully lazy loaded before being imported to the page. You can observe what's going on by going to Options > Extra.

# Native