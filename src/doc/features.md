# Features

## [Generates code](gens) for any programming language

### YAML Input

```yaml
name: my-app
type: application
version: 1.0.0
description: my application
modules:
  generators:
    coredata: latest    # swift generator
    django: latest      # python generator
    laravel: latest     # php generator
    mongoose: latest    # javascript generator
    mongomapper: latest # ruby generator
  specifications:
    blog: latest        # blog specification
```

### CoreData: Swift Output

model/post.swift:

```js
import Foundation
import CoreData

class Post: NSManagedObject {
  @NSManaged var body: String
  @NSManaged var title: String
}
```

### Django: Python Output

models/post.py:

```python
from django.db import models

class Post(models.Model):
  title = models.CharField(max_length=200)
  author = models.ForeignKey(User, blank=True, null=True)
  body = models.TextField()
  publish = models.DateTimeField(default=datetime.datetime.now)
  created = models.DateTimeField(auto_now_add=True)
  modified = models.DateTimeField(auto_now=True)
```

### Laravel: PHP Output

Model/Post.php:

```php
<?php
class Post extends Eloquent {
  public function comments()
  {
    return $this->hasMany('Comment');
  }
}
?>
```

### Mongoose: JavaScript Output

model/post.js:

```javascript
var Post = mongoose.model('Post', {
  body: String,
  title: String
});
```

### MongoMapper: Ruby Output

model/post.rb:

```ruby
class Post
  include MongoMapper::Document
  key :body, String
  key :title, String
  many :comments
end
```

## [Customizable and adaptable](gens#create) to any requirement, solution and algorithm

### Model Generator with Mustache Engine

**model/post.mustache**

```mustache
{{{model.name}}}Model = {
  
};
```

### HTML Generator with Handlebars Engine

**view/header.hbs**

```html
<header>
  <h1>{{{title}}}</h1>
  <nav>
    {{#each menu}}
    <a href="{{{url}}}">{{{text}}}</a>
    {{/each}}
</header>
```

## Perfect blend of [High Level](specs) and [Low Level](procs) programming for [developers at any skill level](tutorials)