Sometimes it is convenient to have value-type semantics with FlatBuffer structs. Unfortunately, FlatSharp only deserializes data into classes. The class-based deserialization is generally perferable to struct-based serialization in terms of features, flexibility, and performance. However, there are some cases (SIMD processing, GPU interop, etc) where it can be convenient to actually have value-type semantics.

This wiki page details how you can use some extra information that FlatSharp provides to convert segments of your raw FlatBuffers into value-type structs using logic similar to `reinterpret_cast`. Note that this operation is unsafe and should be done only if the requirements of your application demand it and it can be supported with thorough testing. In other words, FlatSharp is giving you a tool; don't use it to cut off your arm!

### Prerequisites
- FlatSharp version 5.5.0 or greater
- A struct deserialized using a non-Greedy parser (`Lazy`/`PropertyCache`/`VectorCache` all work)
- The following FBS file:
```
table Table (fs_serializer:"Lazy") { Points : [Vec3]; }
struct Vec3 { X : float, Y : float, Z : float }
```

### Background
To understand how this works, it is important to understand how FlatBuffers lays out structs in the buffer. FlatBuffer structs are fixed-size blocks of data. The struct itself has alignment equal to its largest member, and items within a struct are aligned according to their natural alignment.

A couple of examples:
FBS        |     Layout      | Total size | Alignment
-----------|-----------------|------------|------------
`struct W { A : byte; B : ulong; }` | `[ A : 1 ][ Padding : 7 ][ B : 8 ]` | 16 bytes | 8 byte boundary
`struct X { A : ulong; B : byte; }` | `[ A : 8 ][ B : 1 ]` | 9 bytes | 8 byte boundary
`struct Y { A : float; B : float; C : float; }` | `[ A : 4 ][ B : 4 ][ C : 4 ]` | 12 bytes | 4 byte boundary
`struct Z { A : ushort; B : int; C : ulong; }` | `[ A : 2 ][ Padding : 2 ][ B : 4 ][ C : 8 ]` | 16 bytes | 8 byte boundary

How might these look when in a vector? Keep in mind that the beginning of the struct must be aligned to that of its largest member?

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

### todo

We are looking to interpret segments of our FlatBuffer as `System.Numerics.Vector3` items. Note that `Vector3` is laid out the same as we declared our FlatBuffer `Vec3` struct (this is very important!)

