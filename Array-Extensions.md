## SortExt

**Description**\
Maps to [Array.Sort](https://docs.microsoft.com/en-us/dotnet/api/system.array.sort)\
Array can be of any type.

**Parameters**\
_None_

**Usage**\
`int[] arr1 = { 2, 5, 3, 4, 1 };`\
`arr1.SortExt();`

Will result in arr1 equal {1, 2, 3, 4, 5 }

***

## BinarySearchExt

**Description**\
Maps to Maps to [Array.BinarySearch](https://docs.microsoft.com/en-us/dotnet/api/system.array.binarysearch)\
Uses binary search algorithm to search for value.

**Parameters**\
_value (object)_

**Usage**\
`int[] arr1 = { 2, 5, 3, 4, 1 };`\
`int i = arr1.BinarySearchExt(3);`

***

## BinarySearchExt

**Description**\
Maps to Maps to [Array.BinarySearch](https://docs.microsoft.com/en-us/dotnet/api/system.array.binarysearch)\
Uses binary search algorithm to search for value.

**Parameters**\
_index (int)_\
_length (int)_\
_value (object)_

**Usage**\
`int[] arr1 = { 2, 5, 3, 4, 1 };`\
`int i = arr1.BinarySearchExt(0, 3, 2);`

***

## AverageExt

**Description**\
Returns a decimal representing the average of a decimal array.

**Parameters**\
_None_

**Usage**\
`decimal[] arr = { 1.0M, 2.0M, 3.0M, 4.0M, 5.0M, 6.0M };`\
`decimal avg = arr.AverageExt();`

***

## AverageExt

**Description**\
Returns a double representing the average of an integer array.

**Parameters**\
_None_

**Usage**\
`int[] arr = { 2, 5, 3, 4, 1 };`\
`double avg = arr.AverageExt();`

***

## AverageExt

**Description**\
Returns a double representing the average of a double array.

**Parameters**\
_None_

**Usage**\
`double[] arr = { 1.0, 2.0, 3.0, 4.0, 5.0, 6.0 };`\
`double avg = arr.AverageExt();`

***

## ClearExt

**Description**\
Maps to [Array.Clear](https://docs.microsoft.com/en-us/dotnet/api/system.array.clear)
Set a range of elements in an array to the default value of each element type.

**Parameters**\
_index (int)_
_length (int)_

**Usage**\
`double[] arr = { 1, 2, 3, 4, 5 };`\
`arr.ClearExt();`

***