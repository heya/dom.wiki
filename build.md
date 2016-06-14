`build` module provides a helper function to create DOM fragments using a [JsonML](http://www.jsonml.org/)-like description. This function is inspired by [Virtual DOM](https://www.google.com/search?q=virtual%20dom) techniques.

# `build(vdom, parent, options)`

The function builds DOM using `vdom` description (see below), optionally appending top-level elements to `parent`. It returns either a DOM tree root, or `parent`, if it was specified.

## `vdom` parameter

`vdom` encodes a collection of nodes. Following nodes are recognized:

* a function &mdash; called with `options` as the only parameter. Its result is re-interpreted.
* a DOM node object &mdash; used as is.
* a string, a Boolean, a number, a regular expression, or a date &mdash; all of them are converted to a string (using `.toString()`), and used to create a text node.
* a node description encoded as an array.
* all other objects are ignored.

An array is interpreted as follows:

* If the first array item is:
  * a function &mdash; called with `options` as the only parameter. Its result is re-interpreted.
  * a string &mdash; a DOM node tag. It is passed directly to `create()` (see [create](create)). It can include a namespace, an id, and/or a list of CSS classes in the CSS selector notation.
  * a DOM node &mdash; used as is.
  * an array &mdash; no new DOM node is defined. The whole array is assumed to be a list of children for its parent.
* Other elements of an array can be (in any order):
  * a dictionary object &mdash; interpreted as an attributes object set by `create.setAttrs()` on the current node.
  * a child described above in the previous list.

Example of `vdom`:

```js
['ul', {'data-sort': 'asc'}, ['li', 'one'], ['li.x', 'two'], ['li', 'three']]
```

It will produce:

```html
<ul data-sort="asc">
  <li>one</li>
  <li class="x">two</li>
  <li>three</li>
</ul>
```

## `parent` parameter

If `parent` is truthy:

* As a DOM node: its `parent.ownerDocument` is used to create other nodes, and top-level nodes will be appended to it.
* As a document: it is used to create other nodes.

If `parent` is falsy:

* `options.document` is used to specify a document used to create nodes.
* If `options.document` is falsy, `document` is used as a fallback.

If `parent` is specified, and truthy, it is returned as by `build()`. Otherwise a top-level node is returned, or a specially created `DocumentFragment`.

## `options` parameter

If specified it defines a dictionary object. At the moment only one property is understood:

* `document` &mdash; optionally defines a document object to use when creating nodes.

Additionally, it is passed to `create()`, `create.setAttrs()`, and when evaluating all functions as the only parameter.

# Example

```js
var vdom = [
      ['h1.main', function (options) { return 'Hello, ' + options.name + '!'; }],
      ['p', {style: {'background-color': 'red'}}, 'Today is ', function () {
        var now = new Date();
        return (now.getMonth() + 1) + '/' + now.getDate() + '/' + now.getFullYear();
      }]
    ];

var frag = build(vdom, null, {name: 'Bob'});
```

The example above can produce HTML like this:

```html
<h1 class="main">Hello, Bob!</h1>
<p style="background-color: red">
  Today is 12/31/2016.
</p>
```
