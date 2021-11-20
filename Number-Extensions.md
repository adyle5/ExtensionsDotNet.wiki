## TryParseExt

**Description**\
Maps to [int.TryParse](https://docs.microsoft.com/en-us/dotnet/api/system.int32.tryparse)\
Depends on C# 7.2 or later

**Parameters**\
_input (string)_

**Usage**
```csharp
string input = "1";
int output = 0;
output.TryParseExt(input);
```
***

## ParseExt

**Description**\
Maps to [int.Parse](https://docs.microsoft.com/en-us/dotnet/api/system.int32.parse)\
Depends on C# 7.2 or later

**Parameters**\
_input (string)_

**Usage**
```csharp
string input = "1";
int output = 0;
output.ParseExt(input);
```
***

## ToDateTimeExt

**Description**\
Returns a DateTime object from ticks.

**Parameters**\
_None_

**Usage**
```csharp
long ticks = 123456789;
DateTime d = ticks.ToDateTimeExt();
```
***

## IsNullOrLessThanOneExt

**Description**\
Checks if a nullable number or byte is null or is less than one.\
Types available: int, int16, int64, uint, uint16, uint64, double, single, decimal, byte, sbyte

**Parameters**\
_None_

**Usage**
```csharp
int? i = null;
bool b = i.IsNullOrLessThanOneExt();
```
***

## IsNullOrZeroExt

**Description**\
Checks if a nullable number or byte is null or equals zero.\
Types available: int, int16, int64, uint, uint16, uint64, double, single, decimal, byte, sbyte

**Parameters**\
_None_

**Usage**
```csharp
int? i = 0;
bool b = i.IsNullOrZeroExt();
```
***

## IsEvenExt

**Description**\
Returns true if a number is even.\
Types available: int, double

**Parameters**\
_None_

**Usage**
```csharp
int i = 2;
if (i.IsEvenExt()) { ... }
```
***

## IsOddExt

**Description**\
Returns true if a number is odd.\
Types available: int, double

**Parameters**\
_None_

**Usage**
```csharp
int i = 3;
if (i.IsOddExt()) { ... }
```
***

## IsIntegralExt

**Description**\
Returns a boolean value indicating if number is an integral value.\
Types available: double, decimal

**Parameters**\
_None_

**Usage**
```csharp
double dou = 2.0;
if (dou.IsIntegralExt()) { ... }
```
***

## ToCurrencyExt

**Description**\
Converts number to a currency string using "C2" formatter.\
CultureInfo set to CurrentCulture.\
Types available: double, decimal, float, int

**Parameters**\
_None_

**Usage**
```csharp
double d = 1.99;
string currencyString = d.ToCurrencyExt();
```
Result equals "$1.99" (if in the USA)

***

## ToPercentExt

**Description**\
Converts number to a percent string.\
Optional parameter specifies how many decimals out return. Default value is 2 decimal places.\
Will round value up or down when necessary.\
CultureInfo set to CurrentCulture.\
Types available: double, decimal, float, int

**Parameters**\
_decimals (int)_

**Usage**
```csharp
decimal dec = .23M;
string percentString = dec.ToPercentExt(0);
```
Result equals "23%" (if in the USA)

***

## ToRangeExt

**Description**\
Creates a range of integers starting with the extended type through the count parameter.\
Maps to [Enumerable.Range](https://docs.microsoft.com/en-us/dotnet/api/system.linq.enumerable.range)

**Parameters**\
_count (int)_

**Usage**
```csharp
int num = 0;
int count = 100;
IEnumerable<int> range = num.ToRangeExt(count);
```
Result equals "23%" (if in the USA)

***

## ShuffleExt

**Description**\
Rearranges the individual numbers in an integer.

**Parameters**\
_None_

**Usage**
```csharp
int number = 123456789;
int shuffled = number.ShuffleExt();
```
***

## ToListExt

**Description**\
Creates a list of integers from the individual numbers in the extended int.

**Parameters**\
_None_

**Usage**
```csharp
int number = 123456789;
List<int> numbers = number.ToListExt();
```