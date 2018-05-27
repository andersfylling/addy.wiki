Currently we have five different components for specific scenarios. Each one has designated rules which must be followed to avoid, well horror, as well as recomendations to avoid dependency cycling.

#### @GameConfiguration & @GameComponents
<p>
As mentioned above in the first section (Dependency Injection), we can not rely on package scanning or else we risk loosing support for our targed SDK version 25. To deal with this we specify all the existing config classes that has the @GameConfiguration annotation. 
</p>
<img src="https://i.imgur.com/KKhzsjo.png" width="628">

<p></p>
<img src="https://i.imgur.com/fwerl4n.png" align="left" width="340">
<p>
The annotation @GameComponents takes an array of Class parameters. Each must be a class with the @GameComponent annotation otherwise it's ignored by the injector.
</p>
<p>
Doing so we leave parameter definition and other dependency to the class itself, such that we only need to update the @GameComponent class for the new behavior to take effect. Effectively reducing the development time compared to creating a method that would have to manually inject each dependency for every @GameComponent or deal with ownership on our own.
</p>

<p>
A class with the @GameConfiguration can also define @GameComponent's, as well as manipulate already initialized @GameComponent's at runtime. Using @GameComponent for a method can be especially useful if we need to manipulate constructor parameters before initialization. And by adding @GameDepWire to a method, we can manipulate one or several @GameComponent instances after initialization.
</p>
<img src="https://i.imgur.com/oGaM4ki.png" width="550">
<img src="https://i.imgur.com/uVVDSec.png" width="460">


<p>
Essentially a @GameConfiguration class has a lot of influence over the Injector, both pre-initialization and after.
</p>

#### @GameComponent
<p>
This component is better known as a Service compared to the plain Dependency Injection pattern. Assuming every class with a @GameComponent is referenced in a @GameComponents annotation, we can focus on defining dependencies for the component without having to worry about ownership or how to give other classes access. 
</p>

<p>
However every @GameComponent class must have one, and no more, constructor with a @GameDepWire annotation. @GameDepWire (Game Dependency Wiring) signals the constructor to be used by the Injector. If more than one constructor is marked with @GameDepWire, an exception is thrown and the Injector panics.
</p>
<img src="https://i.imgur.com/tuKuoYq.png" width="460">
<p>
It's also important to understand that any @GameDepWire constructor can only accept @GameComponent parameters, otherwise the initialization logic must be defined in a @GameConfiguration in order to work properly.
</p>

#### @GameDepWire
<p>
@GameDepWire (Game Dependency Wiring) can be used on both constructors and methods. It's role is to signal the Injector to invoke a method/constructor. While using it on a constructor causes construction (obviusly), it won't invoke methods within the same object right after. When used on regular methods you should assume potential null pointer exceptions as these methods are invoked some time after all the @GameComponents are initialized.
</p>
<img src="https://i.imgur.com/kC4bHa0.png" width="560">

#### @GameLogic
<p>
@GameLogic is a subset of @GameComponent. While @GameComponent declares a class to be used by the Injector, a @GameLogic class is directly run by our GameLoop at runtime. Because our GameLoop uses the wave design (see GameLoop#Wave) we added the possibility to specify wave number for a GameLogic component. The default is 1, which refers to the first wave.
</p>
<img src="https://i.imgur.com/mbmjuj3.png" width="560">
<p>Here we have implemented Gravity for every living object. Note that we only loop through living players, where as it would be in interest to mark special objects as GravityAffected in the future. As seen the class implements a GameLogicInterface, this is because our GameLoop tries to invoke a run method whenever the logic should be executed.</p>