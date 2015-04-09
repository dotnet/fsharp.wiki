# Goals
1. Enable the compiler fsc.exe to build FSC programs that target and execute cross platform using the coreclr
2. Enable the compiler fsc.exe to execute cross platform with coreclr as the runtime environment
3. Enable fsharp interactive fsi.exe to execute cross platform with coreclr as the runtime environment
4. Compatibility
   * Coreclr FSC compiler will be able to build all existing projects 
     * .NET 4.0, 4.5, 4.6, 
     * Portable 7, 47, 78 and 255
     * Mono
   * And also build projects targeting new coreclr

   ___Caveat___ 
_Third party TypeProviders, and the in box type providers will need to be rewritten for the CoreClr many ARE dependent on runtime type resolution rules, E.g. type resolvable from the GAC that are not supported by the CoreCLR_

#Activities
1. **Test infrastructure**
  * fsharpqa and Cambridge test suites updated to build and execute tests using coreclr
  * Nunit unit-test cases migrated to XUnit --- .Net framework have a coreclr xunit test runner
2. **Move lkg to .nuget** 
  * In order to build coreclr we will need to change out lkg for a coreclr based compiler
3. **fssharp.core.dll**
  * Ported to coreclr contracts
  * OSS build scripts update
  * Unit tests for coreclr migrated
3. **fsharp.build.dll**
  * Ported to coreclr contracts
  * This is dependent on Microsoft.build.engine.dll, Microsoft.build.framework.dll, Microsoft.build.utilities.dll, Microsoft.build.dll and Microsoft.build.tasks.
    * msbuild is now open source but not yet ported to coreclr.  This may involve contributing coreclr ports of this code.  Although Roslyn may force the issue before we get to it.
4. **fsharp.compiler.dll**
  * Ported to coreclr contracts
  * This is dependent on Microsoft.build.engine.dll, Microsoft.build.framework.dll, Microsoft.build.utilities.dll, Microsoft.build.dll and Microsoft.build.tasks.
    * msbuild is now open source but not yet ported to coreclr.  This may involve contributing coreclr ports of this code.  Although Roslyn may force the issue before we get to it.
  * Also dependent on ISymWrapper for generating symbol files. .PDB, we will use the same mechanism as Roslyn for producing cross platform symbols.
5. **fsharp.compiler.server.shared.dll**
  * Ported to coreclr contracts
6. **fsharp.compiler.interactive.settings.dll**
  * Ported to coreclr contracts
7. **fsc.exe**
  * Ported to coreclr contracts
8. **fsi.exe / fsianycpu.exe**
  * Ported to coreclr contracts
  * coreclr does not support shadowcopy will need to deal with it before we ship.

This work will be initiated in the branch __coreclr__ [https://github.com/Microsoft/visualfsharp/tree/coreclr](https://github.com/Microsoft/visualfsharp/tree/coreclr)

Pull requests to [https://github.com/Microsoft/visualfsharp/tree/coreclr](https://github.com/Microsoft/visualfsharp/tree/coreclr) please.

Each activity will have an associated issue, for discussion.  In general to avoid us all stepping on each others toes, please let us know which part you are interested in carrying out.  And volunteer on the issue thread for the activity.  For anything we have missed raise an issue for it in the normal way.



