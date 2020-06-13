# Registration


## Basic Registration

By default, all registrations result in a new instance being created every time the type is resolved. See [Lifecycle Management](#Lifecycle Management) for more on this.

All registrations below result in the same behaviour. Resolving `container.Resolve<FrenchPress>` will create a new instance of `FrenchPress`.

```c#
//Register FrenchPress as FrenchPress
container.Register<FrenchPress>();

container.RegisterType(typeof(FrenchPress));

//Register an expression that executes to create a FrenchPress
container.RegisterExplicit(c => new FrenchPress());
```

To expose a type's interface, register as follows. Resolving `container.Resolve<IBrewEquipment>` will create a new instance of `FrenchPress`.

```c#
//Register a FrenchPress as IBrewEquipment
container.Register<IBrewEquipment, FrenchPress>();

container.RegisterType(typeof(FrenchPress), typeof(IBrewEquipment));

//Register an expression that executes to create a FrenchPress
//as IBrewEquipment
container.RegisterExplicit<IBrewEquipment, FrenchPress>(c => new FrenchPress());
```

### Registering an Instance

There may be times where you want to pass an object instance to the container. This will be resolved as a Singleton.

```c#
var glassPlunger = new FrenchPress();

//Register glassPlunger object as FrenchPress
container.RegisterInstance(glassPlunger);

//Register glassPlunger object as IBrewEquipment
container.RegisterInstance<IBrewEquipment>(glassPlunger);
```



## Lifecycle Management

> :memo: By **default** all registrations are **transient**, resulting in a new instance being created every time the type is resolved.

To register as a Single Instance / Singleton, append `.SingleInstance()`.

```c#
container
  .Register<FrenchPress>()
  .SingleInstance();

container
  .Register<IBrewEquipment, FrenchPress>()
  .SingleInstance();
```



## Named Registrations

>:memo: By **default** only one registration is allowed per container

 The following would result in a `SmartDi.RegisterException` with the message 'FrenchPress is already registered.'

```c#
container.Register<FrenchPress>();
container.Register<FrenchPress>();
```

To get around this we use **named registrations**

```c#
container.Register<FrenchPress>("SixCup");
container.Register<FrenchPress>("ThreeCup");
```
A named registration overload is available for all the register methods.



## Constructor Selection

>:memo: By **default** SmartDi will use the "Greediest Constructor" to create an object. This is the constructor with the most parameters.

You can override this by specifying which constructor to use. For example, lets say our CoffeeRobot has the following constructors:


```c#
//SmartDi will default to this one
public CoffeeRobot(IBrewEquipment equipment, Water water, Grinder grinder)

//2 parameters  
public CoffeeRobot(IBrewEquipment equipment, Water water)  

//single parameter  
public CoffeeRobot(IBrewEquipment equipment)
```

To register with the other constructors:


```c#
//2 parameters  
container.Register<CoffeeRobot>(typeof(IBrewEquipment), typeof(Water));

//single parameter  
container.Register<CoffeeRobot>(typeof(IBrewEquipment);
```

Alternatively, you can decorate the CoffeRobot constructor with Attributes:

```c#
//Greediest
public CoffeeRobot(IBrewEquipment equipment, Water water, Grinder grinder)

//SmartDi will use this flagged constructor
[ResolveUsing]
public CoffeeRobot(IBrewEquipment equipment, Water water)  

//single parameter  
public CoffeeRobot(IBrewEquipment equipment)
```



## Open Generic Types

Say we have a generic FrenchPress that can be either `Glass` or `Plastic`

```c#
public class FrenchPress<T> { }
```

We can register this as an open generic...

```c#
container.RegisterType(typeof(FrenchPress<>));
```

... and resolve both implementations

```c#
var glassPlunger = container.Resolve<FrenchPress<Glass>>();
var plasticPlunger = container.Resolve<FrenchPress<Plastic>>();
```



## IEnumerable

When we register multiple Types with the same Interface, SmartDi is capable of resolving these services as an [IEnumerable](http://msdn.microsoft.com/en-us/library/9eekhta0.aspx).

```c#
container.Register<IBrewEquipment, FrenchPress>("plunger");
container.Register<IBrewEquipment, Chemex>("pour-over");

//Register the Enumerable
container.Register<IEnumerable<IBrewEquipment>>();

var equipments = container.Resolve<IEnumerable<IBrewEquipment>>();

```

> :memo: Order doesn't matter. You can register the Enumerable anywhere.