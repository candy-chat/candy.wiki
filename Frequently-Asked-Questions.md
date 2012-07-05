# Frequently Asked Questions

## Candy shows only a blank (gray) screen
Make sure that you autojoin at least one room. Either automatically via bookmarks (not supported by ejabberd) or manually by passing a list of rooms with the [autojoin property](http://candy-chat.github.com/candy/#configuration) to `Candy.init()`.

## How can I debug Candy?
First you need to pass `debug: true` to the core-options in Candy.init (see [Configuration](http://candy-chat.github.com/candy/#configuration)).

Candy will now debug using `console.log()` supported by all major browsers.

### Installation Instructions for Browsers' Developer Tools
* [Firebug for Firefox](https://addons.mozilla.org/de/firefox/addon/firebug/)
* [Chrome Developer Tools](http://code.google.com/intl/de/chrome/devtools/docs/overview.html#access)
* [Safari Developer Tools](http://www.apple.com/safari/features.html#developer)
* [Internet Explorer Developer Toolbar](http://www.microsoft.com/download/en/details.aspx?id=18359)
* [Opera Dragonfly](http://www.opera.com/dragonfly/)

## Please add feature X
We don't want to add every single feature of XMPP or of other chat-software to Candy. Candy should stay small but extendable through our [plugins](https://github.com/candy-chat/candy-plugins).

If you want a new feature, please consider [contributing your own plugin](http://candy-chat.github.com/candy/#customization) or, if you're not a developer, add [a plugin request in the candy-plugins repository](http://github.com/candy-chat/candy-plugins/issues). Maybe someone will take care of it.

We'd be glad if more people would write plugins. We help if you encounter problems.