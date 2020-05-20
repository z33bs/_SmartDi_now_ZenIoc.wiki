# Registration
Here's how it looks in practice:
```c#
var container = new DiContainer();

container.Register<Person>();

container.Register<MyService>()
         .As<IService>()
         .MultiInstance();

container.Register<DataStore>()
         .As<IDataStore>()
         .WithKey("defaultImplementation");
```

## Registering Types
### `Register<T>`
A fluent API is used for registration. When registering a type with `Register<T>()` the default is:
* Type-to-resolve is the same as the registered type
* Scope is local to the container
* Will be resolved as a multi-instance
* Will be resolved lazily
### `As<TypeToResolve>`
`As<TypeToResolve>` changes the type-to-resolve to the specified interface which the registered type implements. The defaults changes to:
* Type-to-Resolve is the specified interface
* Will be resolved as a single-instance
### `WithKey(string key)`
SmartDi supports registering with a unique key that will be used to resolve the Type / Instance.
Note that the Type can be resolved normally, or by using the key.

## Registering an Instance

## Scope 
Your project can include multiple `DiContainer` instances. Each container instance will have its own locally scoped registrations. You can also register globally-scoped registrations.

When resolving a Type, SmartDi will first look for a local registration. If none is found it will revert to the global static container. Finally, if no matching type is found, SmartDi will try instantiate the given type if possible.

## Lifecycle management
By default:
* a Type registered as itself will be multi-instance
* if `.As<TypeToResolve()` is specified, it will be resolved as a singleton

The user can override these defaults by specifying `.SingleInstance()` or `.MultiInstance()`
