To get going quickly, see the [QuickStart](https://github.com/z33bs/SmartDi#quickstart).

Throughout the documentation, we will stick with the example of our `CoffeeRobot` which depends on `IBrewEquipment` .



## Inititialising the Container

There are two ways to access the `DiContainer`

```c#
//Use the DiContainer Singleton
DiContainer.Register<IBrewEquipment, FrenchPress>();
```

or

```c#
//Create an instance
IDiContainer container = new DiContainer();
//then use it
container.Register<IBrewEquipment, FrenchPress>();
```

> :warning: **If using instance implementation**: <u>Always</u> assign a new container to a `IDiContainer` reference. The DiContainer class uses [explicit interface implementation](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/interfaces/explicit-interface-implementation). Therefore you will only be able to access it's methods through the `IDiContainer` reference.



## Child Containers

> :exclamation: **Only possible with instance implementation** i.e. `IDiContainer container = new DiContainer();`

You can create child containers. This allows you to scope implementations to a specific container. Nesting is possible. The behaviour of child containers is as follows:

* Registrations that are duplicates of the parent container are allowed
* When resolving
  * Child container is searched first
  * If no registration found, SmartDi will continue searching in the parent container
  * If not found, will continue **bubbling up** the ancestor tree if there are nested containers. This default can be modified under [Settings](https://github.com/z33bs/SmartDi/wiki#configure-settings)

```c#
IDiContainer container = new DiContainer();

//Initialise a child container
IDiContainer childcontainer = container.NewChildContainer();

//use it
childcontainer.Register<IBrewEquipment, FrenchPress>();

//Access the parent IDiContainer if needed
var copyOfParent = childcontainer.Parent;

//Initialise a nested child container
IDiContainer grandChildContainer = childcontainer.NewChildContainer();

//Will resolve successfully by bubbling up to childcontainer
var brewEquipment = grandChildContainer.Resolve<IBrewEquipment>();

```

> :memo: **Performance** Child containers are equally fast. However if SmartDi has to bubble up to a parent container, there is a small loss in performance.



## Configure Settings

Settings are global and apply to all containers equally. As such they can only be set using the singleton `DiContainer` instance. The defaults are as follows:

* [Smart Resolve](https://github.com/z33bs/SmartDi/wiki/Resolution#smart-resolve) `DiContainer.Settings.TryResolveUnregistered = true;`
* [Child Containers](https://github.com/z33bs/SmartDi/wiki#child-containers)`DiContainer.Settings.ResolveShouldBubbleUpContainers = true`

