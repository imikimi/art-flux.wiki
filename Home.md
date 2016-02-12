Art.Flux is a simple, elegant solution to the following design constraints:

- Components can subscribe to remote or shareddata
- Subscribing Components' states are automatically updated:
  - if the status of the initial request changes
  - as the initial request makes progress
  - whenever the data changes
- if the data is available immediately upon component instantiation, the component’s first render will reflect that data
- data is addressed by model and key
- model and subscription definitions are simple and lean

## How It Works



![](/Imikimi-LLC/art-flux/wiki/images/art-flux-nodes.png)
![](/Imikimi-LLC/art-flux/wiki/images/art-flux-lines.png)

# Example

To use Art.Flux, all you need to create your first model and add a subscription to a component.
```coffeescript
# create a model
class Post extends ParseDbModel
  @register()

# alternative to calling @register
{createWithPostCreate} = require 'art-foundation'
createWithPostCreate class Post extends ParseDbModel
```

```coffeescript
# extend FluxComponent and add subscription
createComponentFactory class MyComponent extends FluxComponent
  @subscriptions ”post”
```

# Complete Example

```coffeescript
# models/post.coffee
{ParseDbModel} = require 'art-flux-parse'

module.exports = class Post extends ParseDbModel
  @register()
```

```coffeescript
# components/my_component.coffee
{TextElement} = require 'art-react'
{createFluxComponentFactory} = require 'art-flux'

module.exports = createFluxComponentFactory
  @subscriptions ”post”

  render: -> TextElement text: @props.post.body
```