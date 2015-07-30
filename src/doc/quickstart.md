# Quickstart

Install [Crystal](install).

Crystal can be added to a new or existing project. Run this command in a directory of the project (usually the root directory):

```sh
crystal init
```

For example, if you wanted to create a new project and add Crystal, you can run the following:

```sh
mkdir ~/my-app
cd ~/my-app
crystal init
```

This command adds a [Crystal Config](config) file to the working directory (`~/my-app` in this example).

Now add the `readme.md` generator to your project:

```yaml
id: my.app
name: My Application
version: 1.0.0
description: my application
modules:
  readme.md: latest
imports:
  readme: readme.md.Generator
outputs:
  - generator: readme
    spec:
      name: $name
      version: $version
      description: $description
```

Build your project:

```sh
crystal build
```

Notice the file created by the `readme` generator:

**README.md**

```markdown
# my-app v1.0.0

my-app is my application.
```