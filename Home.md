ArtFlux is perhaps the simplest solution to the following design constraints:

- components can subscribe to remote data
- components are notified about the progress of the initial request if the data isn’t immediately available
- if the data is available immediately upon component instantiation, the component’s first render will reflect that data
- Using ArtFlux is elegant and streamlined

# Example

To use Art.Flux, all you need to create your first model and add a subscription to a component.

```coffeescript
# create a model
class Post extends ParseDbModel
  @register()
```

```coffeescript
# Change the ‘extends’ class and add one line to add a subscription to your component:
createComponentFactory class MyComponent extends FluxComponent
  @subscriptions ”post”
```

# Complete Example
```coffeescript
{ParseDbModel} = require 'art-flux-parse'
module.exports = class Post extends ParseDbModel
```

Change the ‘extends’ class and add one line to add a subscription to your component:

```coffeescript
{createComponentFactory} = require 'art-react'
{FluxComponent} = require 'art-flux'
module.exports = createComponentFactory class MyComponent extends FluxComponent
  @subscriptions ”post”
```