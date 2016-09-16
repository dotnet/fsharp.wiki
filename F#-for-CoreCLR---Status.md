This is the list of coreclr features to work on, please add an issue, to discuss ommissions or changes to this list.

See [this issue](https://github.com/Microsoft/visualfsharp/issues/649) for some notes about trying out the ``coreclr`` branch.

To volunteer for a feature, start an issue or submit a PR, if you volunteer please keep in touch, or let us know if you will be unable to complete it.

Feature                                               | Area      | Assigned To | Issue | Pull Request | Status
----------------------------------------------------- | --------- | ----------- | ----- | ------------ | ----- 
Build Nuget Package for Cross Platform F# Compiler    | Build     | [Kevin Ransom](https://github.com/KevinRansom)|  |              | **Completed**
Make CoreClr LKG into .Nuget Pkg use it in OSS Build  | Build     | [Kevin Ransom](https://github.com/KevinRansom)|  |              | **Completed**
Merge master to CoreCLR branch                        | SC        | [Kevin Ransom](https://github.com/KevinRansom) | [701](https://github.com/Microsoft/visualfsharp/pull/701) |[701](https://github.com/Microsoft/visualfsharp/issues/691)| **Completed**
Port NUnit based tests to CoreCLR Nuit 3.0            | Testing   | [Patrick McDonald](https://github.com/PatrickMcDonald) | [690](https://github.com/Microsoft/visualfsharp/issues/690) |   | **Completed**
Migrate fsharp Tests to XUnit 2.0 and CoreCLR         | Tests     | [Enrico Esada](https://github.com/enricosada) | [696](https://github.com/Microsoft/visualfsharp/issues/696) | [#90](https://github.com/Microsoft/visualfsharp/pull/90) | **Completed**
Migrate fsharpqa Tests to XUnit 2.0 and CoreCLR       | Tests     | [Enrico Esada](https://github.com/enricosada) | [697](https://github.com/Microsoft/visualfsharp/issues/697) |  | Not Started
DotnetCLI                                             | Tooling   | [Enrico Esada](https://github.com/enricosada) | [697](https://github.com/Microsoft/visualfsharp/issues/697) |  | **Completed**
Enable CoreCLR debugging of F#                        | Compiler  | [Kevin Ransom](https://github.com/KevinRansom)|       |              | Not Started
Enable Strong name signing with FSC F#                | Compiler  | [Kevin Ransom](https://github.com/KevinRansom)|       |              | **Completed**
FSI on CoreCLR                                        | FSI       | [Kevin Ransom](https://github.com/KevinRansom)|       |              | **Completed**
Add Unix testing to CI (currently App Veyor)          | CI        | @NoOne      |       |              | Not Started
Add FSLEX and FSYACC to OSS build and Port FSLEX and FSYACC to CoreCLR| Build     | @NoOne      |       |              | Not Started
Update OSS all FSharp.Core builds to use project.json | Build     | @NoOne      |       |              | Not Started
Use CoreCLR hosted msbuild ????                       | Build     | @NoOne      |       |              | Not Started
Migrate Templates to use .Nuget pkg of coreclr        | Tooling   | @NoOne      |       |              | Not Started
Pluggable reference resolution                        | Compiler  | @NoOne      |       |              | Not Started
XPlat Assembly FileSystem Resolver                    | Compiler  | @NoOne      |       |              | Not Started
.Nuget Resolver                                       | Compiler  | @NoOne      |       |              | Not Started
Support Managed resources in FSC                      | Compiler  | @NoOne      |       |              | Not Started
Support Native resources in FSC                       | Compiler  | @NoOne      |       |              | Not Started
Compiler reified types for TypeProviders              | FSI       | @NoOne      |       |              | Not Started
RefEmit for generative TPs                            | Compiler  | @NoOne      |       |              | Not Started
Debian packaging for compiler / FSI deployment        | Packaging | @NoOne      |       |              | Not Started
DNX F# test cases                                     | Testing   | @NoOne      |       |              | Not Started
