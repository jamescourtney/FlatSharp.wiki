FlatSharp can be extended to support new Types when used from C# with attribute-based compilation. If using FBS files, then FlatSharp does not expose any  extensibility points for compatibility reasons.

FlatSharp intentionally does not expose any type or semantics not present in FlatBuffers. The reason for this is that FlatBuffers is an evolving format, and may include a new type in the future. If FlatSharp had implemented this differently, it would create lots of compatibility concerns. For example, imagine that FlatSharp adds timestamps and stores them as longs with ticks, then FlatBuffers adds timestamps and stores them as UTC timestamps; this would be a compatibility nightmare. Therefore, FlatSharp does not attempt to extend FlatBuffers in any way.

However, there are some extensibility points in FlatSharp that users may take advantage of.

### I/O Interfaces

#### IInputBuffer
The `IInputBuffer` interface is what FlatSharp uses when deserializing. FlatSharp provides the following implementations of `IInputBuffer`:
- `ArrayInputBuffer`, for `byte[]` arrays.
- `ArraySegmentInputBuffer`, for `ArraySegment<byte>`.
- `MemoryInputBuffer`, for `Memory<T>`.
- `ReadOnlyMemoryInputBuffer`, for `ReadOnlyMemory<T>`.

You should use the most specific type that you can. That is -- don't use `MemoryInputBuffer` for a regular byte array. This is because `array.AsMemory().Span` is slower than `array.AsSpan()`.

Implementations of `IInputBuffer` should be straightforward, but you are encouraged to consider the following:
- `IInputBuffer`s should be C# structs instead of classes. This allows the JIT to devirtualize all of the method calls.
- If using FlatSharp 6.1.0 or greater, implement `IInputBuffer2` as well. Though this is not required, it provides a few methods that help FlatSharp accelerate certain workflows, such as write through.
- FlatBuffers integers are encoded as little-endian. Consider whether your implementation will work well on big-endian architectures, or if this applies to you at all.

#### ISpanWriter
`ISpanWriter` is what FlatSharp uses to write data to a buffer when serializing. FlatSharp includes a single implementation of `ISpanWriter` predictably named `SpanWriter`. `SpanWriter` is a thin wrapper around `BinaryPrimitives`. While most customers won't need to implement `ISpanWriter` themselves, those who do are encouraged to:
- Use structs instead of classes. Again, this allows the JIT to devirtualize the method calls.
- Consider endianness of the platform.

### Type Model
The core of FlatSharp is the Type Model. Each CLR `Type` that FlatSharp supports has an associated `ITypeModel`. That is, there is an `ITypeModel` implementation for `byte[]`, just like there is for `YourTable`.

The FlatSharp type model has several responsibilities:
- Validation (Can this string be put in a struct?)
- Discovery / Graph Traversal (What are all the CLR Types that this Table depends on?)
- Code Gen (Create a method to serialize this Table)

There are 2 main interfaces that compose FlatSharp's Type Model system:
`ITypeModel`: Declares all of the above for a given type.
`ITyepModelProvider`: Attempts to resolve CLR `Type`s into `ITypeModel` instances.

Additionally, FlatSharp exposes a final class: `TypeModelContainer`, which is used to register `ITypeModelProvider` instances. 

### Type Facades
All that type model business sounds hard, right? Type facades are the easy way to extend FlatSharp!

A type facade is great when you have type `A` that can be expressed in terms of type `B`. A good example of this is `DateTimeOffset`, since it can be expressed in ticks as a `long`. The serialized format looks identical to the way it would if a long had been used instead of `DateTimeOffset`, so it is possible for other libraries to read the data, provided they know the underlying type.

A Type Facade is composed of three parts:
1) A facade type (`DateTimeOffset`)
2) An underlying type (`long`)
3) An `ITypeFacadeConverter<TUnderlyingType, TFacadeType>` that can convert between the underlying and facade types. This converter must be stateless and be a value type.

Using type facades is easy:
```c#
TypeModelContainer container = TypeModelContainer.CreateDefault();
container.RegisterTypeFacade<long, DateTimeOffset, DateTimeOffsetTypeFacadeConverter>();

// This serializer knows about DateTimeOffset now!
FlatBufferSerializer serializer = new FlatBufferSerializer(options, container);

// ITypeFacadeConverters must be structs. This is to allow use of default(TConverter).Convert()
// in the FlatSharp generated code. This approach avoids allocations.
public struct DateTimeOffsetTypeFacadeConverter : ITypeFacadeConverter<long, DateTimeOffset>
{
    public DateTimeOffset ConvertFromUnderlyingType(long item) 
        => new DateTimeOffset(item, TimeSpan.Zero);

    public long ConvertToUnderlyingType(DateTimeOffset item)
         => item.UtcTicks;
}
```

When registering a Type Facade in FlatSharp, the `TypeModelContainer` will throw an exception if the given type is already supported. This is to guard against new types being introduced in future versions of FlatSharp that misinterpret your data.

Type Facades are only available when using C# attribute annotations to generate your serializers at runtime. There are both technical and design reasons for this choice:
- Using .FBS files for schema implies that you care about compatibility with other languages and other FlatBuffer implementations, which implies you probably don't want to extend the format.
- Type Facades require a Converter to function, which must be compiled when the FlatSharp compiler runs. This leads to a strange chain of dependencies and requires the FlatSharp compiler to support plugins, which is not in the plan of record.

### Implementing ITypeModel
Implementing `ITypeModel` yourself is another possibility for extensibility. While it is certainly possible to implement (FlatSharp does it after all!), there are some good reasons not to attempt this:
1) You are likely to make your serialized data incompatible with other libraries. You may even corrupt your own data.
2) Correctly implementing `ITypeModel` requires detailed knowledge of both FlatBuffers and FlatSharp.
3) FlatSharp does not consider changes to `ITypeModel` to be breaking changes. The interface may change on a minor version without warning. 
4) Expressing what you want as a Type Facade is a simpler developer experience (even if you are using Type Facade to map from `YourType` -> `byte[]`).