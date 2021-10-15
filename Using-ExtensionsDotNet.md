Add the following using statement in any class you want to use ExtensionsDotNet:

`using Extensions.net;`

All ExtensionDotNet extension methods end in Ext. When using Visual Studio, In order to easily see all the available methods without having to parse through all the .NET methods, type .Ext after your object and Intellisense will filter only the extension methods that contain Ext. 
```csharp
string str = "some string value";
str.Ext...
```