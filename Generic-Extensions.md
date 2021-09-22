## DeepCopyExt

### Description
Performs a deep copy of an object.\
Object must be a class and must be serializable.

### Parameters
_None_

### Usage
`string str1 = "test";`\
`string str2 = str1.DeepCopyExt();`\

Will str2 will be a deep copy of str1 that do not reference the same location in memory.


***

## ToBooleanExt

### Description
Maps to [Convert.ToBoolean](https://docs.microsoft.com/en-us/dotnet/api/system.convert.toboolean)
Converts value and returns new boolean.

### Parameters
_None_

### Usage
`string t = "true";`\
`bool b = t.ToBooleanExt();`

***

## ToByteExt

### Description
Maps to [Convert.ToByte](https://docs.microsoft.com/en-us/dotnet/api/system.convert.tobyte)
Converts value and returns new 8-bit unsigned integer.

### Parameters
_None_

### Usage
`string t = "1";`\
`byte b = t.ToByteExt();`

***

## ToCharExt

### Description
Maps to [ Convert.ToChar](https://docs.microsoft.com/en-us/dotnet/api/system.convert.tochar)
Converts value and returns new a unicode character.

### Parameters
_None_

### Usage
`string t = "c";`\
`char c = t.ToCharExt();`