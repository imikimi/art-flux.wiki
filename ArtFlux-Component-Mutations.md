### WARNING: Not updated for ArtFlux 2.0!

Read [[ArtFlux Component Subscriptions]] first.

### Another Simple Example

After learning how to read and subscribe to data, the next step is learning how to modify data. In order to do that we need a model that can read and write. To do that I'm going to declare an app-specific model called Comment. It extends the VolatileModel which simulates a simple REST DB in memory. Whenever you create a class that inherits from FluxModel it is automatically[(1)](#footnotes) registered in the global models list. This allows any component instance to access it directly through the @models property.

For more information about models: [[ArtFlux Models]]

```coffeescript
class Comment extends VolatileModel
  @fields
    userId:             type: "required id"
    text:               type: "trimmedString"
```

Once we have our model declared we can use it to fetch and render comments like we've seen before. For example:

```coffeescript
createClass class ViewComment extends FluxComponent
  @subscriptions
    comment: -> @props.commentId

  render: -> ...
```

Or we can use it to create or modify comments. Here is an example component that creates new comments:

```coffeescript
createClass class PostComment extends FluxComponent

  comment: (event)->
    # The Comment model is attached to @models with
    # its lower-camel-case name: 'comment'.
    # Here we invoke the "post" method on the comment
    # model and pass in the required fields.
    @models.comment.post 
      userId: @props.userId
      text:   event.value
    
  render: ->
    TextInput 
      layout: w:300, h:50
      on: enter: @comment
```

### Model Mutation Methods: Put, Post and...

Put and Post are the two standard mutation methods every mutable model supports. Their function signatures are:

```coffeescript
# modify an existing record by id
put:  (id, fields, callback) -> # => null

# create a new record
post: (fields, callback) -> # => null
```

In addition to put and post, any app-specific model is just a Coffeescript singleton class which is instantiated exactly once when it is registered with the @models. You can add your own instance methods to provide higher-level abstractions, "business logic", using the @put and @post calls internally.

### Put and Post Callbacks

Unlike getting data via subscriptions, put and post do not automatically update your @state as their requests make progress. The reason for this is you could have an arbitrary number of open put and post requests, possibly even with the same IDs. Instead, ArtEngine Flux uses the standard practice of callbacks for mutation requests. The main difference is there is one callback for all request state changes. As you will see, it closely parallels how ArtEngine Flux subscriptions work.

The callback function signature:
```coffeescript
callback: (fluxRecord = {}) -> # => null
```

The one input to the callback is the same fluxRecord structure used in the FluxStore. However, this fluxRecord is never actually stored in the FluxStore since there may be more than one open request with the same model and id. This fluxRecord is passed exclusively to the callback.

See: [[ArtFlux Reference#fluxrecord]]

### Example with Error Handling

Now we know enough to write an example that has error handling. In this example the TextInput is hidden while the post is pending. If the post succeeds, it is shown again, empty and ready for the next post. If the post fails, it is shown again with the text that failed to post so the user can try again if they want.

```coffeescript
createClass class PostComment extends FluxComponent

  getInitialState: -> pending: false, text: ""

  comment: (event)->
    @models.comment.post 
      userId: @props.userId
      text:   event.value
    , (fluxRecord) =>
      switch fluxRecord.status
        when "pending" then @setState pending: true
        when 200       then @setState pending: false, text: ""
        else                @setState pending: false, text: event.value
          
  render: ->
    Element
      if @state.pending
        TextElement text: "sending comment..."
      else
        TextInput 
          key: "input"
          layout: w:300, h:50
          value: @state.text
          on: enter: @comment

```