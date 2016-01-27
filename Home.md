ArtFlux is perhaps the simplest solution to the following design constraints:

- components can subscribe to remote data
- components are notified about the progress of the initial request if the data isn’t immediately available
- if the data is available immediately upon component instantiation, the component’s first render will reflect that data
- Using ArtFlux is elegant and streamlined

# Example

Create a model:

```coffeescript
class Post extends ParseDbModel
```

Change the ‘extends’ class and add one line to add a subscription to your component:

```coffeescript
createComponentFactory class MyComponent extends FluxComponent
  @subscriptions ”post”
```