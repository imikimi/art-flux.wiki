Note: Updated for ArtFlux 2.0

![](https://github.com/Imikimi-LLC/oz/blob/master/artenginejs/documentation/diagrams/flux2.png)

### How Circular Flow Works

* Components initiate subscriptions with the FluxStore by model-name and data-key
* On new subscriptions, FluxStore does:
  * Establishes the subscription so all future changes will be passed to the subscriber.
  * if the data is already in the store, returns it immediately
  * if the data isn't in the store:
    - it creates a {status: "pending"} entry
    - it invokes `ModelRegistry.models[modelName].load(key)`
    - **load** can return the current value if available
    - **load** can also fetch the data asynchronously and, later, update the FluxStore which will automatically update all subscribers.
    - returns either the `status:'pending'` record or the record **load** returned
* Once the subscription is established, it is the model's responsibility to update the FluxStore anytime its data changes.
* Components can change Model data by invoking methods defined by the custom models. 
* Models can also listen to changes to remote data and push updates themselves to the FluxStore.

### Method Progress Callbacks

Models are allowed to include callbacks in their method signatures. Sometimes passing data back to Components is considerably simpler without going through the FluxStore. Typically this is used for status updates on pending mutations. 

Reasons to use Callbacks:

* the data passed to the callback doesn't match the "keys" of the model. Examples:
  * posting a new remote record - you don't have a key yet, so you don't know where to put it in the FluxStore.
  * updating a remote record - you could have more than one pending update for the same key. Putting all updates in the FluxRecord gets messy. Passing each back to the respective callback that is interested is simple and clean.
* Status: by convention, status data in entries in the FluxStore stores the status of fetching the data. Subscribers are only notified about the status of the data, not the status of any pending mutations. Use callbacks to pass back mutation status.

Callbacks "API":

* only one callback per method
* signature: `callback: (fluxRecord) -> # => null`
* fluxRecord structure: `{status: ..., data: ..., pendingData: ... }`