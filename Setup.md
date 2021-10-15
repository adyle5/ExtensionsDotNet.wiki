Using ExtensionsDotNet is simple. He library is available as a NUGET package in the NUGET gallery on nuget.org. In Visual Studio, There are two ways you can get the package - either using the package manager console or by right clicking on your project and selecting _Manage NUGET Packages_.

## Using the Package Manager Console:

To Install:
`PM> Install-Package ExtensionsDotNet`

To Update:
`PM> Update-Package ExtensionsDotNet`

You can also specify a specific version of ExtensionsDotNet (but we recommend always using the latest version):\
`PM> Install-Package ExtensionsDotNet -Version 1.0.0.0`

## Using NUGET Package Manager UI:

Right click on your project and select _Manage NUGET Packages..._

Click on _Browse_ and enter _ExtensionsDotNet_.

Select _ExtensionsDotNet_ on the left and then click on the _Install_ button on the right.

To update the package follow the same steps but click on _Update_ on the right.

## Using the CLI

If you are using Visual Studio Code or another text editor and would like to use ExtensionsDotNet, you can do so using the NUGET CLI. Open up PowerShell, cmd, or your favorite shell and type in the following:

To Install:
`dotnet add package ExtensionsDotNet`

To Update:
`dotnet update package ExtensionsDotNet`

You can also use _Paket CLI_ or _Cake_ to install the package.

[Using ExtensionsDotNet](https://github.com/adyle5/ExtensionsDotNet/wiki/Using-ExtensionsDotNet)
