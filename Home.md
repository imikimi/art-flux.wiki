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

To use Art.Flux you register one or more FluxModels. Then you create FluxComponents that subscribe to the data provided by those models. 

Behind the scenes, the FluxStore, a singleton class, manages all component subscriptions and provides epoch state updates. Epoch state updates queue all state changes in Flux turing a time unit, usually one animation frame, and  applies them atomically to the FluxStore's internal state. Immediately after the internal state update, FluxStore notifies all subscribers of changes.

![](/Imikimi-LLC/art-flux/wiki/images/art-flux-nodes.png)
![](/Imikimi-LLC/art-flux/wiki/images/art-flux-lines.png)

# Example

To use Art.Flux, all you need to create your first model and add a subscription to a component.

```coffeescript
# models/nav_state.coffee
{ApplicationState} = require 'art-flux'

module.exports = class NavState extends ApplicationState
  @stateFields currentTab: "home"

  nextTab: ->
    @currentTab = switch @currentTab
      when "home" then "search"
      else "home"

  @register()
```

```coffeescript
# components/my_component.coffee
{TextElement} = require 'art-react'
{createFluxComponentFactory} = require 'art-flux'

module.exports = createFluxComponentFactory
  @subscriptions ”navState.currentTab”

  nextTab: -> @models.navState.nextTab()

  render: -> 
    TextElement 
      text: @state.currentTab
      on: pointerClick: @nextTab
```