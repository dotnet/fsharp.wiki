# There is not a current way to get a CI build

This document is still here for historical reasons, should the ability to get CI builds be restored.

## Getting CI Builds

> Note that the CI builds require disabling Strong Name validation (requires administrator privileges). See [Using Nightly Releases of the Visual F# Tools](https://github.com/Microsoft/visualfsharp/wiki/Using-Nightly-Releases-of-the-Visual-F%23-Tools) for information on using auto-updating, signed nightly releases.

### Download links

* **Latest master VSIX**: [VisualFSharpOpenSource.vsix](https://ci2.dot.net/job/Microsoft_visualfsharp/job/master/job/release_ci_part1_windows_nt/lastSuccessfulBuild/artifact/release/net40/bin/VisualFSharpOpenSource.vsix) (See install steps below)
* **.NET Framework 4.0 release ZIP**: [bin.zip](https://ci2.dot.net/job/Microsoft_visualfsharp/job/master/job/release_ci_part1_windows_nt/lastSuccessfulBuild/artifact/release/net40/bin/*zip*/bin.zip)
(Contains *fsc.exe*, *fsi.exe*)

### To get a CI build from Jenkins

* Go to [CI Part 1 artifacts of the last successful build of the master branch](https://ci2.dot.net/job/Microsoft_visualfsharp/job/master/job/release_ci_part1_windows_nt/lastSuccessfulBuild/artifact/release/)  
  **Includes:**
  - *.vsix* for Visual Studio Project & Item Templates and Visual Studio IDE Tools
  - net40 build
  - portable259 build
  - portable47 build
  - portable7 build
  - portable78 build

* Go to [CI Part 2 artifacts of the last successful build of the master branch](https://ci2.dot.net/job/Microsoft_visualfsharp/job/master/job/release_ci_part2_windows_nt/lastSuccessfulBuild/artifact/release/)  
  **Includes:**
  - coreclr build
  - net40 build
  - portable259 build
  - portable47 build
  - portable7 build
  - portable78 build

## Using CI Builds

### Using CI Builds of the F# Compiler

On Windows or CoreCLR, you can use ``fsc.exe`` and ``fsi.exe`` directly from the release ZIP (link above).  

If using Mono/Linux or Mono/OSX, please get the latest CI builds from [the cross-platform packaging repository for Mono editions of F#](http://github.com/fsharp/fsharp).

### Installing CI Builds of the Visual F# IDE Tools

1. If you already have Visual F# VSIX installed, uninstall F# Language support via the Visual Studio Installer. Then run
  ```
  VSIXInstaller.exe /u:VisualFSharp
  ```

2. Next run [`sn.exe` (Strong Name Tool)](https://msdn.microsoft.com/en-us/library/k5b5tt23(v=vs.110).aspx) from 
the [Visual Studio developer command prompt](https://msdn.microsoft.com/en-us/library/ms229859%28v=vs.110%29.aspx?f=255&MSPPError=-2147217396) to turn off strong name checking on your machine:
  ```
  sn -Vr *,*
  ```

3. Install the latest master VSIX: [VisualFSharpOpenSource.vsix](https://ci2.dot.net/job/Microsoft_visualfsharp/job/master/job/release_ci_part1_windows_nt/lastSuccessfulBuild/artifact/release/net40/bin/VisualFSharpOpenSource.vsix)

4. Reinstall F# Language support via the Visual Studio Installer

5. You will need to leave strong name checking disabled on your machine while using F# Tools in Visual Studio. When you exit Visual Studio you can re-enable strong name checking:
  ```
  sn -Vu *,*
  ```

**Note**: Currently builds of the master VSIX are unsigned, hence you must disable strong name checking on your machine to install and use them. This is unnecessary if using the signed nightly releases (see [Using Nightly Releases of the Visual F# Tools](https://github.com/Microsoft/visualfsharp/wiki/Using-Nightly-Releases-of-the-Visual-F%23-Tools)).

`sn.exe` can be ran from a standard command prompt at:
```
C:\Program Files (x86)\Microsoft SDKs\Windows\v10.0A\bin\NETFX 4.6 Tools\
```

