### WARNING: Not updated for ArtFlux 2.0!

MOST of this stuff is obsolete.

### OLD STUFF

Below is a diagram of how data and time flow through the flux epoch.

![](https://github.com/Imikimi-LLC/oz/blob/master/artenginejs/documentation/diagrams/flux.png)

Key:

* Green boxes are app-specific code. The application author only needs to worry about these two parts.
* Red boxes are queues simulating atomic state change. At each point, all asynchronous incoming data is queued and then processed "at once" in isolation. These are good points to add inspectors / loggers to resolve state-change bugs.
* White boxes can generally be ignored by app-developers assuming proper adaptor models exist for the particular external-stores they need to access.

### Data & Time through the Flux Epoch Cycle

Starting with the app-specific React FluxComponents in the upper-right:

1. FluxComponents can subscribe to external data, typically on their creation. They can also trigger PUT, POST or custom methods on the app-specific FluxModels. All these request go through the FluxModels.
2. FluxModels do the following things with the help of their respective external stores:
  * On subscribe: queue subscribing component update with the FluxStore and initiate async GET with the model's external store
  * On PUT or PUSH: queue pendingData: update with the FluxStore and initiate async request with the model's external store
  * Upon status changes or completion of async requests, queues corresponding updates with the FluxStore.
3. Flux mutation queue: All changes to the FluxStore are queued in the flux mutation queue. Once per epoch, all changes are processed and the FluxStore is updated.
4. Subscriber updates queue: As the mutation-queue is processed, all entries that changed are noted. Once the FluxStore is fully updated, all subscribers of the changed entries are notified of the change. 
  * FluxComponent subscriptions directly update the components @state which will trigger react renders and update the view.

# FluxStore

The FluxStore stores the current state of the system. This is a map of records keyed by a combination of the model's name and keys unique within that model. Each entry in the flux store has the following parts:

* key - the unique key identifying the entry
* entry 
  * fields - FluxStore's only requirement is this is an Object, but the ArtFlux system consistently uses the [fluxRecord structure](ArtFlux Reference#fluxrecord).
  * subscribers - array of subscription functions

> Note: The FluxStore Entry **fields** object is considered immutable. It is never altered, only replaced when updated. Object.freeze may be used in the future to enforce this. [performance concerns](http://jsperf.com/create-frozen-object-with-freeze)

### FluxStore Keys

The FluxStore itself only requires its keys be unique strings. The ArtFlux system generates keys which are a combination of model-names and unique-within-that-model IDs.

# Three Client API Points

1. create components inherited from FluxComponent
2. create app-specific models inherited indirectly from FluxModel
3. create custom Adaptor-Models, typically to support new remote services
  
# The Files

TODO: List the current source files and their purposes.

# NOTES

Remote-State challenges:

* asynchronous
* may fail
* may have "progress" (not supported yet, but planned)
* may change by remote sources
* gets or sets may be canceled (not yet supported or planned in ArtFlux, doable, do we need?)

Persistant and Async state challenges are subsets of Remote-state challenges.

Additional remote-state considerations:

* client-side validations
* queries / multi-record result-sets