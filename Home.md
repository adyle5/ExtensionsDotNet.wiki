ExtensionsDotNet makes working in .NET more productive by providing simple extension methods to perform common tasks. Many of these extension methods map to existing .NET functions hidden away in a namespace.

The library is written against .NET Standard 2.0 and will work in your .NET 5/6, .NET Core, .NET Framework, and Xamarin apps.

In order to check whether a string is null or empty you may write code like this:
```csharp
if (someString == null || someString == "")
{
    // do something
}
```

.NET offers a helper method...
```csharp
if (string.IsNullOrEmpty(someString))
{
    // do something
}
```
The problem is you have to remember that the helper method exists and how to access it. That's a lot to remember. Wouldn't it be easier if you took any instance of a string and these helper methods were available to you by pressing the dot after your object? That's were ExtensionsDotNet comes in.

Using the ExtensionsDoNet **IsNullOrEmptyExt** extension method, you could rewrite the code above as follows:
```csharp
if (someString.IsNullOrEmptyExt())
{
    // do something
}
```
No longer do you need to remember what helper methods are available and where they are located. Just hit the dot after your object and see a list of extensions available to you. All ExtensionsDotNet methods end in Ext. Some are original methods that simplify a common task, and some are maps to existing .NET functions.

To get started, visit the [Setup](https://github.com/adyle5/ExtensionsDotNet/wiki/Setup) page.
