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

## Uninstalling Nightly Builds to Revert to a Release Build
If you wish to revert your installation of a nightly build, the easiest way is with the Visual Studio Developer Command Prompt. You can open it by searching for "Visual Studio Developer Command Prompt" through the Windows Start Menu. Then, run the following command:

    VSIXInstaller.exe /u:VisualFSharp

This will uninstall your nightly build. This will automatically bring you back to the latest release build of the Visual F# Tools that you have installed.

We’re really excited to have nightly builds for the Visual F# Tools. We encourage you to try them out and provide feedback, especially on new features. You can track any progress for a given feature, bug, or improvement on the Visual F# Github repository.