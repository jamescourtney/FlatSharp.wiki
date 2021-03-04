FlatSharp does its best to support creating immutable objects, or immutable properties within objects. Immutability is a useful programming practice in some scenarios, so FlatSharp does its best to help.

### Deserialization Modes
Most deserialized items in FlatSharp are immutable. The exceptions are objects deserialized using the ```GreedyMutable``` (the default) or ```VectorCacheMutable``` options. All other options will throw a ```NotMutableException``` when trying to modify a deserialized object.

### Defining Immutable Tables and Structs

FlatSharp also supports defining immutable tables and structs, using a few different patterns:

#### Init-Only Properties (C# 9)
If you're using C# 9, FlatSharp versions 5 and above support Init Only properties declared with the following patterns. This is the preferred way
to make properties immutable in C# 9.
```c#
public virtual string MyProperty { get; init; }
public virtual string MyProperty { get; protected init; }
public virtual string MyProperty { get; protected internal init; }

public string MyProperty { get; init; }
public string MyProperty { get; protected init; }
public string MyProperty { get; protected internal init; }
```

#### Non-Public Setters
todo