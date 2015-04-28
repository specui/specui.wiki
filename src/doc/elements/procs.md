# <img height="32" src="https://s3.amazonaws.com/crystal-img/proc.svg" style="float: right" /> Processors

Processors process specifications before they're sent to the generators. They alter the specifications themselves.

## Standard Processors

```sh
src/
  proc/
    models.js
```

```js
module.exports = function(spec) {
  var detail, model, proc = {};
  for (var model_name in spec.models) {
    proc[model_name].model = proc[model_name];
    for (var detail_name in models[model_name].details) {
      proc[model_name].details[detail_name].detail = proc[model_name].details[detail_name];
    }
  }
  extend(true, true, spec, proc);
  return spec;
};
```

## Modular Processors

```yml
name: my-app
version: 1.0.0
modules:
  processors:
    models-circular: latest
```

```mustache
{{#each models}}
{{model.name}}
{{/each}}
```

Is the same as:

```mustache
{{#each models}}
{{name}}
{{/each}}
```