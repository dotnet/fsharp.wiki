## Installing Nightly Builds of the Visual F# Tools

There are a few ways you can get nightly builds. Note that this will only install the Visual F# IDE tools. It will not install nightly versions of the F# compiler, FSI, or FSharp.Core.

### Configuring Extensions and Updates within Visual Studio (Recommended)

This is the recommended approach. The following steps will allow you to configure Extensions and Updates to point to the Visual F# Tools nightly feed. When a new nightly VSIX is published, you will get a notification in Visual Studio.

1. Open **Tools -> Extensions and Updates**.
2. Click "Change your Extensions and Updates settings" on the bottom-left corner.
  ![](https://msdnshared.blob.core.windows.net/media/2017/03/configure-nightly-feed.png)
3. Click "Add" under "Additional Extension Galleries".
  ![](https://msdnshared.blob.core.windows.net/media/2017/03/additional-extension-galleries.png)
4. Under "Name", enter anything you like. Under "URL", enter https://dotnet.myget.org/F/fsharp/vsix
  ![](https://msdnshared.blob.core.windows.net/media/2017/03/configure-name-and-url.png)
5. Click "Apply".
6. Click "OK".

It may take a few minutes for VS to refresh the feed, depending on your machine. Once that has happened, you can open **Tools -> Extensions and Updates** and notice that there is an update to the Visual F# Tools.

### Installing a Nightly VSIX Manually
If you don’t wish to configure Visual Studio to check for updates to the nightly builds, you can always install a given nightly VSIX manually. You can also use this method to access a particular nightly VSIX.

1. Visit https://dotnet.myget.org/feed/fsharp/package/vsix/VisualFSharp
2. Download the latest VSIX (or any you wish, really)
3. Once it has downloaded, install it by double-clicking. You’ll have to close Visual Studio to install it.
This may be helpful if your code worked fine with a previous nightly build, but was broken in the latest one.

### Uninstalling Nightly Builds to Revert to a Release Build
If you wish to revert your installation of a nightly build, the easiest way is with the Visual Studio Developer Command Prompt. You can open it by searching for "Visual Studio Developer Command Prompt" through the Windows Start Menu. Then, run the following command:

    VSIXInstaller.exe /u:VisualFSharp

This will uninstall your nightly build. This will automatically bring you back to the latest release build of the Visual F# Tools that you have installed.

We’re really excited to have nightly builds for the Visual F# Tools. We encourage you to try them out and provide feedback, especially on new features. You can track any progress for a given feature, bug, or improvement on the Visual F# Github repository.

## Getting CI Builds

### Download links

* **Latest master VSIX**: [VisualFSharpOpenSource.vsix](https://ci2.dot.net/job/Microsoft_visualfsharp/job/master/job/release_ci_part1_windows_nt/lastSuccessfulBuild/artifact/release/net40/bin/VisualFSharpOpenSource.vsix) (See install steps below)
* **.NET 4.0 release ZIP**: [bin.zip](https://ci2.dot.net/job/Microsoft_visualfsharp/job/master/job/release_ci_part1_windows_nt/lastSuccessfulBuild/artifact/release/net40/bin/*zip*/bin.zip)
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

* Go to [CI Part 2 artifacts of the last successful build of the master branch](http://dotnet-ci.cloudapp.net/job/Microsoft_visualfsharp/job/master/job/release_ci_part2_windows_nt/lastSuccessfulBuild/artifact/release/)  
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

**Note**: Currently builds of the master VSIX are unsigned, hence you must disable strong name checking on your machine to install and use them. This will be unnecessary if using the signed nightly releases (see top of this document).

`sn.exe` can be ran from a standard command prompt at:
```
C:\Program Files (x86)\Microsoft SDKs\Windows\v10.0A\bin\NETFX 4.6 Tools\
```

