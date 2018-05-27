When you give away the control of objects to the Injector it's more or less impossible to retrieve instances without implementing a singleton design, which ruins the point of using DI in the first place. As such a context class is included which lets you insert and extract instances based on their service name.

The context class, ServiceContext, exists as a service and can be injected by any means. In one of our projects, we wrote a manager class which handles all classes containing a @GameLogic annotation. Thanks to the ServiceContext we can easily go through each service, filtered by a specific class annotation (see image below).
![](https://i.imgur.com/3pwPZGr.png)

ServiceContext can also be accessed from the InjectorManager (which simplifies initialization of the Injector). In the following example, `this.gameSession` is a `InjectorManager`, I get the ServiceContext after all services has been loaded and initiated correctly. Then I extract the GameLoop service to start the game (see image below).
![](https://i.imgur.com/tsMZz5N.png)

The ServiceContext provides several different interfaces, who are separated by a feature:
 - **ServiceGetter**: get a service (including foreach without annotation filter)
 - **AssuredServiceGetter**: crash the program if a service was not found
 - **ServiceSetter**: insert a service (overrides existing service with the same name)
 - **AnnotationGetter**: get services, filtered by an annotation (this includes foreach with annotation filter)
 - _Closer_: which can be called to close all existing services (excluding those overwritten by insert)