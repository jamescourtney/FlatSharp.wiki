FlatSharp has two modes of operation:

### Runtime Mode
Runtime mode is characterized by defining your FlatBuffer tables and structs with C# attributes and using ```FlatBufferSerializer``` to generate serializers for them at runtime. Runtime mode requires JIT (since code is generated and loaded at runtime) and also requires some "heavy" nuget packages, such as Roslyn.

When you use Runtime Mode, you typically reference ```FlatSharp``` and ```FlatSharp.Runtime``` from NuGet. 

The following Runtimes are supported when using Runtime mode:
- .NET Core (2.1, 3.1, 5.0)
- .NET Framework (4.7+)

A sample for runtime usage can be found [here](https://github.com/jamescourtney/FlatSharp/blob/master/samples/Example00-AttributeBasedSchemas/MonsterAttributeExample.cs). Runtime mode is incompatible with `ReadyToRun` and Single File Applications.

### Precompiled Mode
In this mode, you define your Flatbuffer tables in ```fbs``` files and use the FlatSharp compiler to generate code when you build your project. Compile time allows full ahead-of-time code generation, so technologies like Mono AOT and IL2CPP are supported.

When you use Compile Mode, you use ```FlatSharp.Compiler``` and ```FlatSharp.Runtime```.

All major C# environments are supported when using the FlatSharp compiler:
- .NET Core (2.1, 3.1, 5.0), including Single File Applications and ReadyToRun
- .NET Framework (4.7+)
- Unity
- Xamarin
- Mono
- Blazor

A sample for compiler usage can be found [here](https://github.com/jamescourtney/FlatSharp/blob/master/samples/Example03-SchemaFiles2/SchemaFilesExample2.fbs). Take note of the structure of the [.csproj](https://github.com/jamescourtney/FlatSharp/blob/master/samples/Samples.csproj) file, where ```FlatSharpSchema``` elements must be declared. Full compiler documentation is available at [[Compiler]].

### Comparison

There are pros and cons to both runtime and compile-time execution modes:

- Runtime mode is extensible, supporting [[Extensibility]] points.
- Runtime mode is limited to runtimes that support JIT compilation, and can have a large first-run cost as the Roslyn compiler initializes.
- Compiled mode allows easy interop with FlatBuffers in other languages (and the canonical implementation).
- Compiled mode supports gRPC service definitions.
- Compiled mode supports IL2CPP and Mono AOT for full native code compilation.
   - Note: While full AOT mode is supported, those wishing to define their own implementations for ```IInputBuffer``` or ```ISpanWriter``` may need to help the compiler see that those types are indeed used in generic methods. [This page](https://docs.unity3d.com/Manual/ScriptingRestrictions.html) from the Unity documentation helps illustrate the problem, which is not unique to FlatSharp.
- Compiled mode can generate some useful things for you, such as [Copy Constructors](https://github.com/jamescourtney/FlatSharp/tree/master/samples/Example06-CopyConstructors) and [Union classes](https://github.com/jamescourtney/FlatSharp/tree/master/samples/Example09-Unions).
