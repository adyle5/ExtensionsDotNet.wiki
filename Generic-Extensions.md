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