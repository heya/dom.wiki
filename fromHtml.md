`fromHtml` module provides a helper to instantiate DOM fragments from HTML.

# `fromHtml(html, options)`

The function returns a `DocumentFragment` built from `html` text snippet meaning that there is no restriction on `html` to have just one root.

`options` is a dictionary object, which defines optional properties.

At the moment only one property is understood:

* `document` &mdash; a document to use for creating DOM nodes. If not specified, `document` is used.
