Okay now that we have a branch that builds the coreclr version of F# I think it is time that the load can be shared.  @ctaggart  @rojepp have both made a great start.  It's probably going to be more useful if we agree what needs to be done and then work on each item to completion.

These are the most immediate items on our agenda.  That means they are the items we believe need to be completed successfully for us to get to the end point which is an OSS project that builds a platform independent F# compiler and REPL that runs on Windows/Mac and Linux.

This list is nowhere near complete feel free to open issues with suggestions about what needs to be done, and in what order.  I guess we will manage it, in a similar way to how we managed the F# 4.0 work.  It should be noted that PR's not related to this work are still very welcome and will be gratefully received.

___About Tooling:___

We aim to conforms to the latest development tools standards of the DotNet Foundation OSS projects. _(Please note: that F# is associated with the F# Foundation http://www.fsharp.org and not the .NET Foundation)._
In general we prefer solutions based on the tools selected by the Roslyn, NetFX and CoreCLR teams.  The benefit of aligning with those teams, is that we can leverage their team resources, staff, contributors and learnings.  It is our preference that where the .NetCore, .NetFX and Roslyn team have picked a tool, and that we don't use an alternate tool that does a similar Job.

___About DNX:___

DNX is a packaging of the CoreCLR.  When Roslyn Compiler ships it too will be a packaging of the CoreCLR as will the F# Compiler.  At any one moment in time, we may all ship with different versions of the CoreCLR and the various managed assemblies that comprise it.  We will not bind the F# compiler to a particular packaging, we will pick which versions of all of the dependencies that we use.  If we download specific versions of DNX or Roslyn it will be a point in time fix to a specific need.

In order to ensure that the F# compiler is compatible with a specific build of DNX we need to have some test cases that verify that the F# compiler does the right thing W.R.T. DNX.

___Things to do.___

1. Add Unix testing to CI (currently App Veyor)
  + __Note:__ Roslyn and NetFX and CoreCLR use Jenkins, the advantage to us of this is we have a lab of MACS wired up for Jenkins testing.
  + However, the F# community uses other tools, in this case we would consider a non-jenkins alternative.
1. Add FSLEX and FS YACC to OSS build, make them build.
  + port FSLEx and FSYacc to CoreCLR
1. Make a project to build a Nuget package for the current LKG.
  + update the build to use the LKG from Nuget.
1. Make a project to build a Nuget v3.0 FSharp.Core package, for all profiles that we currently support including coreclr.
1. Update the OSS build to use project.json to express FSharp.core project dependencies for all flavours of fsharp.core that we currently build.
1. Port the OSS build to use the CoreClr version of MSBUILD.
1. Merge master changes into update coreclr branch.
1. Port the Nunit tests to XUnit 2.0.  (XUnit is what Roslyn and .NetCore use).
1. Make a Nuget LKG package based on the CoreCLR compiler.
1. Make Visual Studio and Xamarin F# templates use Nuget version of FSharp.Core.
1. Make a Nuget package for the coreclr version of the fsharp compiler.
   + Supports 64 bit Windows/Linux/MAC.
   + Supports 32 bit Windows/Linux/MAC.
1. Make Visual Studio templates and a VSIX that build using the coreclr.
1. Clean up Cambridge (fsharp) test suite, identify cross-platform issues (if any).
   + Refactor cross-platform issues out of suite, design a platform specific test strategy.
   + Port Cambridge suite test cases to XUnit 2.0.
1. Clean up QA suite (fsharpqa), identify cross-platform issues (if any).
   + Refactor cross-platform issues out of suite, design a platform specific test strategy.
   + Port QA suite test cases to XUnit 2.0.
1. Add Support for Cross-Platform portable PDBs.
1. Design a compiler/assembly resolution interface.  Current compiler/FSI have a blended resolution strategy.
   + Implement a file system resolver
   + Implement a nuget resolver
1. Add back to the Compiler support for managed resources / Native Resources
1. Enable FSI on CoreCLR
1. Design TypeProvider interface to support compiler reified types.  Makes it easier for TP authors to reason about what types are available to the generated code.
1. Design implement a lighter ref-emit replacement for generative TP's
1. Debian packaging for compiler / FSI deployment
1. DNX F# test cases, create a set of test cases to ensure that the F# compiler can generate DNX compatible apps. 
This is just a start at the list, I'm sure there are many thousands of items I left off, feel free to start issues discussing the omissions.

There will be a status page where the list of items and status of them will be kept up to date and progress is recorded similar to how we did F# 4.0.
