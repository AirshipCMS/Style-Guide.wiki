# Controller

- Controller should be just an **interlayer** between model and view. Try to make it as **thin** as possible.
- **Avoid business logic** in controller as much as possible. It should be moved to model.
- Controller should **not care about presentation** or DOM manipulation. It should remain in the template if its simple, or moved to filters/directives for more complex dom manipulation.
- Controller may communicate with other controllers using method invocation (possible when children wants to communicate with parent) or `$emit`, `$broadcast` and `$on` methods. The emitted and broadcasted messages should be kept to a minimum.
- **Avoid nested controllers** whenever possible. In this case, parent controller is interpreted as model. Inject models as shared services instead.
- **Scope** in controller should be used for **binding** model with view and
encapsulating **View Model** as for **Presentation Model** design pattern.

---

# Scope

Treat scope as **read-only in templates** and **write-only in controllers**. The purpose of the scope is to refer to model, not to be the model.

When doing bidirectional binding (ng-model) make sure you don't bind directly to the scope properties.

---

# Model

- Model in AngularJS is a **singleton** defined by **service**.
- Model provides an excellent way to separate data and display.
- Models are prime candidates for unit testing, as they typically have exactly one dependency (some form of event emitter, in common case the `$rootScope`) and contain highly testable **domain logic**.
- Model should be considered as an implementation of particular unit. It is based on single-responsibility-principle. Unit is an instance that is responsible for its own scope of related logic that may represent single entity in real world and describe it in programming world in terms of **data and state**.
- Model should encapsulate the application’s data and provide an **API** to access and manipulate that data.
- Isolating unit logic in the model makes it easier to locate, update, and maintain.
- Model can use methods of more other general/global models that are common to the whole application.
- Avoid composition of other models into your model using dependency injection if it is not really dependent, to decrease components coupling and increase unit **testability** and **usability**.
- Do not use event listeners in models. It makes them harder to test and generally kills models in terms of single-responsibility-principle.

## Model Implementation

As model should encapsulate some logic in terms of data and state, it should architecturally restrict access to its members thus we can guarantee loose coupling.

The way to do it in AngularJS application is to define it using _factory_ service type. This allows  private property and method declaration very easy and also return publicly accessible properties and methods in a single place that will makes it more readable.

#### Example:
```
angular.module('Airship.Collections')
  .factory('SearchFactory', require('./SearchFactory'));
```

**SearchFactory.coffee**
```
'use strict'

### @ngInject ###
module.exports = ('searchResource') ->
  itemsPerPage = 10
  currentPage = 1
  totalPages = 0
  allLoaded = false
  searchQuery = null

  init = (params) ->
    itemsPerPage = params.itemsPerPage || itemsPerPage;
    searchQuery = params.substring || searchQuery;
  }

  findItems = (page, queryParams) ->
  searchQuery = queryParams.substring || searchQuery;

  searchResource.fetch(searchQuery, page, itemsPerPage)
    .then(  (results) ->
      totalPages = results.totalPages
      currentPage = results.currentPage
      allLoaded = totalPages <= currentPage

      results.list
    )

  findNext = () ->
    findItems(currentPage + 1)

  isAllLoaded = () ->
    allLoaded
  
  # return public model API  
  return {
  
    # @param {Object} params
    #
    init: init,
  
    # @param {Number} page
    # @param {Object} queryParams
    # @return {Object} promise
    #
    find: findItems,
  
    # @return {Boolean}
    #
    allLoaded: isAllLoaded,

    # @return {Object} promise
    #
    findNext: findNext
  }
```

#### Creating new instances

Avoid having a factory that returns a new able function as this begins to break down dependency injection and the library will behave awkwardly, especially for third parties.

A better way to accomplish the same thing is to use the factory as an API to return a collection of objects with getter and setter methods attached to them.

```
angular.module('Cars')
  .factory('CarFactory', require('./CarFactory'));
```

**CarFactory.coffee**
```
'use strict'

### @ngInject ###
module.exports = ('CarResource') ->

  class Car
    constructor: (data) ->
      angular.extend this, data

    save: () ->
      carData = 
        prop1 : "val1"
        prop2 : "val2"
      # do stuff
      carResource.save carData

  getCarById = ( id ) ->
    carResource.getById(id)
      .then (data) ->
        new Car(data)

  # the public API
  return {
    findById: getCarById
  }
```

