`create` module provides [Dojo](http://dojotoolkit.org)-inspired and proven DOM node creating and modifying utilities.

# Properties of `create`

## `create.assignStyle(node, styles)`

`assignStyle()` sets styles using a simple assignment. `node` is a DOM node to modify. `styles` is a dictionary object, which keys are names of assignable properties as per [CSS property reference](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Properties_Reference) for JavaScript. That is `backgroundColor`, not `'background-color'`. Every property is assigned like that:

```js
node.style[key] = styles[key];
```

## `create.setStyle(node, style)`

It is identical to `assignStyle()` above but uses a CSS-style property names. That is `'background-color'`, not `backgroundColor`. These key/value pairs are set using `setProperty()` described in [CSSStyleDeclaration](https://developer.mozilla.org/en-US/docs/Web/API/CSSStyleDeclaration):

```js
node.style.setProperty(key, styles[key]);
```

There is a special key: `$`. If it is present, its value is assumed to be a dictionary object, which is assigned to the `node` with `assignStyle()`.

```js
create.assignStyle(node, styles.$);
```

## `create.setData(node, dataset)`

`setData()` assigns values to `dataset` property of `node` from a dictionary object `dataset`. It uses [dataset](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/dataset) property, not available on IE before 11. It is simple helper to do mass assignments:

```js
node.dataset[key] = dataset[key];
```

## `create.setProps(node, props)`

`setProps()` sets properties on `node` from a dictionary object `props`. It is a simple helper to do mass assignments:

```js
node[key] = props[key];
```

Following keys have a special meaning:

* `style`:
  * If it is a string, it is assigned to `node.style.cssText`.
  * Otherwise, `create.setStyle(node, props.style)` is called.
* `dataset`: `create.setData(node, props.dataset)` is called.

If a value is a function, `node.addEventListener(type, props[key], false)` is called, where `type` is `key` with optionally stripped `'on'` prefix. This feature is used to assign event handlers.

## `create.setAttrs(node, attrs, options)`

`setAttrs()` sets attributes on `node` from a dictionary object `attrs`. It is a simple helper to do mass assignments:

```js
node.setAttribute(key, attrs[key]);
```

If a key is in a form `ns:name`, a namespaced attribute is going to be set.

Following keys have a special meaning:

* `style`:
  * If it is a string, it is assigned to `node.style.cssText`.
  * Otherwise, `create.setStyle(node, props.style)` is called.
* `class` or `className`: `node.className = attrs[key]` is invoked.

If a value is a function, `node.addEventListener(type, props[key], false)` is called, where `type` is `key` with optionally stripped `'on'` prefix. This feature is used to assign event handlers.

There is a special key: `$`. If it is present, its value is assumed to be a dictionary object, which is assigned to the `node` with `setProps()`.

```js
create.setProps(node, attrs.$);
```

The optional parameter `options` is an object. Only one property is currently in use:

* `setComponentProperties(node, props)` &mdash; a function that called when `attrs.$` is defined to set properties. It can be used to set properties in a delayed fashion. If it is not defined, `setProps(node, props)` is used.

## `create.text(text, parent)`

`text()` creates a text node with `text` value, and, optionally, appends it to `parent`.

If instead of a `parent` node, a document object is specified, it is used to create a text node, but not used to append it. If `parent` is not specified, `document` is used.

The function returns a created text node.

## `create.allKeys(object)`

This function collects all enumerable keys (own and inherited), and returns them as an array. It is used in all relevant functions of `create` for enumerating over dictionary objects. It means that dictionary objects are not required to be shallow.

# `create(tag, attributes, parent, ns, options)`

`create()` creates a node from `tag`, sets `attributes` (and properties, and styles), if it is not falsy, attaches to `parent`, if not falsy, using namespace prefix `ns`, if specified, with optional `options`.

`attributes` should be suitable for `create.setAttrs()`. `parent` can be a node, or a document just like in `create.text()`. 