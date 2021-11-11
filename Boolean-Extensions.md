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
Will result in output equal to true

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
Will result in output equal to true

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
Will result in areEqual equal to true

***

## AssertExt

**Description**\
If extended object's condition is false, will output a message to the trace listener.\
Maps to [Trace.Assert](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.trace.assert)

**Parameters**\
_None_

**Usage**
```csharp
bool condition = 2 > 3;
condition.AssertExt();
```
Will output:\
---- DEBUG ASSERTION FAILED ----\
---- Assert Short Message ----\
\
---- Assert Long Message ----

***

## AssertExt (w/short message)

**Description**\
If extended object's condition is false, will output provided message to the trace listener.\
Maps to [Trace.Assert](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.trace.assert)

**Parameters**\
_shortMessage (string)_

**Usage**
```csharp
bool condition = 2 > 3;
string msg = "short message";
condition.AssertExt(msg);
```
Will output:\
---- DEBUG ASSERTION FAILED ----\
---- Assert Short Message ----\
short message\
---- Assert Long Message ----

***

## AssertExt (w/detailed message)

**Description**\
If extended object's condition is false, will output provided short and detailed messages to the trace listener.\
Maps to [Trace.Assert](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.trace.assert)

**Parameters**\
_shortMessage (string)_
_detailedMessage (string)_

**Usage**
```csharp
bool condition = 2 > 3;
string msg = "short message";
string details = "detailed message";
condition.AssertExt(msg, details);
```
Will output:\
---- DEBUG ASSERTION FAILED ----\
---- Assert Short Message ----\
short message\
---- Assert Long Message ----\
detailed message