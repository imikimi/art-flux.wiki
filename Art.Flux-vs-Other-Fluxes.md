### Facebook Flux and "Two-Way-Bindings"

Here is a small excerpt from Facebook Flux's description page:

> ![](images/flux-simple-f8-diagram-explained-1300w.png)

> This structure allows us to reason easily about our application in a way that is reminiscent of functional reactive programming, or more specifically data-flow programming or flow-based programming, where data flows through the application in a single direction — there are no two-way bindings.
> https://facebook.github.io/flux/docs/overview.html

The basic Flux idea appealed to me, but the "there are no two-way bindings" statement bothered me as soon as I read it. The diagram above is a directed graph. Two-way-binding is just a fancy way of saying a loop in a directed graph consisting of two nodes and two edges. From a theoretical perspective, though, a small loop is no different than a big loop, and that entire diagram is one big loop. In a very real, provable way, if the success of Flux depended on there being no two-way-bindings, it would have immediately failed. There must be something else going on that makes Flux effective at controlling complexity.

To be explicit, this no-two-way-binding concept is what everyone seems to think is the key to Flux. They are wrong.

# Facebook Flux "Actions" and "Dispatchers

My second problem with the basic Facebook Flux design is its unnecessary use of actions and dispatchers. This is essentially an event system. There are times where event-systems make sense, but here they add considerable unnecessary complexity.

Below is a complete Art.Flux example with a custom model and a component capable of subscribing to data from that model.

```coffeescript
# models/post.coffee
{FluxModel} = require 'art-flux'

class Post extends FluxModel
  @register()

  constructor:      -> @_map = {}
  loadData: (key)   -> Promise.resolve @_map[key]
  set: (key, value) -> @updateFluxStore key, @_map[key] = value
```

```coffeescript
# components/my_component.coffee
{TextElement} = require 'art-react'
{createFluxComponentFactory} = require 'art-flux'

module.exports = createFluxComponentFactory
  @subscriptions "post"

  render: -> TextElement text: @state.post?.body
```