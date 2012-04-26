### Discuss this on the issue: [Create an extension mechanism](https://github.com/SpringSource/spring-data-rest/issues/1)

Exposing CRUD methods for entities is certainly useful in a lot of situations, but even more useful would be the ability to tie into the exporter's workflow using some kind of extension mechanism in order to influence how objects are persisted, whether they are valid or not, how the object is represented to the user agent, or simply to execute arbitrary business logic (like sending an AMQP message whenever an entity is updated).

The question is: what extension mechanism will prove to be easy to use and extend yet powerful enough to actually accomplish the desired result?

One possible solution is to provide annotation-based extensions. The user would declare beans in the ApplicationContext that have our annotations on them. Much like Spring MVC, we would have a flexible invocation system so that the user could declare a method that accepted a couple different kind of parameters and we would recognize a couple different return types. In the case of a `@ResourceHandler`, the user could influence the representation of the domain object that gets sent to the user agent, or they could fashion an entirely different representation. In the case of a `@LinkHandler`, the user could add links to any other resources they wanted or remove ones they don't want to appear. Here's an example:

    @ResourceHandler
    class PersonResourceHandler {

      @HandleResource(Person.class)
      public HttpStatus handlePerson(Person p, Map<String, Object> dto) {
        // Mangle dto in some way
        return HttpStatus.OK;
      }
  
      @HandleResource(Address.class)
      public void handleAddress(Address addr, Map<String, Object> dto) {
        // Mangle address dto but let controller figure out HttpStatus
      }
  
    }

If the user wanted to create their own representation of the object, then they could return an HttpEntity directly, which would include an HttpStatus, as well as the object to serialize to the negotiated Content-Type:

    @ResourceHandler
    class PersonResourceHandler {

      @HandleResource(Person.class)
      public HttpEntity handlePerson(Person p) {
        // Create our own representation
        ...
        return new HttpEntity(model, headers, status);
      }

    }

If a user wanted to add links to the "_links" section (which are added to the DTO *after* the embedded properties), then they could define a `@LinkHandler` and map a method in that class to a domain type:

    @LinkHandler
    class PersonLinkHandler {

      @HandleResource(Person.class)
      public void addCustomLinks(Person p, List<Link> links) {
        // Add any other links
      }
  
    }

This could also be carried out to ApplicationEvents and have `@RepositoryEventHandler`s that responded to various lifecycle events:

    @RepositoryEventHandler(Person.class)
    class PersonEventHandler {

      @HandleBeforeSave
      public void handleBeforeSave(Person p) {
  
      }
  
    }
    
The domain type can also be specified on the method, not the type, to keep things together:

    @RepositoryEventHandler
    class PersonEventHandler {

      @HandleBeforeSave(Person.class)
      public void personBeforeSave(Person p) {

      }

      @HandleBeforeSave(Address.class)
      public void addressBeforeSave(Address addr) {

      }

    }

