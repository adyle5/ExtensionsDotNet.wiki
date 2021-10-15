## AddExt

**Description**\
Adds n number of integers to the target integer.

**Parameters**\
_add (params int[])_

**Usage**
```csharp
int a = 5;
int b = 3;
int c = a.AddExt(b);
```
***

## SubtractExt

**Description**\
Subtracts n number of integers to the target integer. 

**Parameters**\
_add (params int[])_

**Usage**
```csharp
int a = 5;
int b = 3;
int c = 1;
int d = a.SubtractExt(b, c);
```
***

## MultiplyExt

**Description**\
Multiplies n number of integers to the target integer.

**Parameters**\
_add (params int[])_

**Usage**
```csharp
int a = 5;
int b = 3;
int d = a.MultiplyExt(b);
```
***

## MultiplyExt

**Description**\
Divides n number of integers to the target integer.\
Return is int representing the number of times can be divided into or the floor.

**Parameters**\
_add (params int[])_

**Usage**
```csharp
int a = 5;
int b = 3;
int d = a.DivideExt(b);
```
***

## AbsExt

**Description**\
Maps to [Math.Abs](https://docs.microsoft.com/en-us/dotnet/api/system.math.abs)\
Absolute Value.\
Types available: decimal, double, short, int, long, sbyte, float

**Parameters**\
_None_

**Usage**
```csharp
float f = float.MinValue;
float absVal = f.AbsExt();
```
***

## AcosExt

**Description**\
Maps to [Math.Acos](https://docs.microsoft.com/en-us/dotnet/api/system.math.acos) \
MSDN: "Returns the angle whose cosine is the specified number."

**Parameters**\
_None_

**Usage**
```csharp
double dou = double.MaxValue;
double angleCos = dou.AcosExt();
```
***

## AsinExt

**Description**\
Maps to [Math.Asin](https://docs.microsoft.com/en-us/dotnet/api/system.math.asin) \
MSDN: "Returns the angle whose sine is the specified number."

**Parameters**\
_None_

**Usage**
```csharp
double dou = double.MaxValue;
double angleSine = dou.AsinExt();
```
***

## AtanExt

**Description**\
Maps to [Math.Atan](https://docs.microsoft.com/en-us/dotnet/api/system.math.atan) \
MSDN: "Returns the angle whose tangent is the specified number."

**Parameters**\
_None_

**Usage**
```csharp
double dou = double.MaxValue;
double angleTan = dou.AtanExt();
```
***

## Atan2Ext

**Description**\
Maps to [Math.Atan2](https://docs.microsoft.com/en-us/dotnet/api/system.math.atan2) \
MSDN: "Returns the angle whose tangent is the quotient of two specified numbers."

**Parameters**\
_x (double)_

**Usage**
```csharp
double x = double.MaxValue;
double y = double.MinValue;
double angleTan2 = x.Atan2Ext(y);
```
***

## CeilingExt

**Description**\
Maps to [Math.Ceiling](https://docs.microsoft.com/en-us/dotnet/api/system.math.ceiling) \
Returns a double or decimal that is the smallest integral value larger than the source double or decimal.

**Parameters**\
_None_

**Usage**
```csharp
double dou = 123.456;
double ceiling = dou.CeilingExt();
```
***

## CosExt

**Description**\
Maps to [Math.Cos](https://docs.microsoft.com/en-us/dotnet/api/system.math.cos) \
Returns the cosine of the source angle.

**Parameters**\
_None_

**Usage**
```csharp
double dou = 123.456;
double cosine = dou.CosExt();
```
***

## CoshExt

**Description**\
Maps to [Math.Cosh](https://docs.microsoft.com/en-us/dotnet/api/system.math.cosh) \
Returns the hyperbolic cosine of the source angle.

**Parameters**\
_None_

**Usage**
```csharp
double dou = 123.456;
double hyperbolicCosine = dou.CoshExt();
```
***

## ExpExt

**Description**\
Maps to [Math.Exp](https://docs.microsoft.com/en-us/dotnet/api/system.math.exp) \
Returns e raised to the power of the source double. [e](https://en.wikipedia.org/wiki/E_%28mathematical_constant%29) represents Euler's number. 

**Parameters**\
_None_

**Usage**
```csharp
double dou = 123.456;
double e = dou.ExpExt();
```
***

## FloorExt

**Description**\
Maps to [Math.Floor](https://docs.microsoft.com/en-us/dotnet/api/system.math.floor) \
Returns a double or decimal that is the first integral value larger than the source double or decimal.

**Parameters**\
_None_

**Usage**
```csharp
decimal dec = 123.456M;
decimal flr = dec.FloorExt();
```
***

## IEEERemainderExt

**Description**\
Maps to [Math.IEEERemainder](https://docs.microsoft.com/en-us/dotnet/api/system.math.ieeeremainder) \
Returns the remainder resulting from the division of x/y.


**Parameters**\
_y (double)_

**Usage**
```csharp
double x = 9;
double y = 7;
double z ieeeRemainder = x.IEEERemainderExt(y);
```
***

## LogExt

**Description**\
Maps to [Math.Log](https://docs.microsoft.com/en-us/dotnet/api/system.math.log) \
Returns the natural logarithm of the source number.


**Parameters**\
_None_

**Usage**
```csharp
double dou = 123.456;
double log = dou.LogExt();
```
***

## LogExt (New Base)

**Description**\
Maps to [Math.Log](https://docs.microsoft.com/en-us/dotnet/api/system.math.log?System_Math_Log_System_Double_System_Double_) \
Returns the logarithm of the source number in a new base.


**Parameters**\
_newBase (double)_

**Usage**
```csharp
double dou = 123.456;
double newBase = 5;
double log = dou.LogExt(newBase);
```
***

## Log10Ext

**Description**\
Maps to [Math.Log10](https://docs.microsoft.com/en-us/dotnet/api/system.math.log10) \
Returns base 10 logarith of the source number.


**Parameters**\
_none_

**Usage**
```csharp
double dou = 123.456;
double log10 = dou.Log10Ext();
```
***

## MaxExt

**Description**\
Maps to [Math.Max](https://docs.microsoft.com/en-us/dotnet/api/system.math.max)\
Returns the larger of the source number and the parameter number.\
Types available: int, double, decimal, byte, sbyte, uint, ushort, float, long, ulong, short

**Parameters**\
_val2 (see available types)_

**Usage**
```csharp
long val1 = 100;
long val2 = 101;
long maxOfl1Orl2 = val1.MaxExt(val2);'
```
***

## MinExt

**Description**\
Maps to [Math.Min](https://docs.microsoft.com/en-us/dotnet/api/system.math.min)\
Returns the smaller of the source number and the parameter number.\
Types available: int, double, decimal, byte, sbyte, uint, ushort, float, long, ulong, short

**Parameters**\
_val2 (see available types)_

**Usage**
```csharp
double val1 = 100.1;
double val2 = 50.2;
double minOfl1Orl2 = val1.MinExt(val2);'
```
***

## PowExt

**Description**\
Maps to [Math.Pow](https://docs.microsoft.com/en-us/dotnet/api/system.math.pow)\
Raises the source double to the power of the parameter double.

**Parameters**\
_y (double)_

**Usage**
```csharp
double x = 9;
double y = 7;
double powxy = x.PowExt(y);'
```
***

## RoundExt

**Description**\
Maps to [Math.Round](https://docs.microsoft.com/en-us/dotnet/api/system.math.round)\
Rounds to the nearest integral value.
Two overloads available that allow you to pass in an integer that sets the number of decimal places to round and _MidPointRounding_ parameter that determines whether rounding up or down if the value is in the middle.
Types available: double, decimal

**Parameters**\
_None_ - Base
_decimals (int)_ - Overload
_mode (MidpointRounding)_ - Overload

**Usage**
```csharp
decimal dec = 12.345M;
MidpointRounding mr = MidpointRounding.AwayFromZero;
int decimals = 2;

decimal dec2 = dou.RoundExt();
decimal dec3 = dou.RoundExt(decimals);
decimal dec4 = dou.RoundExt(mr);
decimal dec5 = dou.RoundExt(decimals, mr);
```
***

## SignExt

**Description**\
Maps to [Math.Sign](https://docs.microsoft.com/en-us/dotnet/api/system.math.sign)\
Returns -1 if number is negative, 1 if the number is positive, or 0 if the number is 0.\
Types available: int, float, long, double, decimal, sbyte, short

**Parameters**\
_None_

**Usage**
```csharp
short sh = 100;
int sign = sh.SignExt();
```
***

## SinExt

**Description**\
Maps to [Math.Sin](https://docs.microsoft.com/en-us/dotnet/api/system.math.sin)\
Returns the sine of the source double (angle).

**Parameters**\
_None_

**Usage**
```csharp
double d = 123.456;
double sine = d.SinExt();
```
***

## SinhExt

**Description**\
Maps to [Math.Sinh](https://docs.microsoft.com/en-us/dotnet/api/system.math.sinh)\
Returns the hyperbolic sine of the source double (angle).

**Parameters**\
_None_

**Usage**
```csharp
double d = 123.456;
double sineH = d.SinhExt();
```
***

## SqrtExt

**Description**\
Maps to [Math.Sqrt](https://docs.microsoft.com/en-us/dotnet/api/system.math.sqrt)\
Returns the square root of the source double.

**Parameters**\
_None_

**Usage**
```csharp
double d = 100;
if (d.SqrtExt() == 100) { ... }
```
***

## TanExt

**Description**\
Maps to [Math.Tan](https://docs.microsoft.com/en-us/dotnet/api/system.math.tan)\
Returns the tangent of the source double (angle).

**Parameters**\
_None_

**Usage**
```csharp
double d = 123.456;
double tangent = d.TanExt();
```
***

## TanhExt

**Description**\
Maps to [Math.Tanh](https://docs.microsoft.com/en-us/dotnet/api/system.math.tanh)\
Returns the hyperbolic tangent of the source double (angle).

**Parameters**\
_None_

**Usage**
```csharp
double d = 123.456;
double tangentH = d.TanhExt();
```
***

## TruncateExt

**Description**\
Maps to [Math.Truncate](https://docs.microsoft.com/en-us/dotnet/api/system.math.truncate)\
Returns the integer part of the source decimal (the part to the left of the decimal point).\
Types available: double, decimal

**Parameters**\
_None_

**Usage**
```csharp
double d = 123.456;
double truncated = d.TruncateExt();
```