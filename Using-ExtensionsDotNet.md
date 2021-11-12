Add the following using statement in any class you want to use ExtensionsDotNet:

`using Extensions.net;`

***

All ExtensionDotNet extension methods end in Ext. When using Visual Studio, In order to easily see all the available methods without having to parse through all the .NET methods, type .Ext after your object and Intellisense will filter only the extension methods that contain Ext. 
```csharp
string str = "some string value";
str.Ext...
```

***

For _ASP.NET_ web apps, the easiest way to make ExtensionsDotNet available to all of your web pages (MVC views and razor pages) is to add the Extensions.nst namespace to *_ViewImports.cshtml*.

```csharp
@using WebApplication1
@using WebApplication1.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers

@using Extensions.net
```

***

As of _C# 10.0_, available in _.NET 6_ and higher, you can now declare global using directives by adding *global* before a using statement. For more information on global using directives, refer to the [Microsoft Docs](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-10.0/globalusingdirective).  

```csharp
global using Extensions.net;
```