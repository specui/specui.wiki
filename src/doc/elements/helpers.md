# <img height="32" src="https://s3.amazonaws.com/crystal-img/helper.svg"  style="float: right" /> Helpers

Helpers are used by [Generators](gens) during the generation process for various [Engines](engines).

They are written in JavaScript or CoffeeScript.

## Directory

## Standard Helpers

Helpers are added to your `src/helper` directory such as:

```sh
src/
  helper/
    bold.coffee
    link.coffee
```

**src/header/bold.coffee:**

```coffee
module.exports = (text) ->
  "<b>#{text}</b>"
```

**src/header/link.coffee:**

```coffee
module.exports = (text, url) ->
  "<a href=\"#{url}\">#{text}</a>"
```

Now you can use each helper during in your Generator:

```mustache
<header>
  {{#bold 'Title'}}
  {{#link 'Go Home' '/'}}
</header>
```

Then the output would be:

```html
<header>
  <b>Title</b>
  <a href="/">Go Home</a>
</header>
```

## Modular Helpers

Helpers can be modularized:

```yml
name: my-helper
type: helper
version: 1.0.0
src:
  helper:
    bold:
      name: bold
    link:
      name: link
```

Helpers can be added to [Generators](gens) via the [Crystal Config](config):

```yml
name: my-gen
type: generator
version: 1.0.0
modules:
  helpers:
    link: latest
```

Now the helper can be used for your Generator:

```mustache
<header>
  {{#link 'Go Home' '/'}}
</header>
```

The output would then be:

```html
<header>
  <a href="/">Go Home</a>
</header>
```