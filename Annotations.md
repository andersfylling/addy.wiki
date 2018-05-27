Currently there are five different annotations. Each has it designated rules, which must be followed to avoid, well horror, and dependency cycling.

#### @Configuration & @ServiceLinker
<p>
As mentioned above in the first section (Dependency Injection), we can not rely on package scanning or else we risk losing support for android SDK version 25. To deal with this we specify all the existing config classes that has the @Configuration annotation. 
</p>
<img src="https://i.imgur.com/KKhzsjo.png" width="628">

<p></p>
<img src="https://i.imgur.com/3ZfZO7O.png" align="left" width="340">
<p>
The annotation @ServiceLinker takes an array of Class parameters. Each must be a class with the @Service annotation otherwise it's ignored by the injector.
</p>
<p>
Doing so we leave parameter definition and other dependency to the class itself, such that we only need to update the @Service class for the new behavior to take effect. Effectively reducing the development time compared to creating a method that would have to manually inject each dependency for every @Service or deal with ownership on our own.
</p>

<p>
A class with the @Configuration can also define @Services, as well as manipulate already initialized @GameComponent's at runtime. Using @GameComponent for a method can be especially useful if we need to manipulate constructor parameters before initialization. And by adding @DepWire to a method, we can manipulate one or several @Service instances after initialization.
</p>
<img src="https://i.imgur.com/oGaM4ki.png" width="550">
<img src="https://i.imgur.com/uVVDSec.png" width="460">


<p>
Essentially a @Configuration class has a lot of influence over the Injector, both pre-initialization and after.
</p>

#### @Service
<p>
This component is better known as a Service compared to the plain Dependency Injection pattern. Assuming every class with a @Service is referenced in a @ServiceLinker annotation, we can focus on defining dependencies for the component without having to worry about ownership or how to give other classes access. 
</p>

<p>
However every @Service class must have one, and no more, constructor with a @DepWire (Dependency Wiring) annotation. @DepWire signals the constructor to be used by the Injector. If more than one constructor is marked with @GameDepWire, an exception is thrown and the Injector panics.
</p>
<img src="https://i.imgur.com/tuKuoYq.png" width="460">
<p>
It's also important to understand that any @DepWire constructor can only accept @Service parameters, otherwise the initialization logic must be defined in a @Configuration in order to work properly.
</p>

#### @DepWire
<p>
@DepWire (Dependency Wiring) can be used on both constructors and methods. It's role is to signal the Injector to invoke a method/constructor. While using it on a constructor causes construction (obviusly), it won't invoke methods within the same object right after. When used on regular methods you should assume potential null pointer exceptions as these methods are invoked some time after all the @ServiceLinker are initialized.
</p>
<img src="https://i.imgur.com/kC4bHa0.png" width="560">