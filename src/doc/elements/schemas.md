# <img height="32" src="https://s3.amazonaws.com/crystal-img/schema.svg" style="float: right" /> Schematics

*Schematics* (or "schemas") determine structure and validation of [Specifications](#specs).

## Standard Schematics

### Load from Crystal Config

Schematics can be added to your Crystal Config:

```yml
name: my-app
type: application
version: 1.0.0
src:
  schema:
    type: object
    properties:
      model:
        type: object
        properties: ...
```

### Load from "schema" Folder

Specifications are loaded from your `src` folder:

```sh
src/
  schema/
    properties/
      model.yml
    properties.yml
  schema.yml
```

## Modular Schematics

```yml
name: my-app
type: application
version: 1.0.0
modules:
  schematics:
    model: latest
```

