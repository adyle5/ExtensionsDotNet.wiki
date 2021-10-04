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
Checks if a nullable number or byte is null or is less than one.\
Types available: int, int16, int64, uint, uint16, uint64, double, single, decimal, byte, sbyte

**Parameters**\
_None_

**Usage**\
`int? i = null;`\
`bool b = i.IsNullOrLessThanOneExt();`

***

## IsNullOrZeroExt

**Description**\
Checks if a nullable number or byte is null or equals zero.\
Types available: int, int16, int64, uint, uint16, uint64, double, single, decimal, byte, sbyte

**Parameters**\
_None_

**Usage**\
`int? i = 0;`\
`bool b = i.IsNullOrZeroExt();`

***

## IsEvenExt

**Description**\
Returns true if a number is even.\
Types available: int, double

**Parameters**\
_None_

**Usage**\
`int i = 2;`\
`if (i.IsEvenExt()) { ... }`

***

## IsOddExt

**Description**\
Returns true if a number is odd.\
Types available: int, double

**Parameters**\
_None_

**Usage**\
`int i = 3;`\
`if (i.IsOddExt()) { ... }`

***

## IsIntegralExt

**Description**\
Returns a boolean value indicating if number is an integral value.\
Types available: double, decimal

**Parameters**\
_None_

**Usage**\
`double dou = 2.0;`\
`if (dou.IsIntegralExt()) { ... }`