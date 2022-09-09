Saving URLs lets you save your custom infinite-scroll settings for any of your favorite websites. Infy will remember the settings you saved and auto-activate using those settings. Saved URLs will always have higher priority over Database URLs, so you can also use this feature to override a Database URL's settings.

You can save URLs by clicking the `Heart Button` in the top-right corner of Infy's Window.

You can then enter the URL to save, and choose between three types:
1. `Pattern`
2. `Regular Expression`
3. `Exact`

## Saving URLs - An Important Reminder
In order to actually save the URL, you must click the `YES` in the dialog and then also click the `ACCEPT` Button in the UI Window to finalize the save.

## Pattern
Saving a Pattern lets you match multiple URLs easily in two ways:

1. As `Substring Patterns`
2. Or as `Wildcard Patterns`

For example, you could save a `Substring Pattern` like `www.example.com/pictures/` to match all URLs that have the characters `www.example.com/pictures/` included anywhere in them (hence, as a substring). This allows you to easily shorten a URL to match multiple URLs. For example, say you're on `https://www.google.com/search?q=my-cool-search-term`. You could shorten the URL to the substring `https://www.google.com/search?` to match all Google Search URLs.

If you include at least one `*` character, your pattern will be treated as a `Wildcard Pattern.` For example, you could save a `Wildcard Pattern` like `*www.example.com/*/*` to match both `https://www.example.com/pictures/` and `https://www.example.com/videos/`.

## Regular Expression
Save a regular expression for more fine-tuned matching and wildcard matching.

Important: When entering Regular Expressions, you must escape (prepend) the following special characters with a backslash character `\` if you want to match them literally:

`. ? \ ^ $ * + | ( ) [ ] { }`

For example, if you wanted to match `.com` literally you would need to write it as `\.com` and not `.com` because `.` is a special regex character and is assumed to mean "any character" unless you escape it.

#### An Example Regular Expression
`^https?://www\.example\.com/.*/`

This Example Regular Expression will match any URL that is like `https://www.example.com/*/`.

Here are some notes explaining the regex:

1. The `^` at the beginning indicates the URL must start with `http`
2. The `?` after the `s` indicates that the preceding `s` character is optional (i.e. `http` or `https` would both match)
3. We escaped the dots in the URL with a backslash character so we can match them literally as dots i.e `\.example` and `\.com`
4. Finally we then used the dot in `.*` as a regex special character (not escaped) so we can use the `.` to mean "any character" followed by the `*` (0 or more "any characters")

#### Regular Expression Practice
Regular Expressions can be some complex stuff! If you need help practicing regular expressions, the following website is very helpful: [https://regex101.com](https://regex101.com).

Here are two important things to keep in mind when using it:

1. Make sure you set the `Flavor` to `ECMAScript (JavaScript)`
2. Normally, you also need to escape the forward slash `/` character with a `\` (i.e. `https?:\/\/`, but you don't have to escape those forward slash characters in Infy Scroll because Infy uses the [RegExp Constructor](https://javascript.info/regexp-escaping#new-regexp) instead of the [Literal / Slash](https://javascript.info/regexp-escaping#a-slash) method to compile your regular expressions, which doesn't require this character to be escaped

## Exact
This is the least commonly used option and is only used to match an exact URL (single URL) or, more commonly, when using the `Increment URL` action and when you manually changed the selection in the URL to increment. In the latter case, Infy will actually remember the URL as a "pattern" and ignore the selection you selected, so it will match against multiple URLs. For example, say you wanted to save a URL like `https://www.example.com/page1/section1` and Infy pre-selected the second `1`, but you wanted to increment the first `1` instead. You can paste in the URL exactly like this, and Infy will know that it should auto-activate on any URL that is like `https://www.example.com/page?/section1` where the `?` can be any number.

## Whitelist
Don't need to save each URL individually with its own settings? You can go into Infy's Options under `SAVES` and check the `Whitelist Checkbox` to enable this. Infy will auto-activate itself using the Default Infinite Scroll (Action and Append) settings: `Next Link` (Action) and `Page` (Append). The URLs in your Whitelist can be full URLs like `https://www.google.com/search` or even shortened URLs like `google.com/search`. Just note that Infy will activate on any URL that matches what you enter!