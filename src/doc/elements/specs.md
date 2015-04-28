# <img height="32" src="https://s3.amazonaws.com/crystal-img/spec.svg" style="float: right" /> Specifications

<div align="center">
  
</div>

A *Specification* (or "spec") defines what an [Application](#apps) is expected to do.

Much like a technical specification used in computer science, it is one or more files that defines a set of requirements that the App must follow.

Then each specifiation is pass through [Schematics](#schemas), [Processors](#processors), [Generators](#gen) and [Helpers](#helpers):

(show image of flow)

You can update your spec at anytime. If you wish to add more badges to your generated `README` file, you can add a new spec. If you want to add a property to your `user` model and `users` controller, you can add it to your spec. Specs breathe life into your App.

# How to Load Specifications

## Load from Crystal Config

Specifications can be added to your Crystal Config:

```yml
name: my-app
type: application
version: 1.0.0
src:
  spec:
    model:
      customer:
        details:
          - name: first_name
            type: string
          - name: last_name
            type: string
    wiki:
      chapters:
        1:
          title: Test
        2:
          title: Test
```

## Load from "spec" Folder

Specifications are loaded from your `src` folder:

```sh
src/
  spec/
    model/
      customer.yml
      invoice.yml
      product.yml
      user.yml
      vendor.yml
    model.yml
    wiki/
      chapters/
        1/
          pages.yml
          title.yml
        1.yml
        2/
          pages.yml
          title.yml
        2.yml
    wiki.yml
  spec.yml
```