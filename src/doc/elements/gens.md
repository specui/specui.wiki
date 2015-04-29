# <img height="32" src="https://s3.amazonaws.com/crystal-img/gen.svg" style="float: right" /> Generators

Generators generate code and other files.

They take input from your [Specifications](specs) and manipulate them using [Processors](procs). Then they validate them against your [Schematics](schemas). Finally they use a [templating engine](gens#templating-engine) to generate the output and [Helpers](helpers) to extend the logic of your templates during generation.

(show flowchart)

They are the perfect blend of high level and low level development. They are the most important element of Crystal.

## Standard Generators

Standard Generators gives you the power of Generators but isolates them to your module, so they cannot be used for other modules.

Generators can be added to your module's `src/gen` folder:

```sh
src/
  gen/
    readme.hbs
```

Then you can add it to your module's [Crystal Config](config) file:

```yaml
name: my-app
type: application
version: 1.0.0
src:
  gen:
    readme:
      dest: README.md
```

Now run `crystal build` to use your generator in your module:

```sh
lib/
  README.md
```

## Modular Generators

Modular Generators gives you the power of Generators and modularizes them, so you can use them in other modules.

In this case, the module's `type` should always be `generator`:

```yaml
name: readme-gen
type: generator
version: 1.0.0
src:
  gen:
    readme:
      dest: README.md
```

Once this Generator is published, you can use it in other modules:

```yaml
name: my-app
type: application
version: 1.0.0
description: an application
modules:
  generators:
    readme:
      path: .
      version: latest
src:
  spec:
    badges:
    - name: Travis
      title: Build Status
      image: https://travis-ci.org/studiotate/crystal-js.svg?branch=master
      url:  https://travis-ci.org/studiotate/crystal-js
```

Let's take a look at a simple example of a markdown generator that shows some info about the module using it:

```mustache
# {{{@name}}} v{{{@version}}}

{{{@description}}}
```

In this example, it uses the module's `name` & `version` and `description` as defined in the Crystal Config. Note: all variables in the Crystal Config are used as global variables which being with the `@` symbol.

The Crystal Config contains basic info about the module, but the real values come from the Specification which can be [defined in several ways](#specs).

In this next example, you'll see how to add a generator that generates a README.md file as well as a way to add a few badges to the top:

```yaml
name: my-app
type: application
version: 1.0.0
description: an application
modules:
  generators:
    readme:
      path: .
      spec:
        badges:
        - name: Travis
          title: Build Status
          image: https://travis-ci.org/studiotate/crystal-js.svg?branch=master
          url: https://travis-ci.org/studiotate/crystal-js
      version: latest
```

The `path` option tells the generator were to generate to. The `spec` option allows various specifications based on the generator's schematics. The `version` option allows you to specify which version you wish to use.

Now this can be added to your generator file:

```mustache
# {{{@name}}} v{{{@version}}}

{{{@name}}} is {{{@description}}}.

{{#each badges}}
[![{{{title}}}]({{{image}}})]({{{url}}})
{{/each}}
```

Finally build your file and inspect your new `README.md` file:

```markdown
# my-app v1.0.0

my-app is an application.

[![Build Status](https://travis-ci.org/studiotate/crystal-js.svg?branch=master)](https://travis-ci.org/studiotate/crystal-js)
```

## Generator Engines

Crystal supports the following templating engines:

<table>
  <tr>
    <th>Option</th>
    <th>Engine</th>
  </tr>
  <tr>
    <td>`handlebars`</td>
    <td>Handlebars (Default)</td>
  </tr>
  <tr>
    <td>`ejs`</td>
    <td>EJS</td>
  </tr>
  <tr>
    <td>`hogan`</td>
    <td>Hogan</td>
  </tr>
  <tr>
    <td>`jade`</td>
    <td>Jade</td>
  </tr>
  <tr>
    <td>`jazz`</td>
    <td>Jazz</td>
  </tr>
  <tr>
    <td>`liquor`</td>
    <td>Liquor</td>
  </tr>
  <tr>
    <td>`mustache`</td>
    <td>Mustache</td>
  </tr>
  <tr>
    <td>`walrus`</td>
    <td>Walrus</td>
  </tr>
</table>

In order to specify a templating engine, use the `engine` option:

**crystal.yml:**

```yaml
name: my-gen
type: generator
version: 1.0.0
src:
  gen:
    readme:
      dest: README.md
      engine: ejs
```

Now your `readme` generator will use the `ejs` templating engine (extension is resolved automatically):

**src/gen/readme.ejs:**

```ejs
# <%= name %> v<%= version %>

<%= description %>
```

# Passing Generators to Other Modules