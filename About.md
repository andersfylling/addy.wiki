To easier maintain personal project in the long run, I wrote a my own DI (Dependency Injection) system, for fun. As some of the projects are written in android, especially below Android SDK 25, the use of @Inject annotations on service parameters is a requirement. 

This does mean that package scanning is not currently supported by this library, for both Android >=SDK26 and Java8. As such you must manually link each service using the @ServiceLinker annotation, and supplying class constants. You can place the @ServiceLinker array anywhere you would like, however you must include a @Configuration annotation, and link the @ServiceLinker annotation when instantiating the Injector. See the pictures below for examples.
![](https://i.imgur.com/738LHka.png)
![](https://i.imgur.com/3ZfZO7O.png)

For a more complete example, check out: https://github.com/andersfylling/secret-project