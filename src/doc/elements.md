# Elements of Crystal

There are 10 elements that make up Crystal. Each has its own purpose and can be [modularized](#modules) for maximum reusability and portability.

<div align="center"><img src="https://s3.amazonaws.com/crystal-img/flow.svg" width="100%" /></div>

- [Configurations](#configs) are used to configure your project's settings.
- [Documents](#docs) are your project's documentation.
- [Specifications](#specs) define specifics for your module which are passed through the generators.
- [Processors](#procs) modify the module's specifications before generation.
- [Schematics](#schemas) define data structure and validation of the module's specs.
- [Generators](#gens) generate code and files for the module.
- [Engines](#engines) are used as templating engines for your Generators.
- [Helpers](#helpers) modify the module's specifications during generation.
- [Tests](#tests) are used to test your module.
- [Applications](#apps) are the product of Crystal.