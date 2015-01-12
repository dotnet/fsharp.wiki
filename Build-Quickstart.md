#How to Build the Repo - Quickstart

Please see the DEVGUIDE.md, located in the repo root, for full instructions. The primary steps are:

```batch
cd src 
    
gacutil /i ..\lkg\FSharp-2.0.50726.900\bin\FSharp.Core.dll

msbuild fsharp-proto-build.proj

msbuild fsharp-library-build.proj
msbuild fsharp-compiler-build.proj
msbuild fsharp-typeproviders-build.proj
msbuild fsharp-library-unittests-build.proj
```

This will create a debug build of the compiler, interactive, FSharp.Core, FSharp.Data.TypeProviders, and the FSharp.Core unit tests, dropped at `%root%\debug\net40`.