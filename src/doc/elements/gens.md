# <img height="32" src="https://s3.amazonaws.com/crystal-img/gen.svg" style="float: right" /> Generators

Generators generate code.

They take input from your Specifications and validate them against your Schematics. Then they use Processors to manipulate your specs before generation and Helpers to manipulate your specs during generation.

They are code templates written in any language you choose. They use Handlebars templating to make it easy to customize both your input and your output.

They are the perfect blend of high level and low level development. And the most important part of Crystal.

# Standard Generators

# Modular Generators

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
          - name: Test
            title:
            url:
      version: latest
```

The `path` option tells the generator were to generate to. The `spec` option allows various specifications based on the generator's schematics. The `version` option allows you to specify which version you wish to use.

Now this can be added to your generator file:

```mustache
# {{{@name}}} v{{{@version}}}

{{{@description}}}

{{#each badges}}
[{{{name}}}]({{{url}}})
{{/each}}
```

Finally build your file and inspect your new `README.md` file:

```markdown
# my-app v1.0.0

my-app is an application.

[Test]()
```

The output should look like:

# my-app v1.0.0

my-app is an application.

[Test]()

# Passing Generators to Other Modules