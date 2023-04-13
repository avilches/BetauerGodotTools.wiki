
Introduction
This document provides an overview of the Dependency Injection (DI) system developed for the Godot game engine in C#. The DI system can be used standalone or with attributes, which allows you to easily manage and control the lifecycle of your game objects and services.

Documentation Index
[Prerequisites](https://chat.openai.com/chat/08f9c389-b138-438f-9f33-970354e7bbb4#prerequisites)
[Attributes](https://chat.openai.com/chat/08f9c389-b138-438f-9f33-970354e7bbb4#attributes)
[Singleton](https://chat.openai.com/chat/08f9c389-b138-438f-9f33-970354e7bbb4#singleton)
[Transient](https://chat.openai.com/chat/08f9c389-b138-438f-9f33-970354e7bbb4#transient)
[Inject](https://chat.openai.com/chat/08f9c389-b138-438f-9f33-970354e7bbb4#inject)
[Scanning and Initialization Process](https://chat.openai.com/chat/08f9c389-b138-438f-9f33-970354e7bbb4#scanning-and-initialization-process)
[Lazy Initialization](https://chat.openai.com/chat/08f9c389-b138-438f-9f33-970354e7bbb4#lazy-initialization)
[Using IFactory for Lazy Singletons](https://chat.openai.com/chat/08f9c389-b138-438f-9f33-970354e7bbb4#using-ifactory-for-lazy-singletons)
[Examples](https://chat.openai.com/chat/08f9c389-b138-438f-9f33-970354e7bbb4#examples)
[Conclusion](https://chat.openai.com/chat/08f9c389-b138-438f-9f33-970354e7bbb4#conclusion)
Prerequisites
To use the Dependency Injection system, you need to have a basic understanding of the Godot game engine, C# programming, and dependency injection concepts.

Attributes
Singleton
The [Singleton] attribute indicates that a class should be treated as a Singleton. This means that only one instance of the class will be created and shared across the entire application. By default, Singleton instances are eagerly initialized during the bootstrap process. However, you can modify this behavior using the Lazy field:

csharp
Copy code
[Singleton(Lazy = true)]
public class MyLazySingleton
{
    ...
}
Transient
The [Transient] attribute indicates that a class should be treated as a Transient. This means that a new instance of the class will be created each time it's requested.

csharp
Copy code
[Transient]
public class MyTransientService
{
    ...
}
Inject
The [Inject] attribute is used to mark a field or property where a dependency should be injected. This can be applied to any class to automatically inject the required services.

csharp
Copy code
public class MyClass
{
    [Inject]
    public MySingletonService _singletonService;
}
Scanning and Initialization Process
The scanning process starts in an Autoload node, which is a special node loaded during the bootstrap process. When a node is added to the scene tree, the DI system performs the injection process. All Singleton instances are eagerly instantiated after the first scan in the bootstrap.

Lazy Initialization
By default, Singleton instances are eagerly initialized during the bootstrap process. If you want to delay the initialization of a Singleton until it's actually used, you can set the Lazy field to true:

csharp
Copy code
[Singleton(Lazy = true)]
public class MyLazySingleton
{
    ...
}
When the Lazy field is set to true, the Singleton will not be instantiated until it's first injected into a node.

Using IFactory for Lazy Singletons
To further delay the instantiation of a Lazy Singleton until it's explicitly used, you can use the [Inject] attribute with an IFactory<T>:

csharp
Copy code
public class MyClass
{
    [Inject]
    public IFactory<MyLazySingleton> _factory;
}
By using an IFactory<T>, the DI system will inject a factory for the service instead of directly injecting the instance. This way, the Lazy Singleton will not be created until the user calls the IFactory<T>.Get() method.

Examples
Using a Singleton:

csharp
Copy code
[Singleton]
public class MySingletonService
{
    ...
}

public class MyClass
{
    [Inject]
    public MySingletonService _singletonService;
}
Using a Transient:

csharp
Copy code
[Transient]
public class MyTransientService
{
    ...
}

public class



Alberto Vilches
continue
MyClass
{
[Inject]
public MyTransientService _transientService;
}

kotlin
Copy code

Using a Lazy Singleton:

```csharp
[Singleton(Lazy = true)]
public class MyLazySingleton
{
    ...
}

public class MyClass
{
    [Inject]
    public MyLazySingleton _lazySingleton;
}
Using an IFactory for a Lazy Singleton:

csharp
Copy code
[Singleton(Lazy = true)]
public class MyLazySingleton
{
    ...
}

public class MyClass
{
    [Inject]
    public IFactory<MyLazySingleton> _factory;
}
Conclusion
The Dependency Injection system for Godot in C# provides an easy way to manage the lifecycle of your game objects and services. By using attributes like [Singleton], [Transient], and [Inject], you can specify the desired behavior for your classes and their dependencies. With the added support for Lazy Singletons and IFactory<T>, you can also optimize the initialization process for your services, ensuring that they are only instantiated when actually needed.