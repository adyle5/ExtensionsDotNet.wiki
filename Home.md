ExtensionsDotNet makes working in .NET more productive by providing simple extension methods to perform common tasks. Often, these methods are mappings of existing .NET functionality to are available on other classes or namespaces. At other times they are new methods that will make coding more pleasant.

Here is a simple ExtensionsDotNet string extension example:

In order to check whether a string is null or empty you may write code like this:

`if (someString == null || someString == "")`
`{`
    `// do something`
`}`

Did you know that .NET has a helper method to check if a string is null or empty?

`if (string.IsNullOrEmpty(someString))`
`{`
    `// do something`
`}`

The problem is you have to remember that the helper method exists and that it is a static method of the string class. That's a lot to remember. Wouldn't it be easier if you took any instance of a string and these helper methods were available to you? That's were ExtensionsDotNet comes in.

Using the ExtensionsDoNet **IsNullOrEmptyExt** extension method, you could rewrite the code above as follows:

`if (someString.IsNullOrEmptyExt())`
`{`
    `// do something`
`}`

No longer do you need to remember what helper methods are available and where they are located. Just hit the dot after your object instance and see a list of extensions available to you. Not all extension methods are maps to existing .NET helpers. Some are original extensions that will make you more productive and your code cleaner.



