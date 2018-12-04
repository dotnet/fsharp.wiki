# Running and Debugging Visual F# IDE Code

To run custom builds of the Visual F# IDE components, follow the steps below.  It is assumed that you have already built all components of the repo, as described in DEVGUIDE.md.

### Debugging VFSI
- Install Visual Studio SDK and F# language tools, .NET SDK 4.7.2 and .NET 4.6.1 as described in DEVGUIDE.md
- Git clone the visualfsharp repository https://github.com/Microsoft/visualfsharp.git 
     - If behind a corporate proxy ensure the .Nuget proxy configuration is set. 
- Run `build.cmd` and `build.cmd vs` ensure both of these commands run to completion and the NuGet packages are restored. I'd also recommend running `build.cmd test` to makes sure everything is Green.
- Open `VisualFSharp.sln`
- Select `VisualFSharpFull` as the startup project and build.  

     > On occasion the `CreatePkgDef` build task will fail in `Microsoft.VsSdk.targets` this is if you build again the error should clear. It is possible another will show but this time it will be a different file, rinse and repeat until it builds.  
- Once `VisualFSharpFull` builds you should be able to hit `F5` to run the project 
- Wait.  
- Wait some more,  
- Wait a little more, 
- Finally you be presented with a visual studio instance you can debug.  
    - When debugging Visual studio for the first time it will pull a lot of symbols, this can take a significant amount of time.  

This workflow should allow you to launch Visual Studio using private-built IDE bits. If these steps do not work, please open an issue so we can correct the problem.