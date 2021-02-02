Although the application has a good amount of functionality, not a lot of accurate mappings have been made. These mappings are hard to make and require insights from EULYNX and IMSpoor specialists.

Because these mappings will need to be extended later on, the application has made it easy to add new mappings. This page is a tutorial on how to make new mappings, from basic to advanced mappings.

Disclaimer: The classes used in this wiki do not exist in this project, and are there for demonstration purposes only.

This wiki's topics:
* [1 to 1 mapping](#1-to-1-mapping)
* [Conditional 1 to 1 mapping](#Conditional-1-to-1-mapping)
* [1 to many mapping](#1-to-many-mapping)
* [Many to 1 mapping](#Many-to-1-mapping)
* [Many to many mapping](#Many-to-many-mapping)

## 1 to 1 mapping
**1 to 1 mapping is the most basic mapping you will come across. Although it is the first thing you think of when you think of mapping, it will probably be the least used for IMSpoor to EULYNX mapping. These models differ quite substantially, which means 1 to 1 mapping is most often not applicable.**

In the `T Map(U input)` function, you can define the mapping you want. Make sure to keep the Single Responsibility Principle in mind, so don't do any conditional mapping here. By doing this, you will easily find mappings if you need them because they are separated in different files.

```csharp
public class AtoBMappingDefault: IMapping<A, B>
{
    public B Map(A input)
    {
        // Break down input type into different types
        String inputName = input.getName();
        Length inputLength = input.getLength();

        // Format input types into output types
        Name name = new Name(inputName);
        int length = inputLength.quantity;
        
        // Creating result from output types
        var result = new B(name, length);

        return result;
    }
}
```

We cannot just integrate this mapping into the InstanceManager, because we first need to make a mapping selector on top of this mapping. In our 1 to 1 mapping case, it will just return our newly created mapping.

```csharp
public class AtoBMappingSelector : MappingSelector<A, B>
{
    public override IMapping<A, B> Select(A input)
    {
        return new AtoBMappingDefault();
    }
}
```

Now we have to register this to the InstanceManager. We can do this in the dependencies class.

```csharp
public static void RegisterMappingSelectors()
{
    // ...
    InstanceManager.RegisterMappingSelector(new AtoBMappingSelector());
}
```

The mapping will now be registered to the InstanceManager and can be used in our logic, for example in the `AtoBManager`.

```csharp
public class BManager : ItemManager<B>
{
    public B[] GetBs(A[] as){
        B[] bs = as.Select(a => InstanceManager.GetMappingSelector<A, B>().Map(a)).toArray();
        return bs;
    }
}
```

All the logic that considers IMSpoor or EULYNX objects will be defined in its manager.

All done! The 1 to 1 mapping will now be executed when the `B[] GetBs(A[] as)` function is called.

## Conditional 1 to 1 mapping

**In certain cases, you will have to differ the mapping depending on a certain property of the object you want to map. This mapping selection can be done in the mapping selector.**

Here's our default mapping that we created earlier.

```csharp
public class AtoBMappingDefault: IMapping<A, B>
{
    public B Map(A input)
    {
        // Break down input type into different types
        String inputName = input.getName();
        Length inputLength = input.getLength();

        // Format input types into output types
        Name name = new Name(inputName);
        int length = inputLength.quantity;
        
        // Creating result from output types
        var result = new B(name, length);

        return result;
    }
}
```

Now we create our alternate mapping.

```csharp
public class AtoBMappingWithDuration: IMapping<A, B>
{
    public B Map(A input)
    {
        // Break down input type into different types
        String inputName = input.getName();
        Length inputLength = input.getLength();
        Duration inputDuration = input.getDuration();

        // Format input types into output types
        Name name = new Name(inputName);
        int length = inputLength.value;
        int duration = inputDuration.value;
        
        // Creating result from output types
        var result = new B(name, length, duration);

        return result;
    }
}
```

The condition to execute this mapping can be defined in the MappingSelector.

```csharp
public class AtoBMappingSelector : MappingSelector<A, B>
{
    public override IMapping<A, B> Select(A input)
    {
        IMapping<A, B> mapping;
        
        if (input.hasDuration())
        {
            mapping = new AtoBMappingWithDuration();
        }
        else
        {
            mapping = new AtoBMappingDefault();
        }

        return mapping;
    }
}
```

You've just implemented conditional mapping! The right mapping will now be used when a certain condition has been met.

## 1 to many mapping

**Some mappings can result in returning 2 or more objects or arrays when 1 object was given. This problem can be addressed with the `IMappingResult<T>` interface**

Let's say that we want to return an array of B with some extra properties, instead of just the B instance. We'll make a new class implementing the `IMappingResult<T>` interface.

```csharp
public class AtoBMappingResult : IMappingResult<B>
{
    public B[] Bs { get; }
    public int RandomProp { get; }

    public AtoBMappingResult (B[] bs, int randomProp)
    {
        Bs = bs;
        RandomProp = randomProp;
    }
}
```

Now, we will have to create a Mapping and MappingSelector.

```csharp
public class AtoBMappingDefault : IMapping<A, AtoBMappingResult>
{
    public AtoBMappingResult Map(A input)
    {
        B[] bs;
        int randomProp;

        // Some logic to assign both variables, based on the input.
        // ...

        return new AtoBMappingResult(bs, randomProp);
    }
}
```

```csharp
public class AtoBMappingSelector : MappingSelector<A, AtoBMappingResult>
{   
    public override IMapping<A, AtoBMappingResult> Select(A input)
    {
        return new AtoBMappingDefault();
    }
}
```

Make sure to register it to the `InstanceManager`

```csharp
InstanceManager.RegisterMappingSelector(new AtoBMappingSelector());
```

And request a mapping executing with the following command:

```csharp
AtoBMappingResult result = InstanceManager.GetMappingSelector<A, AtoBMappingResult>().Map(a);
```

## Many to 1 mapping
**Advanced mapping can require multiple input objects in order to map them to a single object. Like the 1 to Many mapping, this problem is addressed by implementing the `IMappingDepends<T>` interface.**

First, create your depends object.

```csharp
public class AtoBMappingDepends : IMappingDepends<B>
{
    public A[] As { get; }
    public int RandomProp { get; }

    public AtoBMappingDepends (A[] as, int randomProp)
    {
        As = as;
        RandomProp = randomProp;
    }
}
```

Now, we will have to create a Mapping and MappingSelector.

```csharp
public class AtoBMappingDefault : IMapping<AtoBMappingDepends, B>
{
    public AtoBMappingResult Map(AtoBMappingDepends input)
    {
        A[] as = input.As;
        int randomProp = input.RandomProp;

        // Some logic to assign both variables, based on the input.
        // ...

        return new AtoBMappingDepends(someParameter);
    }
}
```

```csharp
public class AtoBMappingSelector : MappingSelector<AtoBMappingDepends, B>
{   
    public override IMapping<AtoBMappingDepends, B> Select(A input)
    {
        return new AtoBMappingDefault();
    }
}
```

Make sure to register it to the `InstanceManager`

```csharp
InstanceManager.RegisterMappingSelector(new AtoBMappingSelector());
```

And request a mapping executing with the following command:

```csharp
AtoBMappingDepends depends = new AtoBMappingDepends(as, 5);
B result = InstanceManager.GetMappingSelector<AtoBMappingDepends, B>().Map(depends);
```

## Many to many mapping

1 to many mapping and many to 1 mapping can be combined to use many to many mapping.

For example:

```csharp
AtoBMappingDepends depends = new AtoBMappingDepends(as, 5);
AtoBMappingResult result = InstanceManager.GetMappingSelector<AtoBMappingDepends, AtoBMappingResult>().Map(depends);
```