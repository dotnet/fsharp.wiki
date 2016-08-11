### Getting CI Builds 

To get a CI build from AppVeyor:

1. go to our [AppVeyor CI Project](https://ci.appveyor.com/project/KevinRansom/visualfsharp-radou/) (or follow an AppVeyor link from a PR)
1. select a build
1. choose ``ci_part1`` as the build configuration
1. choose "Artifacts"
1 download ``Release.zip``.

The ``Release.zip`` contains everything created in the ``Release`` directory by a build.

### Using CI Builds of the F# Compiler

On Windows or CoreCLR, you can use ``fsc.exe`` and ``fsi.exe`` directly from the ZIP.  

If using Mono/Linux or Mono/OSX, please get the latest CI builds from [the cross-platform packaging repository for Mono editions of F#](http://github.com/fsharp/fsharp).

### Installing CI Builds of the Visual F# IDE Tools

To install the Visual F# IDE Tools from Release.zip, first run [`sn.exe` (Strong Name Tool)](https://msdn.microsoft.com/en-us/library/k5b5tt23(v=vs.110).aspx) from 
the [developer command prompt](https://msdn.microsoft.com/en-us/library/ms229859%28v=vs.110%29.aspx?f=255&MSPPError=-2147217396) 

```
sn -Vr *,*
```

to turn of strong name checking on your machine, and then run 

```
Release\net40\bin\EnableOpenSource.vsix
```

to run `sn.exe` from the standard command prompt you can locate it at 

```
C:\Program Files (x86)\Microsoft SDKs\Windows\v10.0A\bin\NETFX 4.6 Tools\
```

