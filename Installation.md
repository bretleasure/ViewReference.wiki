## [Download and Install from the Autodesk App Store](https://apps.autodesk.com/INVNTOR/en/Detail/Index?id=5865579890990954428&appLang=en&os=Win64)

## [Download and Install from GitHub](https://github.com/bretleasure/ViewReference/releases)
1. Download the ViewReferenceAddin-vX.X.X.zip file from the latest release
2. Unzip the contents into `C:\ProgramData\Autodesk\ApplicationPlugins`
3. First time starting Inventor the Addin may need to be unblocked.
   * Go to Tools Tab > Options Panel > Add-ins
     * Find the addin in the Available Add-Ins list and select it. Then Uncheck the *Block* checkbox and check *Load/Unloaded* and *Load Automatically*

## If using the Addin's API outside of iLogic:

The ViewReference.dll needs to be added as a reference to your project
    * NuGet package available on [NuGet.org](https://www.nuget.org/packages/ViewReference) and [GitHub Packages](https://github.com/bretleasure/ViewReference/pkgs/nuget/ViewReference)