## IsLeapYearExt

**Description**\
Returns true if the current year of the extended DateTime is a leap year and false if it isn't.\
Maps to [DateTime.IsLeapYear](https://docs.microsoft.com/en-us/dotnet/api/system.datetime.isleapyear)

**Parameters**\
_None_

**Usage**
```csharp
DateTime dt = DateTime.Now;
bool isThisALeapYear = DateTime.IsLeapYear(dt.Year);
```
***

## IsLeapDayExt

**Description**\
Returns a boolean vlaue indicating if the current day of the extended DateTime is a leap day.\
Uses the current culture of the machine.

**Parameters**\
_None_

**Usage**
```csharp
DateTime dt = new DateTime(2020, 2, 29);
bool isThisALeapDay = dt.IsLeapDayExt();
```
***

## DaysInMonthExt

**Description**\
Returns the number of days in the month of the extended DateTime.\
Maps to [DateTime.DaysInMonth](https://docs.microsoft.com/en-us/dotnet/api/system.datetime.daysinmonth)

**Parameters**\
_None_

**Usage**
```csharp
DateTime dt = DateTime.Now;
int daysInMontth = dt.DaysInMonthExt();
```
***

## WeekOfYearExt

**Description**\
Returns which week of the year in the current culture the extended date time belongs to.\
Takes two optional paramaters:\
calendarWeekRule used to determine the first week of the year and \
firstDayOfWeek used to determine what the first day of the year is. \
Defaulted values are CalendarWeekRule.FirstDay and DayOfWeek.Sunday\
Uses the current culture of the machine.

**Parameters**\
_weekRule (CalendarWeekRule)_
_firstDayOfWeek (DayOfWeek)_

**Usage**
```csharp
DateTime dt = new DateTime(2020, 1, 27);
int weekOfYear = dt.WeekOfYearExt();
```