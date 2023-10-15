## Future Roadmap
Interested in what's coming down the pipeline? These are future ideas or plans that may (or may not!) happen.

- [x] Integrate Web Components and Custom Elements using [Lit](https://lit.dev/)
- [x] Replace Balloon.css tooltips with a custom implementation of [Floating UI](https://floating-ui.com) tooltips
- [x] Develop a more responsive UI for mobile devices and smaller screens
- [ ] Continue researching and improving the AJAX Native Append Mode
- [ ] Allow for page filters/sorting to work without reloading the page (Applies only to append modes that pre-load the next page like AJAX Iframe and Element Iframe)
- [ ] When mirroring pages, look at possibly leveraging alternatives to iframes like `chrome.offscreen` (if possible)
- [ ] Improve the Auto Detect algorithm for finding the next link and click element. Instead of a keyword-only approach, write an algorithm that can detect the paginated links/elements by pattern detection. Perhaps explore possibilities that may involve emerging AI or [other existing libraries](https://github.com/TeamHG-Memex/autopager)
