Note: Update for ArtFlux 2.0

### ArtFlux Design Goals

1. **Components:** Make it easy to write Components which automatically update and show the user "the right thing" in response to: remote state changes, request status changes and progress. Make it easy for Components to trigger changes in remote-data, again, showing the user "the right thing" in response to mutation-request status changes and progress.

   Components should be complete backend agnostic. All they know is the name of the model they are using and the ID for the particular bit of data they need to read or write.
2. **Models:** Make it easy to get, set and subscribe to custom remote data and declare client-side validation.

   Backend Adaptor-Models will be backend dependent by definition. However, they should expose as little backend as possible to *inheriting* app-specific models.

### ArtFlux Design Strategies

1. **Declarative**
2. **Reactive:** When state changes, all dependencies automatically "react" and update without explicit code.
3. **Convention Over Configuration:** ([wikipedia](http://en.wikipedia.org/wiki/Convention_over_configuration))
4. **The Goldilocks Principle:** ([wikipedia](http://en.wikipedia.org/wiki/Goldilocks_principle)) Not too little and not too much functionality. Less is more, but provide enough functionality to get the job done with ease. Too much functionality is distracting and confusing.

### ArtFlux Implementation Strategies

1. **Epoched Time:** Make it easy to understand and debug application state changes. [[Epoch Design Pattern]]