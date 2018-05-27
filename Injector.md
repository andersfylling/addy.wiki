The injector is responsible for constructing/initializing services, and then injecting them into other services or clients (components: service or client). Services can be injected as into a constructor, or after all services has been initiated as method parameters. As the list of clients and services increases, we can run into issues of cycling dependency, and missing dependencies (cause service A was constructed before its dependency B). 

Therefore the Injector has 4 main responsibilities:
 - Sort services based on dependencies
 - Instantiate services and clients by injecting dependencies accordingly
 - Detect cyclic and missing dependency 
 - Install all services into the ServiceContext, overwriting duplicates on service name

In the image below see we how the the InjectorManager executes these responsibilities. Note that the dection of cycling and missing dependencies happens automatically when we initiate the components.
![](https://i.imgur.com/ixH9DsQ.png)