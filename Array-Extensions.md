## SortExt

**Description**\
Maps to [Array.Sort](https://docs.microsoft.com/en-us/dotnet/api/system.array.sort)\
Array can be of any type.

**Parameters**\
_None_

**Usage**
```csharp
int[] arr1 = { 2, 5, 3, 4, 1 };
arr1.SortExt();
```

Will result in arr1 equal {1, 2, 3, 4, 5 }

***

## BinarySearchExt

**Description**\
Maps to Maps to [Array.BinarySearch](https://docs.microsoft.com/en-us/dotnet/api/system.array.binarysearch)\
Uses binary search algorithm to search for value.

**Parameters**\
_value (object)_

**Usage**
```csharp
int[] arr1 = { 2, 5, 3, 4, 1 };`
int i = arr1.BinarySearchExt(3);
```
***

## BinarySearchExt

**Description**\
Maps to Maps to [Array.BinarySearch](https://docs.microsoft.com/en-us/dotnet/api/system.array.binarysearch)\
Uses binary search algorithm to search for value.

**Parameters**\
_index (int)_\
_length (int)_\
_value (object)_

**Usage**
```csharp
int[] arr1 = { 2, 5, 3, 4, 1 };
int i = arr1.BinarySearchExt(0, 3, 2);
```
***

## AverageExt

**Description**\
Returns a decimal representing the average of a decimal array.

**Parameters**\
_None_

**Usage**
```csharp
decimal[] arr = { 1.0M, 2.0M, 3.0M, 4.0M, 5.0M, 6.0M };
decimal avg = arr.AverageExt();
```
***

## AverageExt

**Description**\
Returns a double representing the average of an integer array.

**Parameters**\
_None_

**Usage**
```csharp
int[] arr = { 2, 5, 3, 4, 1 };
double avg = arr.AverageExt();
```
***

## AverageExt

**Description**\
Returns a double representing the average of a double array.

**Parameters**\
_None_

**Usage**
```csharp
double[] arr = { 1.0, 2.0, 3.0, 4.0, 5.0, 6.0 };
double avg = arr.AverageExt();
```
***

## ClearExt

**Description**\
Maps to [Array.Clear](https://docs.microsoft.com/en-us/dotnet/api/system.array.clear)\
Set a range of elements in an array to the default value of each element type.

**Parameters**\
_index (int)_\
_length (int)_

**Usage**
```csharp
double[] arr = { 1, 2, 3, 4, 5 };
arr.ClearExt();
```
***

## CopyDeepExt

**Description**\
Performs a deep copy of an array containing reference types.\
O(n) time complexity.

**Parameters**\
_index (int)_ - Optional\
_length (int)_ - Optional

**Usage**
```csharp
string[] arr1 = { "one", "two", "three", "four", "five" };
string[] arr2 = arr1.CopyDeepExt();
```
***

## InsertDeepExt

**Description**\
Copies an array of type T into a new array of type T and inserts a value into the position specified.\
This performs a deep copy of the first of array and of the value being inserted.\
This extension method may have time complexities that make it costly to run on a large array.

**Parameters**\
_value (T)_\
_position (int)_

**Usage**
```csharp
string[] arr1 = { "one", "two", "four", "five" };
string valToInsert = "three";
int position = 2;
string[] arr2 = arr1.InsertDeepExt(valToInsert, position);
```
***

## InsertExt

**Description**\
Copies an array of type T into a new array of type T and inserts a value into the position specified.\
This performs a shallow copy, so the generated array items will share the same memory location as the items in the first array and as the inserted value, if those values are reference types.\
This extension method may have time complexities that make it costly to run on a large array.

**Parameters**\
_value (T)_\
_position (int)_

**Usage**
```csharp
string[] arr1 = { "one", "two", "four", "five" };
string valToInsert = "three";
int position = 2;
string[] arr2 = arr1.InsertExt(valToInsert, position);
```
***

## ConcatenateExt

**Description**\
Concatenate two arrays. Shallow copy only.\
For deep copy (ref types) use ConcatenateDeepExt.

**Parameters**\
_arr2 (T[])_

**Usage**
```csharp
int[] arr1 = { 1, 2, 3 };
int[] arr2 = { 4, 5, 6 };
int[] newArr = arr1.ConcatenateExt(arr2);
```
***

## ConcatenateDeepExt

**Description**\
Concatenate two arrays. Deep copy. For shallow copy use ConcatenateExt.\
Type must implement ISerializable.\
Not recommended for large arrays.

**Parameters**\
_arr2 (T[])_

**Usage**
```csharp
string[] arr1 = { "one", "two", "three" };
string[] arr2 = { "four", "five" };
string[] newArr = arr1.ConcatenateDeepExt(arr2);
```
***

## NewNullArrayExt

**Description**\
Returns a new array with the same size as source array

**Parameters**\
_None_

**Usage**
```csharp
string[] arr1 = { "one", "two", "three", "four", "five" };
string[] arr2 = arr1.NewNullArrayExt();
```
***

## JoinExt

**Description**\
Maps to [string.Join](https://docs.microsoft.com/en-us/dotnet/api/system.string.join)\
Joins the values in an IConvertible array into a string separated by the separator parameter.

**Parameters**\
_separator (string)_

**Usage**
```csharp
string[] arr1 = { "one", "two", "three", "four", "five" };
string str1 = arr1.JoinExt(" ");
```
***

## AverageExt

**Description**\
Returns a double representing the average of an integer, double or decimal array.

**Parameters**\
_None_

**Usage**
```csharp
int[] arr = { 1, 2, 3, 4, 5, 6 };
double avg = arr.AverageExt();
```
***

## MedianExt

**Description**\
Returns a double representing the median of an integer, double or decimal array.

**Parameters**\
_None_

**Usage**
```csharp
int[] arr = { -6, 2, -3, 14, 5, 26 };
double median = arr.MedianExt();
```
***

## ModeExt (Integer)

**Description**\
Returns the mode or modes of an int array as a generic list of integers.

**Parameters**\
_None_

**Usage**
```csharp
int[] arr1 = { -1, 1, 1, 2, 3, 3, 3, 4, 5, 6, 6, 7, 9, 11 };
List<int> modes = arr1.ModeExt();
```
***

## ModeExt (Double)

**Description**\
Returns the mode or modes of a double array as a generic list of doubles.

**Parameters**\
_None_

**Usage**
```csharp
double[] arr1 = { -1, 1, 1, 2, 3, 3, 3, 4, 5.8, 6, 6, 7, 9.5, 11 };
List<double> modes = arr1.ModeExt();
```
***
## ModeExt (Decimal)

**Description**\
Returns the mode or modes of a decimal array as a generic list of decimals.

**Parameters**\
_None_

**Usage**
```csharp
decimal[] arr1 = { -1M, 1M, 1M, 2M, 3M, 3M, 3M, 4M, 5M, 6M, 6M, 7M, 9M, 11M };
List<decimal> modes = arr1.ModeExt();
```
***

## ExistsExt

**Description**\
Maps to [Array.Exists](https://docs.microsoft.com/en-us/dotnet/api/system.array.exists)\
Takes an arrow function as a parameter.

**Parameters**\
_match (Predicate<T>)_

**Usage**
```csharp
string[] arr1 = { "yellow", "green", "blue", "orange", "pink", "purple", "brown", "black", "white", "red", "mauve", "polka dot" };
bool exists = arr1.ExistsExt(x => x == "purple");
```
***

## ContainsExt

**Description**\
Checks if a string array contains a specific string.\
Is case sensitive.\
Uses Linq which may affect time complexity.

**Parameters**\
_match (string)_

**Usage**
```csharp
string[] arr1 = { "yellow", "green", "blue", "orange", "pink", "purple", "brown", "black", "white", "red", "mauve", "polka dot" };
bool contains = arr1.ContainsExt("purple");
```
***

## StartsWithExt

**Description**\
Checks if an element in a string array starts with one or more letters (case sensitive).\
Is case sensitive.\
Uses Linq which may affect time complexity.

**Parameters**\
_match (string)_

**Usage**
```csharp
string[] arr1 = { "yellow", "green", "blue", "orange", "pink", "purple", "brown", "black", "white", "red", "mauve", "polka dot" };
bool startsWith = arr1.StartsWithExt("ora");
```
_Will returns true since orange starts with ora._

***

## EndsWithExt

**Description**\
Checks if an element in a string array ends with a one or more letters (case sensitive).\
Uses Linq which may affect time complexity.

**Parameters**\
_match (string)_

**Usage**
```csharp
string[] arr1 = { "yellow", "green", "blue", "orange", "pink", "purple", "brown", "black", "white", "red", "mauve", "polka dot" };
bool endsWith = arr1.EndsWithExt("nge"));
```
_Will returns true since orange ends with ngw._

***

## FindExt

**Description**\
Maps to [Array.Find](https://docs.microsoft.com/en-us/dotnet/api/system.array.find)\
Returns the first occurrence of an element in an array that matches the arrow function parameter.\
Takes an arrow function as a parameter.\
Uses Linq which may affect time complexity.

**Parameters**\
_value (Predicate<T>)_

**Usage**
```csharp
int[] arr1 = { 100, 45, 57, 85, 203, 125, 30, 10 };
int match = arr1.FindExt(x => x > 100);
```
***

## FindAllExt

**Description**\
Maps to [Array.FindAll](https://docs.microsoft.com/en-us/dotnet/api/system.array.findall)\
Returns an array of all the matching elements in an array that match the arrow function parameter.\
Takes an arrow function as a parameter.\
Uses Linq which may affect time complexity.

**Parameters**\
_match (Predicate<T>)_

**Usage**
```csharp
int[] arr1 = { 100, 45, 57, 85, 203, 125, 30, 10, 45, 155, 35, 45 };
int[] matches = arr1.FindAllExt(x => x > 30 && x <= 40);
```
***

## FindIndexExt

**Description**\
Maps to [Array.FindIndex](https://docs.microsoft.com/en-us/dotnet/api/system.array.findindex)\
Returns the zero-based index of the first element that matches the arrow function parameter.\
Takes an arrow function as a parameter.\
Uses Linq which may affect time complexity.

**Parameters**\
_match (Predicate<T>)_

**Usage**
```csharp
int[] arr1 = { 100, 45, 57, 85, 203, 125, 30, 10, 45, 155, 35, 45 };
int match =  arr1.FindIndexExt(x => x == 45);
```
***

## FindLastExt

**Description**\
Maps to [Array.FindLast](https://docs.microsoft.com/en-us/dotnet/api/system.array.findlast)\
Returns the last occurrence of an element in an array that matches the arrow function parameter.\
Takes an arrow function as a parameter.\
Uses Linq which may affect time complexity.

**Parameters**\
_match (Predicate<T>)_

**Usage**
```csharp
int[] arr1 = { 100, 45, 57, 85, 203, 125, 30, 10, 45, 155, 35, 45 };
int match =  arr1.FindLastExt(x => x == 45);
```
***

## FindLastIndexExt

**Description**\
Maps to [Array.FindLastIndex](https://docs.microsoft.com/en-us/dotnet/api/system.array.findlastindex)\
Returns the zero-based index of the last element that matches the arrow function parameter.\
Takes an arrow function as a parameter.\
Uses Linq which may affect time complexity.

**Parameters**\
_match (Predicate<T>)_

**Usage**
```csharp
int[] arr1 = { 100, 45, 57, 85, 203, 125, 30, 10, 45, 155, 35, 45 };
int match =  arr1.FindLastIndexExt(x => x == 45);
```
***

## FindBetweenExt

**Description**\
Returns an array of all the values that are between an lower bound and an upper bound, not inclusive.\
Uses Linq which may affect time complexity.\
Array can be int, double or decimal.

**Parameters**\
_lower (int)_
_upper (int)_

**Usage**
```csharp
int[] arr1 = { 100, 45, 57, 85, 203, 125, 30, 10, 45, 155, 35, 45 };
int[] arr2 =  arr1.FindBetweenExt(30, 40);
```
***

## FindBetweenInclusiveExt

**Description**\
Returns an array of all the values that are between an lower bound and an upper bound, inclusive.\
Uses Linq which may affect time complexity.\
Array can be int, double or decimal.

**Parameters**\
_lower (int)_
_upper (int)_

**Usage**
```csharp
int[] arr1 = { 100, 45, 57, 85, 203, 125, 30, 10, 45, 155, 35, 45 };
int[] arr2 =  arr1.FindBetweenInclusiveExt(30, 40);
```
***

## FindGreaterThanExt

**Description**\
Returns an array of all the values that are greater than a target number, not inclusive.\
Uses Linq which may affect time complexity.\
Array can be int, double or decimal.

**Parameters**\
_target (int)_

**Usage**
```csharp
int[] arr1 = { 100, 45, 57, 85, 203, 125, 30, 10, 45, 155, 35, 45 };
int[] arr2 =  arr1.FindGreaterThanExt(30);
```
***

## FindGreaterThanInclusiveExt

**Description**\
Returns an array of all the values that are greater than a target number, inclusive.\
Uses Linq which may affect time complexity.\
Array can be int, double or decimal.

**Parameters**\
_target (int)_

**Usage**
```csharp
int[] arr1 = { 100, 45, 57, 85, 203, 125, 30, 10, 45, 155, 35, 45 };
int[] arr2 =  arr1.FindGreaterThanInclusiveExt(30);
```
***

## FindLessThanExt

**Description**\
Returns an array of all the values that are less than a target number, not inclusive.\
Uses Linq which may affect time complexity.\
Array can be int, double or decimal.

**Parameters**\
_target (int)_

**Usage**
```csharp
int[] arr1 = { 100, 45, 57, 85, 203, 125, 30, 10, 45, 155, 35, 45 };
int[] arr2 =  arr1.FindLessThanExt(30);
```
***

## FindLessThanInclusiveExt

**Description**\
Returns an array of all the values that are less than a target number, inclusive.\
Uses Linq which may affect time complexity.\
Array can be int, double or decimal.

**Parameters**\
_target (int)_

**Usage**
```csharp
int[] arr1 = { 100, 45, 57, 85, 203, 125, 30, 10, 45, 155, 35, 45 };
int[] arr2 =  arr1.FindLessThanInclusiveExt(30);
```
***

## ForEachExt

**Description**\
Maps to [Array.ForEach](https://docs.microsoft.com/en-us/dotnet/api/system.array.foreach)\
Iterates through an array and performs the specified action.

**Parameters**\
_action (Action<T>)_

**Usage**
```csharp
int[] arr1 = { 100, 45, 57, 85, 203, 125, 30, 10, 45, 155, 35, 45 };
Action<int> action = new Action<int>((val) => Console.WriteLine("{0:d} squared = {1:d}", val, val * val));
arr1.ForEachExt(action);
```
***

## ReverseExt

**Description**\
Maps to [Array.Reverse](https://docs.microsoft.com/en-us/dotnet/api/system.array.reverse)\
Reverses the order on the array.

**Parameters**\
_None_

**Usage**
```csharp
int[] arr = { 1, 2, 3, 4, 5, 6, 7 };
arr.ReverseExt(action);
```
_arr will equal { 7, 6, 5, 4, 3, 2, 1 }._

***

## ToStringExt

**Description**\
Returns a string representation of the values in an array separated by a comma.\
Optional string parameter to set separator, otherwise a comma is used.

**Parameters**\
_separator (string) - Optional_

**Usage**
```csharp
int[] arr = { 1, 2, 3, 4, 5, 6, 7 };
string arrString = arr.ToStringExt();
```
_arrString  will equal "1,2,3,4,5,6,7"._

***

## ToArraySegmentExt

**Description**\
Returns an ArraySegment from an Array.

**Parameters**\
_offset (int)_\
_length (int)_

**Usage**
```csharp
int[] arr = { 1, 2, 3, 4, 5, 6, 7 };
ArraySegment<int> arrSegment = arr.ToArraySegmentExt(1, 3);
```
***

## SpliceExt

**Description**\
Returns a splice of an array into a new array.

**Parameters**\
_offset (int)_\
_length (int)_

**Usage**
```csharp
int[] arr = { 1, 2, 3, 4, 5, 6, 7 };
int[] arr2 = arr.SpliceExt(1, 3);
```
***

## ResizeExt

**Description**\
Maps to [Array.Resize](https://docs.microsoft.com/en-us/dotnet/api/system.array.resize)\
Changes the size of the array to the value passed in the newSize parameter.\
Because of Type constraints in .NET must pass in the array as a parameter by reference.

**Parameters**\
_sameArray (ref T[])_\
_newSize (int)_

**Usage**
```csharp
int[] arr = { 1, 2, 3, 4, 5, 6, 7 };
arr.ResizeExt(ref arr, 8);
```
***

## DuplicatesExt

**Description**\
Returns all the duplicate values in an array in a new array.\
Uses Linq which may affect time complexity.

**Parameters**\
_None_

**Usage**
```csharp
string[] arr = { "apples", "oranges", "bananas", "peaches", "apples", "pears", "bananas", "kiwis" };
string[] arrOfDups = arr.DuplicatesExt()
```
arrOfDups will equal **{ "apples", "bananas" }**.

***

## RandomExt

**Description**\
Returns a random value from an array.\
If the array is null or empty, will throw an ArgumentNullException.

**Parameters**\
_None_

**Usage**
```csharp
string[] arr = { "apples", "oranges", "bananas", "peaches", "apples", "pears", "bananas", "kiwis" };
string randomFruit = arr.RandomExt();
```
***

## ToXmlExt

**Description**\
Returns a string as Xml from the extended array, were each item of the array is an element in the xml string.\
First paramater is a required element name.\
Root name is optional. If not supplied to the method, the root element will be Root.\
Namespace is optional.

**Parameters**\
_elementName (string)_\
_root (string)_ Default value is "root"\
_ns (string)_ Default value is ""

**Usage**
```csharp
string[] arr = { "apples", "oranges", "bananas", "peaches", "apples", "pears", "bananas", "kiwis" };
string root = "Colors";
string elementName = "Color";
string nameSpace = "https://www.namespace.com";
string xmlString = arr.ToXmlExt(elementName, root, nameSpace);
```
***

## ToXDocumentExt

**Description**\
Returns an XDocument from the extended array, were each item of the array is an element in the XDocument.\
First paramater is a required element name.\
Root name is optional. If not supplied to the method, the root element will be Root.\
Namespace is optional.

**Parameters**\
_elementName (string)_\
_root (string)_ Default value is "root"\
_ns (string)_ Default value is ""

**Usage**
```csharp
string[] arr = { "apples", "oranges", "bananas", "peaches", "apples", "pears", "bananas", "kiwis" };
string root = "Colors";
string elementName = "Color";
string nameSpace = "https://www.namespace.com";
XDocument xDocument = arr.ToXDocumentExt(elementName, root, nameSpace);
```
***

## ToJsonExt

**Description**\
Converts the extended array to a Json array string.\
If the array is not string types, will write the ToString result of each item.

**Parameters**\
_None_

**Usage**
```csharp
string[] arr = { "apples", "oranges", "bananas", "peaches", "apples", "pears", "bananas", "kiwis" };
string json = arr.ToJsonExt();
```
***

## ToJsonExt

**Description**\
Converts the extended array to a Json string with a property that holds an array.\
If the array is not string types, will write the ToString result of each item.

**Parameters**\
_propertyName (string)_

**Usage**
```csharp
string[] arr = { "apples", "oranges", "bananas", "peaches", "apples", "pears", "bananas", "kiwis" };
string propertyName = "colors";
string json = arr.ToJsonExt(propertyName);
```
returns:
{
    "colors":["apples","oranges","bananas","peaches","apples","pears","bananas","kiwis"]
}
***

## IsNullOrEmptyExt

**Description**\
Returns true if the extended array is null or empty.

**Parameters**\
_None_

**Usage**
```csharp
string[] arr1 = { "one", "two", "three" };
bool isNull = arr1.IsNullOrEmptyExt()); // false

string[] arr2 = null;
if (arr2.IsNullOrEmptyExt()) // true
{
    // Do something...
}
```
***

## ToXmlSerializeExt

**Description**\
Uses System.Xml.Serialization.XmlSerializer to serialize an array and return an xml string.

**Parameters**\
_None_

**Usage**
```csharp
string[] arr1 = { "one", "two", "four", "five" };
string xmlString = arr1.ToXmlSerializeExt();
```
Output:
```xml
<?xml version="1.0" encoding="utf-16"?><ArrayOfString xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema"><string>one</string><string>two</string><string>four</string><string>five</string></ArrayOfString>
```

## EveryExt

**Description**\
Returns every nth value of an array in a new IEnumberable collection.

**Parameters**\
_occurence (string)_

**Usage**
```csharp
string[] arr1 = { "one", "two", "four", "five" };
string[] newArr = arr1.EveryExt(2).ToArray().
```
Output:
```csharp
{"two", "four"}
```