# Deprecated!!
This documentation and feature is deprecated in FlatSharp 5.7.0 and is being considered for removal in FlatSharp 6.0.0. FlatSharp version 5.7.0 supports value type structs natively. Please use that instead.

## Struct Marshalling

Sometimes it is convenient to have value-type semantics with FlatBuffer structs. Unfortunately, FlatSharp only deserializes data into classes. The class-based deserialization is generally perferable to struct-based serialization in terms of features, flexibility, and performance. However, there are some cases (SIMD processing, GPU interop, etc) where it can be convenient to actually have value-type semantics.

### Warning
This wiki page details how you can use some extra information that FlatSharp provides to convert segments of your raw FlatBuffers into value-type structs using logic similar to `reinterpret_cast`. Note that this operation is unsafe and should be done only if the requirements of your application demand it and it can be supported with thorough testing. In other words, FlatSharp is giving you a tool; please don't use it to cut off your arm!

### Prerequisites
- FlatSharp version 5.5.0 or greater
- A struct deserialized using a non-Greedy parser (`Lazy`/`PropertyCache`/`VectorCache` all work)

### Sample
A full sample with working code is available here: https://github.com/jamescourtney/FlatSharp/tree/master/samples/Example15-StructMarshalling

### Background
To understand how this works, it is important to understand how FlatBuffers lays out structs in the buffer. FlatBuffer structs are fixed-size blocks of data. The struct itself has alignment equal to its largest member, and items within a struct are aligned according to their natural alignment.

A few examples:
FBS        |     Layout      | Total size | Alignment
-----------|-----------------|------------|------------
`struct W { A : byte; B : ulong; }` | `[ A : 1 ][ Padding : 7 ][ B : 8 ]` | 16 bytes | 8 byte boundary
`struct X { A : ulong; B : byte; }` | `[ A : 8 ][ B : 1 ]` | 9 bytes | 8 byte boundary
`struct Y { A : float; B : float; C : float; }` | `[ A : 4 ][ B : 4 ][ C : 4 ]` | 12 bytes | 4 byte boundary
`struct Z { A : ushort; B : int; C : ulong; }` | `[ A : 2 ][ Padding : 2 ][ B : 4 ][ C : 8 ]` | 16 bytes | 8 byte boundary

How might these look when in a vector? Keep in mind that the beginning of the struct must be aligned to that of its largest member.

FBS        |     Layout      | Notes
-----------|-----------------|------------
`[W]` | `[ W0 : 16 ][ W1 : 16 ][ W2 : 16 ]` | Padding is internal to `W`, so no padding between vector items.
`[X]` | `[ X0 : 9 ][ Padding : 7 ][ X1 : 9 ][ Padding : 7 ][ X2 : 9 ]` | Padding is added between elements for alignment.
`[Y]` | `[ Y0 : 12 ][ Y1 : 12 ][ Y2 : 12 ]` | No padding needed. Struct is perfectly aligned.
`[Z]` | `[ Z1 : 16 ][ Z2 : 16 ][ Z3 : 16 ]` | Padding is internal to `Z`.

More information is available at:
- https://google.github.io/flatbuffers/flatbuffers_internals.html
- https://github.com/dvidelabs/flatcc/blob/master/doc/binary-format.md#structs
- http://www.catb.org/esr/structure-packing/

### Getting Struct Information
When deserializing a FlatBuffer struct, FlatSharp adds the following interface: `IFlaBufferAddressableStruct`. `IFlatBufferAddressableStruct` exposes 3 pieces of information:
- The offset (index) of where the struct begins in the buffer.
- The alignment of the struct. This corresponds to the alignment column above.
- The FlatBuffer size of the struct. This corresponds to the size column above.

These three pieces of information allow reading from the underlying buffer into CLR value types. A full example is available [in the samples](https://github.com/jamescourtney/FlatSharp/tree/master/samples/Example15-StructMarshalling). This sample is worth reading because it provides an example of a poorly-aligned struct.

### An example

As a simple example, consider the following FBS schema:
```
table Table (fs_serializer:"Lazy") { Points : [Vec3]; }
struct Vec3 { X : float, Y : float, Z : float }
```
Our goal is to iterate through the vector of `Vec3` instances, converting into `System.Numerics.Vector3` in the most efficient way possible.

The process for this is:
- Ensure that your FBS definition has the same layout as the value type you are targeting. `Vector3` is easy because it is just 3 floats, but more complex cases may require care and testing.

- Deserialize the entire table using a non-greedy deserialization method (`IFlatBufferAddressableStruct` is not added to structs in Greedy mode)
```c#
Table parsedTable = Table.Serializer.Parse(buffer);
```

- Test to see if the struct implements `IFlatBufferAddressableStruct`:
```c#
IList<Vec3> points = parsedTable.Points;
if (points is not null && points.Count > 0)
{
    int count = points.Count;
    Vec3 firstPoint = points[0];

    if (firstPoint is IFlatBufferAddressableStruct addressableStruct)
    {
         int offset = addressableStruct.Offset;
         int size = addressableStruct.Size;
         int alignment = addressableStruct.Alignment;
         
         System.Numerics.Vector3 vec3 = ParseAsVec3(buffer, ref offset, size, alignment);
         for (int i = 1; i < count; ++i)
         {
              vec3 += ParseAsVec3(buffer, ref offset, size, alignment);
         }
    }
}
```
- Implement the method to cast the region of buffer into `Vector3`:
```c#
private static System.Numerics.Vector3 ParseAsVector3(Span<byte> data, ref int offset, int size, int alignment)
{
      // The CLR will sometimes count lengths differently than FlatBuffers. This check may
      // not be necessary for your use case. However, it is a mistake to assume that these are always equal.
      int sliceLength = Math.Max(size, Marshal.SizeOf<System.Numerics.Vector3>());

      Span<byte> range = data.Slice(offset, sliceLength);
      Span<System.Numerics.Vector3> changedSpan = MemoryMarshal.Cast<byte, System.Numerics.Vector3>(data);
      
      // Advance the offset cursor by the number of bytes in the struct
      offset += size;

      // Advance the offset again by how many padding bytes are necessary to bring the offset back into alignment
      // for reading the next struct in the vector. This is only significant for structs that are in a vector.
      // This may not be necessary for your use case, depending on the layout of your struct. In the Vector3 example,
      // this is redundant since it is self-aligning.
      offset += FlatSharp.SerializationHelpers.GetAlignmentError(offset, alignment);

      return changedSpan[0];
}
```
