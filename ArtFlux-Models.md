### WARNING: Not updated for ArtFlux 2.0!

Prerequisite reading: [[ArtFlux Component Subscriptions]] and [[ArtFlux Component Mutations]]

### Note on Naming

Right now the root class for ArtFlux models is **FluxModel**. There are currently two useful subclasses: **VolatileModel** and **remoteImage**. This system is only just now solidifying (Jan-2015). These names are likely to be refactored. 

### Purpose

ArtFlux models are adaptors between your application's components and whatever remote or alternative state/data services your application uses. They provide a streamlined, declarative API for connecting your application to those services.

* All models are instantiated as singleton-classes
* All models are accessible inside every Component's @models object

For some purposes you will directly use a predefined model such as remoteImage, but usually you will use the declarative API to set up application-specific models.

### Application Specific Models

Application-specific models are declarative. They are designed to make it easy to quickly connect to:

* A specific remote store
* A specific remote store's table

And optionally declare:

* client-side field validations for PUT/POSTs
* queries

### Convention over Configuration

ArtFlux models make extensive use of convention over configuration. If you follow the conventions your models will fast, easy to read and tiny. Overrides are provided for when you can't follow convention.

### Simplest App-Specific Model

To connect to the table named "comment" in the (simulated) remote-store **VolitileModel**, all you need is:

```coffeescript
class Comment extends VolatileModel
  @register()
```

Broken out, each part of that declaration means:

* **Comment**: The class-name declares the name of the remote resource, how we will access it locally and more. See [Model Class Name Conventions](ArtFlux Models#model class name conventions).
* **VolatileModel**: The base model we extend selects the remote service our app-specific model connects to. In this case, **VolatileModel** is used to simulate a remote database for prototyping purposes.
* **@register**: All models need to be registered. Unfortunately neither CoffeeScript nor JavaScript provide a hook to invoke a method when extending a class. The **@fields** declaration method also registers your model. Since **@fields** is commonly used, **@register** is rarely needed in practice. Note: calling **@register** AND **@fields** is safe. Your model will only be registered once.

This little bit of code enables your components to subscribe to comment records in the VolatileStore as well as post new comments:

```coffeescript
createClass class ViewComment extends FluxComponent
  @subscriptions
    comment: -> @props.commentId

  comment: (event)->
    @models.comment.post 
      userId: @props.userId
      text:   event.value

  render: -> ...
```

### Model Class Name Conventions

By convention, the model's class-name is converted to from UpperCamelCase to lowerCamelCase. The lowerCamelCase name is used as the default value for all of the following:

  * the "remote" table-name 
  * model's name in **@models**
  * model's name for subscriptions 
  * **@state** field base-name for subscriptions

For our example above, the class name "Comment" implies all of the following:

```coffeescript

# class name "Comment" in our model declaration
class Comment extends Volatile Model
  ...

# Tells VolatileModel to read/write from the "comment" table

# Allows components to access the Comment's model singleton instance at:
@models.comment

# Allows components to subscribe to individual comments with:
@subscriptions comment: -> ...

# Causes subscriptions to update component @state fields:
@state.comment
@state.commentStatus
```

### Field Validations

```coffeescript
class Comment extends VolatileModel
  @fields
    userId:             type: "required id"
    text:               type: "trimmedString"
```

### FluxModel API

#### @fields
```coffeescript  
  @fields = (fieldsMap = {}) -> # => null
```

The fieldsMap maps from field-names to a fieldOptions object describing that field. All fieldOptions are optional. Calling @fields is not required (see @register below), and not all fields have to be listed. Unlisted fields are simply passed straight through to the PUT/POST.

fieldOptions:

##### validate: (value) -> true/false

If present, the field will be validated before it is PUT/POSTed. If the validate function returns false the PUT/POST will fail. Validation happens before preprocessing.

##### preprocess: (value) -> processedValue

After the field passes validation, and before it is PUT/POSTed it can be preprocessed. This function takes the fields validation-passing value and returns the value that will be PUT/POSTed.

##### required: true/false

If true, the field must be present for a POST to succeed. This has no effect for PUTs since a PUT is an update to an already valid record.

##### type: "[required] [unique] typeName"

This is just a shortcut for setting the other fieldsOptions. "required" and "unique" are optional and can come in any order before the "typeName." The typeName is used to select one of several standard sets of fieldOptions specified in **FluxModel.fieldTypes**.

Current supported typeNames: **id, color, number, email, url, boolean, count, trimmedString, string**

#### @register

```coffeescript
@register: -> # => null
```

If you don't call **@fields**, then you should call **@register** to ensure your model is registered with Models.

#### @query

```coffeescript
@query: (queryField, options = {}) -> # => null
```

The flux convention is every different data-structure or semantically-different data gets its own model. That means single-records get one model while each different query or aggregate record-set of those single-records also get their own models. These related models could each be declared using CoffeeScript classes, but for convenience, you can also use the leaner **@query** declaration method.

> Note: Currently only VolatileModel supports @query. As we start providing adaptors for other back-end services, the @query API will evolve to capture the "common case" across all adaptors. Adaptors may further provide backend-specific API extensions.

Example: 
```coffeescript
class Comment extends VolatileModel
  @query "postId"
```

This short declaration does the following:

* Defines the **CommentsByPostId** model including:
  * **@models.commentsByPostId**
  * **@subscriptions commentsByPostId: -> ...**
  * **@state.commentsByPostId**
  * **@state.commentsByPostIdStatus**
* **CommentsByPostId** model subscriptions will set **@state.commentsByPostId** to the array of all comments with "postId" fields that match the specified postId.

The convention for query-model names is based on the following computation:

```coffeescript
pluralize(lowerCamelCase(singleRecordModelClassName)) + "By" + upperCamelCase(queryField)
```

# WORK IN PROGRESS

### One Model Per Data-Type

Flux works best when you have one model for each data-type you need to read or write. Data has the same type if it has the same structure and semantics. For example, a comment may have text and a user-id. A list of comments is an array of comments and, having a different structure, is a different data-type. Therefor it uses a different model. A post may also have text and a user-id, but it is semantically different from comments, so it also has its own model:

Further, two comment lists may not be the same data type. Comments-for-a-post is different than top-comments-today. Both have the same structure but have different semantics. Therefor they should have different models.

```coffeescript
class Comment          extends _____Model
class Post             extends _____Model
class CommentsByPost   extends _____Model
class TopCommentsToday extends _____Model
```

### Queries

In Art-Flux there are only two ways to distinguish data: the model-type and the data's ID string. Effectively that means queries can only have one parameter - the ID string. To minimize the complexity of packing the ID-string, each query should be its own model. 

Typically you will declare the single-record model and extend the correct model-adaptor for your backend. That model-adaptor will then provide query declaration methods which will in turn automatically declare models for each different query-type you specify.