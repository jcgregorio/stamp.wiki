# Stamp

Stamp is a small library to stamp out DOM content from `<template>` elements. For more background on the `<template>` element see 
[this HTML 5 Rocks' article](http://www.html5rocks.com/en/tutorials/webcomponents/template/). Please note that Stamp is not a data-binding library such as [rivets.js](http://rivetsjs.com/), there is no binding between the data used to expand the template and the final DOM. This makes it very fast, but may not be appropriate for all cases.

## Installation

To install the library by bower, run:

    bower install wcstamp

Then include the file `wcstamp/src/stamp.js`.

# Reference

Given the following template:
  
```HTML
<template id=t>
  <p><a href-="{{ url }}">{{ foo.bar.baz }} {{ quux }}</a>!</p>
</template>
```

And the following data:

```JavaScript
var data = {
  foo: { bar: { baz: "Hello"}},
  quux: "World",
  url: "http://example.com",
};
```

Then the following code will expand the template against the data and
append it to the body:

```JavaScript
var ctx = new Stamp.Context();
var expanded = Stamp.expand(ctx.import('t'), data);
Stamp.appendChildren(document.body, expanded);
```

The expansion will look like:

```HTML
<p><a href="http://example.com">Hello World</a>!</p>
```

## Format

Stamp uses the double moustache to delineate templated values. Note
that the actual delimeters include the space before and after, so
`{{foo}}` won't be recognized, but `{{ foo }}` will be. The value inside
the double moustaches is called the path, and can either be simple, or
a more complex path of "." separated elements. For example, given the data:

    {
      name: "Planet Express",
      address: {
        street: "123 Main St.",
        city: "New New York",
      }
    }

Paths can reference both simple and nested data:

    <template>
      <p>{{ name }}</p>
      <p>{{ address.street }}</p>
      <p>{{ address.city }}</p>
    </template>


## API

This document describes the format that it understands, i.e. the
attributes and the format of their values that Stamp uses to drive
expansion.     