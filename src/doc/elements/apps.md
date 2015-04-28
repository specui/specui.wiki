# <img height="32" src="https://s3.amazonaws.com/crystal-img/app.svg"  style="float: right" /> Applications

Applications are the product of Crystal. They use Configurations, Documents, Generators, Helpers, Packages, Processors, Schematics, Specifications and Test to create code meant to be used for your project in production. All other modules are meant to support Applications.

# Standard Applications

Below is the simplest application you can write:

```yaml
name: my-app
type: application
version: 1.0.0
```

The defines your app's `name` and `version`. The `type` is always required and in this case is `application` since we're creating an application.

# Modular Applications

```yaml
name: my-app
type: application
version: 1.0.0
modules:
  applications:
    my-api: latest
    my-website: latest
```