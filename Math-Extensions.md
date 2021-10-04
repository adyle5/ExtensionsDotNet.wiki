## AddExt

**Description**\
Adds n number of integers to the target integer.

**Parameters**\
_add (params int[])_

**Usage**\
`int a = 5;`\
`int b = 3;`\
`int c = a.AddExt(b);`

***

## SubtractExt

**Description**\
Subtracts n number of integers to the target integer. 

**Parameters**\
_add (params int[])_

**Usage**\
`int a = 5;`\
`int b = 3;`\
`int c = 1;`\
`int d = a.SubtractExt(b, c);`

***

## MultiplyExt

**Description**\
Multiplies n number of integers to the target integer.

**Parameters**\
_add (params int[])_

**Usage**\
`int a = 5;`\
`int b = 3;`\
`int d = a.MultiplyExt(b);`

***

## MultiplyExt

**Description**\
Divides n number of integers to the target integer.\
Return is int representing the number of times can be divided into or the floor.

**Parameters**\
_add (params int[])_

**Usage**\
`int a = 5;`\
`int b = 3;`\
`int d = a.DivideExt(b);`

***

## AbsExt

**Description**\
Maps to [Math.Abs](https://docs.microsoft.com/en-us/dotnet/api/system.math.abs)\
Absolute Value.\
Types available: decimal, double, short, int, long, sbyte, float

**Parameters**\
_None_

**Usage**\
`float f = float.MinValue;`\
`float absVal = f.AbsExt();`

***

## AcosExt

**Description**\
Maps to [Math.Acos](https://docs.microsoft.com/en-us/dotnet/api/system.math.acos) \
MSDN: "Returns the angle whose cosine is the specified number."

**Parameters**\
_None_

**Usage**\
`double dou = double.MaxValue;`\
`double angleCos = dou.AcosExt();`

***

## AsinExt

**Description**\
Maps to [Math.Asin](https://docs.microsoft.com/en-us/dotnet/api/system.math.asin) \
MSDN: "Returns the angle whose sine is the specified number."

**Parameters**\
_None_

**Usage**\
`double dou = double.MaxValue;`\
`double angleSine = dou.AsinExt();`

***

## AtanExt

**Description**\
Maps to [Math.Atan](https://docs.microsoft.com/en-us/dotnet/api/system.math.atan) \
MSDN: "Returns the angle whose tangent is the specified number."

**Parameters**\
_None_

**Usage**\
`double dou = double.MaxValue;`\
`double angleTan = dou.AtanExt();`

***

## Atan2Ext

**Description**\
Maps to [Math.Atan2](https://docs.microsoft.com/en-us/dotnet/api/system.math.atan2) \
MSDN: "Returns the angle whose tangent is the quotient of two specified numbers."

**Parameters**\
_x (double)_

**Usage**\
`double x = double.MaxValue;`\
`double y = double.MinValue;`\
`double angleTan2 = x.Atan2Ext(y);

***

## CeilingExt

**Description**\
Maps to [Math.Ceiling](https://docs.microsoft.com/en-us/dotnet/api/system.math.ceiling) \
Returns a double or decimal that is the smallest integral value larger than the source double or decimal.

**Parameters**\
_x (double)_

**Usage**\
`double dou = 123.456;`
`double ceiling = dou.CeilingExt();`