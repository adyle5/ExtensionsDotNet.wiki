## TryParseExt

**Description**\
Maps to [Boolean.TryParse](https://docs.microsoft.com/en-us/dotnet/api/system.boolean.tryparse)

**Parameters**\
_input (string)_

**Usage**
```csharp
string input = "true";
bool output = false;
output.TryParseExt(input);
```
Will result in output equal to true;

***

## ParseExt

**Description**\
Maps to [Boolean.Parse](https://docs.microsoft.com/en-us/dotnet/api/system.boolean.parse)

**Parameters**\
_input (string)_

**Usage**
```csharp
string input = "true";
bool output = false;
output.ParseExt(input);
```
Will result in output equal to true;

***

## EqualsExt

**Description**\
Maps to [Boolean.Equals](https://docs.microsoft.com/en-us/dotnet/api/system.boolean.equals)

**Parameters**\
_input (bool)_

**Usage**
```csharp
bool input = false;
bool output = false;
bool areEqual = output.EqualsExt(input);
```
Will result in areEqual equal to true;