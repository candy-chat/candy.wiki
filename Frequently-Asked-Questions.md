# Frequently Asked Questions

## Candy shows only a blank (gray) screen
Make sure that you autojoin at least one room. Either automatically via bookmarks (not supported by ejabberd) or manually by passing a list of rooms with the [autojoin property](http://amiadogroup.github.com/candy/#configuration) to `Candy.init()`.

## How can I debug Candy?
First you need to pass `debug: true` to the core-options in Candy.init (see [Configuration](http://amiadogroup.github.com/candy/#configuration)).

Candy will now debug using `console.log` supported by all major browsers.

### Installation Instructions for Browsers' Developer Tools
* [Firebug for Firefox](https://addons.mozilla.org/de/firefox/addon/firebug/)
* [Chrome Developer Tools](http://code.google.com/intl/de/chrome/devtools/docs/overview.html#access)
* [Safari Developer Tools](http://www.apple.com/safari/features.html#developer)
* [Internet Explorer Developer Toolbar](http://www.microsoft.com/download/en/details.aspx?id=18359)
* [Opera Dragonfly](http://www.opera.com/dragonfly/)