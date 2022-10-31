In FlatSharp, you define your Flatbuffer tables in ```fbs``` files and use the FlatSharp compiler to generate code when you build your project. Compile time allows full ahead-of-time code generation, so technologies like Mono AOT, .NET 7 AOT, Unity, and Blazor are all supported.

You need to reference both `FlatSharp.Compiler` and `FlatSharp.Runtime`.

All major C# environments are supported when using the FlatSharp compiler:
- .NET (5.0+), including AOT
- .NET Core (2.1+)
- .NET Framework (4.7+)
- Unity
- Xamarin
- Mono, including AOT
- Blazor

A sample for compiler usage can be found [here](https://github.com/jamescourtney/FlatSharp/blob/master/samples/Example03-SchemaFiles2/SchemaFilesExample2.fbs). Take note of the structure of the [.csproj](https://github.com/jamescourtney/FlatSharp/blob/master/samples/Samples.csproj) file, where ```FlatSharpSchema``` elements must be declared. Full compiler documentation is available at [[Compiler]].
