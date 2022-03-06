In the Increment URL Action settings, click the `red crossed-arrows` icon to turn this mode on.

You can enable Shuffling with `AUTO` toggled on as well, but note that Shuffle only works when using the `Increment URL` Action (i.e. you can't shuffle next links).

Think of this feature like how you would shuffle a deck of cards. It shuffles the URLs you'll see next. For example, say you start Auto Incrementing at page=1 with a `Times` of `9`; every page from page=2 to page=10 will be shuffled randomly and you will be guaranteed to see each page only once -- just in a random order.

Here's an example:

    page=5,4,9,10,7,2,8,3,6

Please note that the starting URL (page=1) is not included in the shuffled array; just the incremented URLs.

You can also turn on `Auto Repeat/Slideshow` mode at the same time and it will re-shuffle the URLs after it repeats and goes back to the starting URL. But since the starting URL (e.g. page=1) is not part of the shuffled URLs, you'll always know when it repeats and goes back to the start.

Also, you can adjust the `Shuffle Limit` in the Options to set a max upper bound in Normal Incrementing mode, which will apply in both directions.
For example, a `Shuffle Limit` of `1000` means it will pre-calculate and shuffle 500 incremented URLs and 500 decremented URLs (in relation to the starting URL).

In Auto mode, the shuffle limit value is not used since it is simply the Auto `Times` value you set (see the above Auto example).

We use the [Durstenfeld algorithm](https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle#The_modern_algorithm) to perform the shuffling in an extremely efficient *O(n)* time.