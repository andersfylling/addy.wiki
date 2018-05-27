The injector is responsible for constructing/initializing services, and then injecting them into other services or clients (components: service or client). Services can be injected as into a constructor, or after all services has been initiated as method parameters. As the list of clients and services increases, we can run into issues of cycling dependency, and missing dependencies (cause service A was constructed before its dependency B). 

Therefore the Injector has 4 main responsibilities:
 - Sort services based on dependencies
 - Instantiate services and clients by injecting dependencies accordingly
 - Detect cyclic and missing dependency 
 - Install all services into the ServiceContext, overwriting duplicates on service name

In the image below see we how the the InjectorManager executes these responsibilities. Note that the dection of cycling and missing dependencies happens automatically when we initiate the components.
![](https://i.imgur.com/ixH9DsQ.png)

### Dependency tree
<p>
We load each and every @Service into our Injector and mark parameters in the @DepWire constructor as dependencies. To ensure we are aware of which dependencies we require on a depth N basis, we iterate the dependencies and add in whatever dependencies those require. Afterwards using a slow sorting algoritm we reposition the Services in the stack based on dependencies, such that no Service above N can be a dependency of N. Meaning the bottom entry will have the most dependencies. Note that Clients can never exist as a dependency, otherwise they would be named Service. Therefore any Client is instantiated after the services, giving us no reason to include them in the dependency tree / sorting.
</p>
<img src="https://i.imgur.com/FZw3Fqo.png" width="628">
<p>
The sorting algoritm goes through each component entry in the stack, and ensures that none of its dependencies exist below it. When such a dependency B is found, the component A is stored in a temporary variable, while we move all the components between A and including dependency B up by one index. Then place service A to B's previous position. The stack is then marked as dirty, and we rerun the same logic to ensure it didn't cause any new issues for other services.
</p>
<p>
We handle dependency cycling by checking by firstly populate the dependency tree for a single component A and then check if any of those components reference the same memory space as component A. If so we trigger a panic to let the develop know what happened. The following pictures demonstrates a simple cyclic dependency panic.
</p>
<img src="https://i.imgur.com/SoS2VKl.png" width="628">
<img src="https://i.imgur.com/RHKrWSe.png" width="628">

### Threads & destroying components
When a application closes, the thread would be left dangling which would also make the GC (Garbage Collector) ignore objects who exist within said thread. To properly destroy such objects, reflection is used on every component to check for a close method. A interface is used to ensure its validity (see interface Closer). When the ServiceContext closes, every service/client with the close method, is invoked.