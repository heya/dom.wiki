# DOM

`heya-dom` is used on browser to simplify DOM-related tasks, especially construction, and modification of DOM.

Following modules are provided:

* [create](create) &mdash; largely based on the venerable [Dojo](http://dojotoolkit.org). Includes creating DOM nodes with optional namespaces, setting attributes, properties, styles, and similar helpers.
* [build](build) &mdash; a Virtual DOM-inspired utility to create DOM fragments in one go using a simple array-based structure.
* [hyperscript](hyperscript) &mdash; an alternative for `build`, a minimalistic implementation of [Dominic Tarr](https://github.com/dominictarr)'s [hyperscript](https://github.com/dominictarr/hyperscript). It is there mostly to reuse existing tooling, and existing code created for other implementations.
* [fromHtml](fromHtml) &mdash; a helper to instantiate HTML snippets as `DocumentFragment`.

Read [How to include](How-to-include) to learn how to use the library.