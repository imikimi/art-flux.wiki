The Event design pattern is one of many ways of:
* communicating asynchronously between modules
* hooking custom behavior into a framework

Here are some others:

- Events
- Subscriptions
- Method overrides
- Callbacks

### EVENTS

Event pattern definitions:

- “events” have a “type” which is a unique classifier, usually a string
- “events” have a payload - arbitrary additional data
- “events” typically don’t change once created
- There are one or more:
  - emitters
  - dispatchers
  - event handlers
- emitter 
  - any bit of code that creates an event and passes it to a dispatcher
- dispatchers
  - has registry of event handlers
  - receives events and passes them selectively to handlers based solely on the event’s type
  - may also pass the event selectively to other dispatchers based on event type and possibly data
- event handler
  - function with one input - the event passed to it from the event receiver

Pros

- Most general solution
- most extensible

Cons

- Debugging cause and effect is HARD:
  - The connection between emitter and handler is tenuous to nonexistent. It can make it very hard to debug.
  - Exceptions thrown out of handlers give no useful “stack” info 
  - It is generally impossible to get the equivalent of a "Stack trace" for events.
- Declaring event types and payload structures can be difficult to document.
- manually adding and removing handlers is tricky

Only use full Events under one of two conditions:

- There are an unknown number of handlers for an event
- The handlers for an event are not known by the event emitter

#### Other Pro/Con Opinions

> Disadvantages 
> - For simple programs, event driven programming is often more complex and cumbersome than batch programming. 
> - The flow of the program is usually less logical and obvious.
>
> [jdorndog @ answers.yahoo.com](https://answers.yahoo.com/question/index?qid=20081114144927AAKmfO5)

### CALLBACKS

Pattern:

- invoke action with function call
- pass one or more functions as inputs to the call.
- Those functions are invoked later when the action completes.

Pros

- explicit and exclusive relationship - callbacks are declared at the point in code where the action is invoked
- exceptions thrown out of handlers at least tell you where the action was started

Cons

- exceptions thrown out of handlers don’t show you the stack-trace at the time the action was started
- not a general solution - doesn’t provide a solution for more than one client wanting updates on the results of the action
- nested callbacks is a pain - can be mitigated with promises, Join, Sequence, etc...

### SUBSCRIPTIONS

How it differs from the Event Pattern:

- dispatchers don’t chain to other dispatchers
- "events” are all the same type
- effectively, each dispatcher handles a different “type” of event
- handlers get all events passed to the dispatcher

Pros

- more efficient than a global event dispatcher - only components that care about a specific change are notified 

### METHOD OVERRIDING (inheritance / mixins)

Pattern:

- synchronous whereas the other patters are async
- objects are associated with “dispatchers” in the framework
- when things happen in the framework, the “dispatchers” invoke various methods on the objects
- In this way, method-names act as the event “types”, and the method parameters are the payload
- The significant difference with Events is the object is the only entity that can “subscribe” to those events.

Pros

- method “handlers” can have inherited, default implementations that can be replaced or reused as part of a custom, overriding handler

Cons

- sometimes requires global refactors to add new event types 

### STRUCTURE OF DISPATCHERS

All the above patterns can be implemented with the most generic, Event pattern. The primary difference is the structure of the dispatchers:

- callbacks: a new dispatcher is created with each action invocation and all handlers must be attached at that time
- subscriptions: dispatchers ignore event-types - all events are passed to all handlers, dispatchers don’t chain
- method overriding: the object becomes the dispatcher using v-table method dispatch to handle the dispatching. Dispatch chaining is common. Ex: Art-Engine “draw” methods.

There are other patterns of dispatchers which don’t have names I’m aware of. Usually they are just called “event systems”, but they are different enough to have their own names.

- global event dispatcher - A single global dispatcher where all events are sent and all handlers are registered
- geometric dispatchers - Ex: ArtEngine pointer events. Each object is an Event dispatcher with event-handler registries. When a pointer event happens, a subset of the ArtEngine Elements will receive the event based on their geometry relative to the pointer event’s geometry. 
- vanilla flux double dispatcher - two global dispatchers - one is for routing “business-logic" events triggered from the UI” to “stores”, one is for routing “store change” events back to the UI.