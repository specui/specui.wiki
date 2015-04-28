# <img height="32" src="https://s3.amazonaws.com/crystal-img/config.svg"  style="float: right" /> Configurations

Configurations are settings for your modules as defined in your [Crystal Config](#config) file.

# Standard Configurations

Everything in your [Crystal Config](#config) file is a configuration such as:

- [name](#config/name)
- [type](#config/type)
- [version](#config/version)
- [description](#config/description)
- and [more](#config)

The example below shows an [Application](#apps) module which uses these configurations:

```yaml
name: my-app
type: application
version: 1.0.0
description: an application
```

# Modular Configurations

Configurations can use other configurations.

In the example below, `my-app` uses the `studiotate` configuration:

```yaml
name: my-app
type: application
version: 1.0.0
description: an application
modules:
  configurations:
    studiotate: latest
```

The `studiotate` configuration looks like this:

```yaml
author:
  name: Chris Tate
  email: chris@studiotate.com
  url: http://studiotate.com
modules:
  generators:
    authors: latest
    contributing: latest
    readme: latest
```

This implies that `my-app` will include the following generators: `authors`, `contributing` and `readme`.

In other words, imagine now that your file looks like this:

```yaml
name: my-app
type: application
version: 1.0.0
description: an application
author:
  name: Chris Tate
  email: chris@studiotate.com
  url: http://studiotate.com
modules:
  configurations:
    studiotate: latest
  generators:
    authors: latest
    contributing: latest
    readme: latest
```