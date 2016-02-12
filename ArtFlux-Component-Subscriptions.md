### WARNING: Not updated for ArtFlux 2.0!

### Start with a Simple Example

It's easiest to see how and why Flux is used with ReactArtEngine via a simple example. Below is a component that loads a remote image specified by the "url" property. It displays the status of the pending request as it is processed and, when it completes, it shows the image.

```coffeescript
# inherit from FluxComponent instead of Component
createClass class MyLoadingImage extends FluxComponent

  # subscribe to the remote image
  @subscriptions remoteImage: -> @props.url

  # render the desired view based on the current @state:
  #   @state.remoteImage - set to the decoded Bitmap upon success
  #   @state.remoteImageStatus - the status of the async request
  render: ->
    Element
      layout: scs:1

      if @state.remoteImage
        Bitmap bitmap: @state.remoteImage
      else
        TextElement text: "loading status: #{@state.remoteImageStatus}"  
```

With the exception of changing the super-class to FluxComponent, the only thing new is the @subscriptions function call. Let's parse out what it's doing:

```coffeescript
# subscriptions takes an Object argument 
# with one or more object-properties,
# each describing a flux data-subscription.
@subscriptions 

   # The subscription name is:
   # 1. the name of the FluxModel you want to use AND
   # 2. the name of the @state field that will be set
   #    with the requested data when it is available.
   remoteImage: 

     # The subscription value is a function
     # that returns the "id" use to locate the data.
     # In this case the remoteImage model expects URL ids.
     # Here we get the URL from the component's "url" property:
     -> @props.url

```

### Component Subscriptions

When a new instance of a FluxComponent is created, all its subscriptions begin. The provided ID-functions are evaluated. If the data is already available, it is fetched from the FluxStore immediately and placed in the component's @state, otherwise an async request goes out to fetch it. As that request makes progress, or if the data gets updated later from an external source, the component instance's @state will be updated.

For each named subscription, a set of @state fields are updated as needed. If the subscription name is "remoteImage", then the @state fields are:

* **@state.remoteImage**: null or the requested data once fetched
* **@state.remoteImageStatus**: request status. See: [[ArtFlux Reference#legal status values]]

### Extended Subscription Options

Sometimes the basic subscription API is insufficient. The most common case is when you want to subscribe to more than one record from the same model. Since the name of the @state field is the same as the model in the basic case, this would be impossible. Therefor a set of extended subscriptions options are provided when the basic options aren't expressive enough.

Both the basic options and advanced options can be mixed on a field-by-field basis in on @subscriptions call. For example:

```coffeescript
createClass class Post extends FluxComponent
  @subscriptions
    # basic options
    post: -> @props.postId

    # extended options
    cover: model: "remoteImage", id: -> @state?.post?.coverUrl
    icon:  model: "remoteImage", id: -> @state?.post?.iconUrl
```

##### Basic options pattern

```coffeescript
modelName: idFunction
# stateField = modelName
# modelName  = modelName
# idFunction = idFunction
```

##### Extended options pattern

```coffeescript
stateField: model: modelName, id: idFunction
# stateField = stateField
# modelName  = modelName
# idFunction = idFunction
```


### FluxComponents and componentWillUpdate

When a FluxComponent is instantiated, the initial subscriptions are set up in the componentWillUpdate method. This allows them to return any already-fetched data immediately. This has one important implication for application developers. You **must** call **super** inside your own componentWillUpdate if you have one.

In general, it's a good idea to call **super** somewhere inside every method overriding a standard React API method.

### Subscription ID-functions and Auto-Updating

Each subscription has an ID-function to determine what data the model should fetch. These ID-functions can return constant values or some pure-functional computation based on @props and @state. ID-functions can also return null to indicate no active subscription. 

If you follow these simple rules, then something magical happens. Whenever @state or @props changes, the ID-functions are all re-evaluated. If the IDs changed, subscriptions are updated and new data flows in.

One great use of this feature is chaining requests. For example:

```coffeescript
createClass class Post extends FluxComponent
  @subscriptions
    post: -> @props.postId 
    feed: -> @state?.post?.feedId 
    user: -> @state?.post?.userId
    media: -> @state?.post?.mediaId
```

In this example the post record is fetched first using the postId passed in as a property. When the post record becomes valid, all the "-> @state?.post?.*" functions stop returning null and instead return their various fields. At that point the feed, user and media records are all fetched simultaneously and their their corresponding @states are updated as results come in.
