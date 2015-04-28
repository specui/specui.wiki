# <img height="32" src="https://s3.amazonaws.com/crystal-img/helper.svg"  style="float: right" /> Helpers

Helpers are used by Generators during the generation process. They work the same as helpers for Handlebars.

## Directory

## Standard Helpers

Here is an example of a link helper:

```sh
src/
  helper/
    link.js
```

```js
module.exports = function(text, url) {
  text = Handlebars.Utils.escapeExpression(text);
  url  = Handlebars.Utils.escapeExpression(url);
  
  var result = '<a href="' + url + '">' + text + '</a>';

  return new Handlebars.SafeString(result);
};
```

## Modular Helpers

```yml
name: my-app
version: 1.0.0
modules:
  helpers:
    link: latest
```

Generator Template:

```mustache
<header>
  {{#link 'Go Home' '/'}}
</header>
```

File Output:

```html
<header>
  <a href="/">Go Home</a>
</header>
```