### WARNING: Not updated for ArtFlux 2.0!

To connect to new back-end services, you'll need to write your own adaptor models. 

##### Definition: Adaptor Model

An adaptor model is any model that directly inherits from FluxModel. Applications will never use FluxModel directly.

##### Existing Adaptor Models

* **VolatileModel:** Simulates an asynchronous RESTful DB store in local memory
* **RemoteImage:** A readonly model for fetching images via HTTP. Outputs Art.Canvas.Bitmaps

##### Imikimi OZ upcoming adaptor models

* ParsePusherModel
* AmazonS3Model

### Custom Adaptor Model Example

To write a custom, RESTful adaptor model, all you need to do is override three methods. If your model is read-only, you only need to override the first one:

```coffeescript
class MyAdaptorModel extends FluxModel
  _storeGet:  (id, callback)         -> # => null
  _storePut:  (id, fields, callback) -> # => null
  _storePost: (fields, callback)     -> # => null
```

You should use the callback function when progress is made or when the request completes. All callbacks should be passed a [fluxRecord](ArtFlux Reference#fluxrecord) with the appropriate fields set.

> Note: Do not call the callback immediately with the "pending" state. The FluxModel internals take care of this initial update.

App-specific models can then inherit from your new adaptor:

```coffeescript
class MyAppModel extends MyAdaptorModel
  @fields
    userId: type: "required id"
    text:   type: "trimmedString"
```


### Non-Inheritable Adaptor Models

If your adaptor-model is intended to be used directly and not inherited, such as the **remoteImage** model, the only extra step you need to take is to register it:

```coffeescript
class MyAdaptor extends FluxModel
  @register() # add this anywhere in your class definition
  _storeGet:  (id, callback)         -> # => null
  _storePut:  (id, fields, callback) -> # => null
  _storePost: (fields, callback)     -> # => null
```

We also recommend you drop the "Model" from the name. That way when you register it, the name you reference it from in app code doesn't always have "Model" at the end. 

# Advanced Custom Adaptor-Models

If you need to provide functionality beyond **GET**, **PUT**, or **POST** there are two paths you might take. It is strongly discouraged to write your own *read* methods, but custom *write* methods are expected and encouraged.

### Composite Write Methods

This is the preferred solution. Your custom adaptor methods are just composites of calls to FluxModels's **get**, **put** and **post** methods. This will ensure the FluxStore is updated correctly without you needing to write any custom code. It also allows you to focus on higher-level modeling without worrying about how the Flux system works.

> Note: You still need to override **_storeGet**, **_storePut**, and **_storePost** which are called indirectly from the FluxModel methods. 

### Fully Custom Write Methods

You can skip using FluxModel's built in methods entirely, but it requires a clear understanding of what FluxModel's **get/put/push** methods are doing. You give up automatic field validations, FluxStore updates, and the free initial "pending" callback. 

Below are the current requirements for fully-custom write methods. These may evolve out of sync with this doc. Please refer to the source for FluxModel's **get/put/push** methods for a clear understanding of what the current system actually needs.

* all feedback to the client component is done via callbacks using the ArtFlux callback pattern: [[ArtFlux Reference#callbacks]]
* The FluxStore fluxRecord for a given key should be updated as follows:
  * status: - This should not be changed. In the FluxStore, this is always the READ status. This applies to any secondary status fields. The FluxStore record's status is always related to the READ status. Write status is exclusively conveyed through callbacks.
  * data: - only update this once the write is verified and complete
  * pendingData: - update this immediately with the expected, final value for "data"

### FluxModel Semantics

The standard **get/put/push** methods on the FluxModel provide useful functionality that may not be obvious.

##### get

* **get** returns immediately with the current fluxRecord in the FluxStore if it exists. In that case it fires exactly one callback with that same fluxRecord. This is the only time the client won't get a inital callback with fluxRecord: status: "pending".
* Simultaneous unresolved **get** requests for the same data are pooled. Only one _storeGet is fired. All unresolved requests receive all callback events as-if they were the only request.
