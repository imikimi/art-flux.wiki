@subscriptions takes an object as input with each entry describing one subscription.

A subscription consists of 3 parts:

* stateField:   the field in @state which will be set with the subscribed-to data
* model:        the subscribed-to model (from the ModelRegistry)
* key:          key for the specific, subscribed-to data in the model

There are three different ways to define the subscription. Each entry in subscriptionMap
can take any of the three patterns:

### Subscription Declarations

#### Fully Explicit

```coffeescript
  @subscriptions
    stateField:
      model: "modelName", model-instance or (props) -> "modelName"
      key:   "key",       key-object     or (props) -> "key" or key-object
```

#### Model-name == StateField-name with Explicit, Constant Key

```coffeescript
@subscriptions
  stateField: constantKey
```

is equivelent to:

```coffeescript
@subscriptions
  stateField:
    model:  'stateField'
    key:    constantKey
```

#### Model-name == StateField-name with Key-Function

```coffeescript
@subscriptions
  stateField: (props) -> # return key
```

is equivelent to:

```coffeescript
@subscriptions
  stateField:
    model:  'stateField'
    key:    (props) -> # return key
```

Example:

```coffeescript
@subscriptions
  user: (props) -> props.userId

# Or, using coffeescript shorthand:
@subscriptions
  user: ({userId}) -> userId
```

#### FluxEntry-pattern 3: Implicit-key-from-props, implicit-model

```coffeescript
@subscriptions "myField"
```

is equivelent to:

```coffeescript
@subscriptions
  myField:
    model:  'myField'
    key:    ({myField, myFieldId}) -> myField?.id || myFieldId
```

##### Example:

```coffeescript
@subscriptions "post"
```

is short for:

```coffeescript
@subscriptions
  post:
    model:  "post"
    key:    ({post, postId}) -> post?.id || postId
```

#### FluxEntry-pattern 4: Implicit-key-from-fieldName, implicit-model

```coffeescript
@subscriptions "modelName.fieldName"
```

is equivelent to:

```coffeescript
@subscriptions
  fieldName:
    key: fieldName
    model: modelName
```

#### FluxEntry-pattern 5: Implicit-key-from-stateField, Explicit-model

DEPRICATED: Use FluxEntry-pattern 4.

@subscriptions
  stateField:
    model: "modelName"

In this pattern, the key is the set to the same name as stateField. This is useful when
subscribing to a known singleton value.

For example, when using the ApplicationState model, you might to something like this:

```coffeescript
  @subscriptions
    currentUser: model: "applicationState"
```

#### Key functions

If the key or model is a function, the function:

* is executed without @ set
* inputs: (props) - the compone
* outputs: key or modelName respectively

```coffeescript
###
IN: props is the component instance's @props
@/THIS: not set
OUT: key
###
(props) -> key
```

Key-functions are called initially during getInitialState to set up initial
subscriptions.

If the key-function returns null, all depenendent state fields will be set to
null. No other action will be taken.

Whenever @props changes (e.g. when componentWillReceiveProps is called), these
key-functions are re-evaluated. If the return value changes, subscriptions are
updated and new data is requested where needed.