Global Model

In general try to avoid such situations and design your models properly thus it can be injected into controller and used in your view.

In particular cases some methods require global accessibility within application. To make it possible you can define a `common` property in `$rootScope` and bind it to _commonModel_ during application bootstrap:
```
angular.module 'app', ['app.common']
.config () ->
  appConfig = "here"
.run ($rootScope, commonModel) ->
  $rootScope.common = commonModel
```
All your global methods will live within `common` property and acts as a sort of namespace.

Do not define any methods directly in your `$rootScope`. This can lead to unexpected behavior when used with ngModel directive within your view scope, generally littering your scope and leads to scope methods overriding issues.

---

# Resource

Resource lets you interact with different **data sources**.

Should be implemented using **single-responsibility-principle**.

It may be used as a **reusable** proxy to HTTP/JSON endpoints.

Resources are injected in models and provide possibility to send/retrieve data.

## Resource implementation

A factory which creates a resource object that lets you interact with RESTful server-side data sources.

The returned resource object has action methods which provide high-level behaviors without the need to interact with the low level $http service.

---

# Services

**Both model and resource are services.**

Services are unassociated, **loosely coupled** units of functionality that are self-contained.

Services are a feature that Angular brings to client-side web apps from the server side, where services have been commonly used for a long time.

Services in Angular apps are substitutable objects that are wired together using dependency injection.

Angular comes with different types of services. Each one with its own use cases. Read [Understanding Service Types](http://angular-tips.com/blog/2013/08/understanding-service-types/) for more info.

Consider [main principles of service architecture](http://en.wikipedia.org/wiki/Service-oriented_architecture#Principles) in the application.

According to [Web Services Glossary](http://www.w3.org/TR/ws-gloss/#service):

> A service is an abstract resource that represents a capability of performing tasks that form a coherent functionality from the point of view of providers entities and requesters entities. To be used, a service must be realized by a concrete provider agent.

---

# Client-side structure

In general client side of the application is splitted into **modules**. Each module should be **testable** as a unit.

Define modules depending on **feature/functionality** or **view**, not by type. See [Misko’s presentation](http://www.youtube.com/watch?v=ZhfUv0spHCY&feature=share&t=34m19s) for details.

Module components may be conventionally grouped by types such as controllers, models, views, filters, directives etc.

Module remains **reusable**, **transferable** and **testable**.

It is also easier for developers to find some parts of code and all its dependencies.

Refer to [Code Organization in Large AngularJS and JavaScript Applications](http://cliffmeyers.com/blog/2013/4/21/code-organization-angularjs-javascript) for details.

#### An example of folders structuring:
```
src/
|-- modules/
|   |-- app/
|   |   |-- index.coffee
|   |   |-- home/
|   |   |   |-- index.coffee
|   |   |   |-- HomeController.coffee
|   |   |   |-- Home.spec.coffee
|   |   |   |-- template.jade
|   |   |-- user/
|   |   |   |-- index.coffee
|   |   |   |-- UserController.coffee
|   |   |   |-- UserModel.coffee
|   |   |   |-- UserResource.coffee
|   |   |   |-- User.spec.js
|   |   |   |-- template.jade
|   |   |   |-- create/
|   |   |   |   |-- CreateUserController.coffee
|   |   |   |   |-- form.jade
|   |-- common/
|   |   |-- authentication/
|   |   |   |-- index.coffee
|   |   |   |-- AuthenticationModel.coffee
|   |   |   |-- AuthenticationService.coffee
|   |-- assets/
|   |   |-- images/
|   |   |   |-- logo.png
|   |   |   |-- user/
|   |   |   |   |-- user-icon.png
|   |   |   |   |-- user-default-avatar.png
|   |-- index.html
```

A Good example of angular application structuring is implemented by angular-app - https://github.com/angular-app/angular-app/tree/master/client/src

Use yeoman generators to help generate the file/module structure - https://www.npmjs.com/package/generator-angulpify