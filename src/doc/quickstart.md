# Quickstart

Install Crystal via NPM:

```sh
npm install crystal -g
```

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

Now add a generator to your project:

```yaml
name: my-app
type: application
version: 1.0.0
description: my application
generators:
  readme:
    path: .
    version: latest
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