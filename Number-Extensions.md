## TryParseExt

**Description**\
Maps to [int.TryParse](https://docs.microsoft.com/en-us/dotnet/api/system.int32.tryparse)\
Depends on C# 7.2 or later

**Parameters**\
_input (string)_

**Usage**\
`string input = "1";`\
`int output = 0;`\
`output.TryParseExt(input);`

***

## ParseExt

**Description**\
Maps to [int.Parse](https://docs.microsoft.com/en-us/dotnet/api/system.int32.parse)\
Depends on C# 7.2 or later

**Parameters**\
_input (string)_

**Usage**\
`string input = "1";`\
`int output = 0;`\
`output.ParseExt(input);`

***

## ToDateTimeExt

**Description**\
Returns a DateTime object from ticks.

**Parameters**\
_None_

**Usage**\
`long ticks = 123456789;`\
`DateTime d = ticks.ToDateTimeExt();`

***

## IsNullOrLessThanOneExt

**Description**\
Checks if a nullable integer is null or is less than one.

**Parameters**\
_None_

**Usage**\
`int? i = null;`\
`bool b = i.IsNullOrLessThanOneExt();`