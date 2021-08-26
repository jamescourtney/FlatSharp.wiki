# FBS Annotations

FlatSharp supports the general FBS syntax. It does not implement every feature, but tries to warn you in those cases. It also supports some custom extensions that are specific to FlatSharp schemas. Those are documented here. All flatsharp attributes are prefixed with "fs_" to avoid conflicting with other .FBS compilers.

**Standard FBS attributes**
- [key](#key)
- [id](#id)
- [deprecated](#deprecated)
- [required](#required)
- [bit_flags](#bit_flags)

**Unsupported Standard FBS attributes**
- force_align
- flexbuffer
- hash
- original_order

**FlatSharp FBS Extensions**
- [fs_serializer](#fs_serializer): Controls compile-time serializer generation
- [fs_nonVirtual](#fs_nonVirtual): Controls whether properties are virtual or not.
- [fs_defaultCtor](#fs_defaultCtor): Controls how and if default constructors are generated.
- [fs_vector](#fs_vector): Controls the type of vectors (arrays/lists/memory).
- [fs_sortedVector](#fs_sortedVector): Controls whether table vectors are sorted or not.
- [fs_setter](#fs_setter): Controls how property setters are generated.
- [fs_sharedString](#fs_sharedString): Controls Shared Strings.
- [fs_fileId](#fs_fileId): Specifies a file identifier for a table.
- [fs_forceWrite](#fs_forceWrite): Tells FlatSharp to always serialize scalar fields, even if they match the default value.
- [fs_writeThrough](#fs_writeThrough): Enables FlatSharp to change the value of certain fields without a full re-serialize.
- [fs_rpcInterface](#fs_rpcInterface): For `rpc_service`s in FBS files, instructs FlatSharp to generate a `Channel<T>` based set of interfaces.
- [fs_valueStruct](#fs_valueStruct): Indicates that FlatSharp should generate a value type (C# struct) instead of a reference type (C# class) for a  FlatBuffer struct.
- [fs_unsafeStructVector](#fs_unsafeStructVector): Generates fast, unsafe code for accessing indexes of a value struct vector.
- [fs_memoryMarshal](#fs_memoryMarshal): Control the behavior of serializing and parsing value structs.

### fs_serializer
**Description:** Instructs the FlatSharp compiler to pre-generate a serializer for this type and all that it encompasses. Only one serializer may be generated per type. Without this option, FlatSharp will only generate the data contracts. Precompiled Serializers are required for types exposed in gRPC definitions.

**Valid On:** Tables only

**Value Required:** False

**Default Value:** Default

**Valid Values:**
- Default (GreedyMutable)
- GreedyMutable
- Greedy
- VectorCacheMutable
- VectorCache
- PropertyCache
- Lazy

**Examples:**
```
// Table with a default serializer
table MyTable (fs_serializer) { Value : int; }

// Table with a lazy serializer
table LazyTable (fs_serializer:"Lazy") { Value : int; }
```

### fs_nonVirtual
**Description:** Marks a single field (or all the fields in a table/struct) as being non-virtual in the generated C#. Non-Virtual properties are deserialized greedily and perform faster due to JIT inlining. NonVirtual properties are incompatible with many other options, such as ```fs_writeThrough```.

**Valid On:** Tables, Structs, and Fields

**Value Required:** False

**Default Value:** true

**Valid Values:**
- True
- False

**Examples:**
```
// Table that marks all fields as non-virtual
table MyTable (fs_nonVirtual) 
{ 
   Value : int;  // Inherits the fs_nonVirtual setting from the table.
   Value2 : int (fs_nonVirtual:"false"); // overrides the table setting for this field. This will be generated as a virtual property.
}
```

### fs_setter
**Description:** Controls how a property setter is generated for the given field. This, along with the ```fs_defaultCtor``` attribute
can assist in defining immutable objects.

**Valid On:** Fields

**Value Required:** False

**Default Value:** Public

**Valid Values:**
- None
- ProtectedInternal
- Protected
- Public
- PublicInit
- ProtectedInit
- ProtectedInternalInit

**Examples:**
```
table MyTable
{ 
   Value  : int; // generates a public setter property.
   Value2 : int (fs_setter:"None"); // does not generate a setter property.
   Value3 : int (fs_setter:"ProtectedInternal"); // generates a setter with the "protected internal" access modifier
   Value4 : int (fs_setter:"Protected"); // generates a setter with the "protected" modifier.
   Value5 : int (fs_setter:"Public"); // generates a setter with the "public" modifier.

   // These will only compile with C# 9 and above.
   Value6 : int (fs_setter:"PublicInit"); // generates an init-only setter with the "public" access modifier
   Value7 : int (fs_setter:"ProtectedInit"); // generates an init-only setter with the "protected" modifier.
   Value8 : int (fs_setter:"ProtectedInternalInit"); // generates an init-only setter with the "protected internal" modifier.
}
```

### fs_vector
**Description:** Controls the type of vector generated.

**Valid On:** Vector fields

**Value Required:** False

**Default Value:** IList

**Valid Values:**
- IList
- IReadOnlyList
- Array
- Memory
- ReadOnlyMemory
- IIndexedVector

**Examples:**
```
table MyTable
{ 
   // Generates an IList<int> vector
   Value  : [int]; 
   
   // Generates an IList<int> vector
   Value2 : [int] (fs_vector:"IList"); 
   
   // Vector of type IReadOnlyList<int>
   Value3 : [int] (fs_vector:"IReadOnlyList"); 
   
   // Vector of type Memory<byte>. Depending on deserialization mode, this may map a raw segment
   // of the input buffer. Memory vectors only support unsigned bytes.
   Value4 : [ubyte] (fs_vector:"Memory") 

   // Same as above, but with ReadOnlyMemory<byte>
   Value5 : [ubyte] (fs_vector:"ReadOnlyMemory");

   // Generates an int[] vector. Array vectors cannot be lazily allocated.
   Value6 : [int] (fs_vector:"Array");

   // Generates an IIndexedVector<OtherTable> vector. Indexed vectors are always sorted, can only
   // contain tables, and those tables must have a 'Key' attribute specified.
   Value7 : [OtherTable] (fs_vector:"IIndexedVector");
}
```

### fs_sortedVector
**Description:** Controls whether a given vector is sorted at serialization time. Sorted Vectors must contain tables, and the tables must have a single field with the ```Key``` attribute.

**Valid On:** Vector fields

**Value Required:** False

**Default Value:** True

**Valid Values:**
- True
- False

**Examples:**
```
table MyTable
{ 
   Value  : [ItemTable] (fs_sortedVector);
}

table ItemTable
{
   Value : string (Key);
}
```

### Key
**Description:** Indicates that the field in a given table that should be used as the sort key when the table is used as the item of a sorted vector.

**Valid On:** Table fields of type string, int8, uint8, int16, uint16, int32, uint32, int64, uint64, float, or double.

**Value Required:** False

**Default Value:** True

**Valid Values:**
- True
- False

**Examples:**
```
table MyTable
{ 
   Value  : [ItemTable] (fs_sortedVector);
}

table ItemTable
{
   Value : string (Key);
}
```

### fs_sharedString
**Description:** The given string field or string vector should be a ```SharedString```. ```SharedStrings``` are FlatSharp's way of enabling string reuse inside a buffer, which can lead to smaller buffers and better performance in some cases. Note that simply enabling SharedStrings is not enough to enable string sharing. Please refer to the Shared Strings page for more information.

**Valid On:** String fields and String Vectors in tables.

**Value Required:** False

**Default Value:** True

**Valid Values:**
- True
- False

**Examples:**
```
table MyTable
{ 
   // Generates an IList<SharedString> vector
   Value  : [string] (fs_sharedString);
   
   // Generates a SharedString field
   Value2 : string (fs_sharedString); 
}
```

### fs_defaultCtor
**Description:** Controls how FlatSharp generates default (parameterless) constructors for Tables and Structs. This attribute can be used to assist in defining immutable objects. Additional constructors may be added with partial classes.

**Valid On:** Tables and Structs

**Value Required:** False

**Default Value:** "Public"

**Valid Values:**
- "Public"
- "PublicObsolete"
- "None", when used on tables. Invalid on structs.

**Examples:**
```
// Will not have a default constructor.
table MyTable (fs_defaultCtor:"None") { Value : int; }

// Will have a public default constructor with the [Obsolete] attribute applied.
struct MyStruct (fs_defaultCtor:"PublicObsolete") { Value : int }
```

### id
**Description:** Controls the ID (index) of fields in a FlatBuffer table. This allows declaring items out of order. The ```id``` attribute is an all-or-none proposition; it is not possible to only declare ```id``` on some fields.

**Valid On:** Table fields

**Value Required:** False

**Examples:**
```
table MyTable
{
   Value1 : int (id:1);
   Value0 : int (id:0);
}
```

### deprecated
**Description:** Indicates that a table field is deprecated. Deprecated fields continue to occupy an index, but are not serialized or parsed.

**Valid On:** Table fields

**Value Required:** False

**Examples:**
```
table MyTable
{
   Value : int (deprecated);
   Value1 : int;
}
```

### required
**Description:** Indicates that a table field is required. If not set, required fields will throw an exception when serializing and parsing (depending on the deserialization mode, the exception may be thrown at time of access). When a field has the ```required``` attribute, FlatSharp will not generate a nullable reference type annotation to convey this intent.

**Valid On:** Non-scalar Table fields

**Value Required:** False

**Examples:**
```
table MyTable
{
   Value : OtherTable (required);
   Value1 : [int] (required);
}
```

### bit_flags
**Description:** Indicates that an enum should be a set of bit flags. Enums with this attribute carry the ```[Flags]``` attribute. FlatSharp disallows explicit enum values when using ```bit_flags```. Attempting to declare an enum member with a value while also using ```bit_flags``` results in an error.

**Valid On:** Enums

**Value Required:** False

**Examples:**
```
enum MyEnum : ubyte (bit_flags)
{
   One,    // value of 1
   Two,    // value of 2 
   Three,  // value of 4
   Four    // value of 8
}
```

### fs_fileId
**Description:** Indicates a FlatBuffer file identifier to use with the given table. This allows specifying multiple file identifiers in the same file. Valid file identifiers are 4 character ASCII strings.

**Valid On:** Tables

**Value Required:** True

**Examples:**
```
table MyTable (fs_fileId:"abcd") { Value:int; }
```

### fs_forceWrite
**Description:** Indicates that FlatSharp should explicitly serialize scalar fields into the buffer, even when they match the default value. This setting has the side-effect of suppressing FlatSharp's equality comparison when serializing, which will make serialize operations slightly faster.

**Valid On:** Table and Scalar Table Fields

**Value Required:** False

**Default Value:** True

**Examples:**
```
table MyTable 
{ 
    // this field is not opted into force write.
    Value1:int;                 

    // this field is opted into force write
    Value2:int (fs_forceWrite);
}

table MyTable (fs_forceWrite)
{ 
    // this field inherits the forceWrite setting from the table.
    Value1:int;

    // this field opts out of the table setting.
    Value2:int (fs_forceWrite:"false");
}
```

### fs_writeThrough
**Description:** Indicates that property setters on deserialized object should write through to the underlying buffer. This allows minor modifications without a full parse/serialize pass.

**Supported Versions:** FlatSharp 5.4 and above

**Valid On:** Struct Fields, when using ```VectorCacheMutable``` or ```Lazy``` serialization. All other serialization modes will raise an error.

**Value Required:** False

**Default Value:** True

**Examples:**
```
struct MyStruct
{ 
    // Write-through is disabled.
    Value1:int;                 

    // Mutations to this field will write through to the underlying buffer.
    Value2:int (fs_writeThrough);
}
```

### fs_rpcInterface
**Description:** Indicates that FlatSharp should generate and implement interfaces for gRPC clients based on `Channel<T>`. This can assist in creating abstracted interfaces that do not directly depend on gRPC for mocking purposes and other RPC implementations. This only impacts client definitions. Server RPC definitions are still tightly coupled to gRPC.

**Supported Versions:** FlatSharp 5.5 and above

**Valid On:** gRPC `rpc_service` elements.

**Value Required:** False

**Default Value:** `I{RpcServiceName}`

**Examples:**
```
rpc_service MyGrpcService (fs_rpcInterface:"IService")
{
    UnaryCall (Message) : Message;
    ClientStreamingCall (Message) : Message (streaming:"client");
    ServerStreamingCall (Message) : Message (streaming:"server");
    DuplexStreamingCall (Message) : Message (streaming:"duplex");
}
```
Generates:
```c#
// The MyGrpcService Client will implement this interface.
// The interface contract uses channels to abstract out the underlying gRPC details. For information about channels, see:
// https://devblogs.microsoft.com/dotnet/an-introduction-to-system-threading-channels/
public interface IService
{
    // A normal async unary call.
    Task<Message> UnaryCall(Message request, CancellationToken token);

    // Streams items from the requestStream into the underlying gRPC channel. Once the requestStream is completed by the  
    // corresponding ChannelWriter instance, the server streaming call will finish and return the result.
    Task<Message> ClientStreamingCall(ChannelReader<Message> requestStream, CancellationToken token);

    // Streams items from the server into the given responseStream parameter. The caller may read these by using
    // the ChannelReader<Message> instance created with the writer.
    Task ServerStreamingCall(Message request, ChannelWriter<Message> responseStream, CancellationToken token);

    // Streams items bidirectionally from both client and server. Note that requestStream and responseStream should be different channels,
    // otherwise the messages will go in a loop.
    Task DuplexStreamingCall(ChannelReader<Message> requestStream, ChannelWriter<Message> responseStream, CancellationToken token);
}
```

### fs_valueStruct
**Description:** For a struct, indicates that FlatSharp should generate a C# `struct` instead of a C# `class`. Value structs may only contain other value types, including other value structs, scalars, and enums. Reference structs may contain value structs.

**Supported Versions:** FlatSharp 5.7 and above

**Valid On:** `struct` elements

**Value Required:** False

**Default Value:** `true`

**Examples:**
```
struct Vec3 (fs_valueStruct)
{
    X : float;
    Y : float;
    Z : float;
}
```
Generates:
```c#
[FlatBufferStruct]
[StructLayout(LayoutKind.Explicit, Size = 12)]
public struct Vec3
{
      [FieldOffset(0)] public float X;
      [FieldOffset(4)] public float Y;
      [FieldOffset(8)] public float Z;
}
```

### fs_unsafeStructVector
**Description:** Generates unsafe code for accessing struct vector members inside a value struct. The unsafe code is often twice as fast as the equivalent safe code, but requires compiling with `/unsafe` or adding `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` to the `.csproj` file.

**Supported Versions:** FlatSharp 5.7 and above

**Valid On:** Struct vector fields in value (`fs_valueStruct`) structs.

**Value Required:** False

**Default Value:** `true`

**Examples:**
```
struct Sha256 (fs_valueStruct)
{
    Value : [ ubyte : 32 ] (fs_unsafeValueStruct);
}
```
Generates:
```c#
public static ref byte Value_Item(ref Sha256 item, int index)
{
    if ((uint)index >= 32)
    {
        throw new IndexOutOfRangeException();
    }

    return Unsafe.Add<byte>(ref item.__flatsharp__Value_0, index);
}
```

### fs_memoryMarshal
**Description:** A hint to FlatSharp about how to use `MemoryMarshal.Cast` when serializing and deserializing value type structs. Value type structs have the same layout in memory as they do in the FlatBuffer, so FlatSharp can serialize and deserialize these with without going field-by-field. This is often a performance win when the number of items in a value struct is large. However, different runtimes behave differently (there are large variations in performance of this method between .NET Core 2.1, 3.1, and NET 5.0, not to mention Unity and other runtimes). To allow for users using many different targets that may have their own quirks, `fs_memoryMarshal` allows tuning the mechanism for value structs for what is most efficient for the given platform. Note that even when Memory Marshalling is enabled, FlatSharp will fall back to field-by-field deserialization in certain situations, such as big-endian architectures.

**Supported Versions:** FlatSharp 5.7.1 and above

**Valid On:** Value type (`fs_valueStruct`) structs.

**Value Required:** False

**Valid Values:**
- Default - FlatSharp will decide whether to use `MemoryMarshal.Cast` or not, depending on the complexity of the struct.
- Never - `MemoryMarshal.Cast` is completely disabled for the struct.
- Serialize - `MemoryMarshal.Cast` is used for serialization, but not for parsing.
- Parse - `MemoryMarshal.Cast` is used for parsing, but not serialization.
- Always - `MemoryMarshal.Cast` is used for both parsing and serialization.

**Default Value:** `Default`

**Examples:**
```
struct Vec3 (fs_valueStruct, fs_memoryMarshal:"Always")
{
    X : float;
    Y : float;
    Z : float
}
```
Generates (For serialization):
```c#
Span<byte> sizedSpan = span.Slice(offset, 12);
if (BitConverter.IsLittleEndian) // Setting the value to "disabled" or "parse" would remove this block from the serialize method.
{
    var tempSpan = System.Runtime.InteropServices.MemoryMarshal.Cast<byte, global::BenchmarkCore.Vec3>(sizedSpan);
    tempSpan[0] = value;
}
else
{
    // Write field by field. 
    WriteFloat(spanWriter, sizedSpan, value.X, 0);
    WriteFloat(spanWriter, sizedSpan, value.Y, 4);
    WriteFloat(spanWriter, sizedSpan, value.Z, 8);
}
```