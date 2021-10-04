## ToBase64StringExt

**Description**\
Maps to [Convert.ToBase64String](https://docs.microsoft.com/en-us/dotnet/api/system.convert.tobase64string)

**Parameters**\
_None_

**Usage**\
`byte[] bytes = { 64, 23, 1, 77, 12, 65, 45 };`\
`string str64 = bytes.ToBase64StringExt();`

***

## GetBytesExt

**Description**\
Maps to [Encoding.GetBytes](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding.getbytes)\
Converts a char array to a byte array.\
Optional index and count parameters

**Parameters**\
_index (int)_ - Optional\
_count (int)_ - Optional

**Usage**\
`char[] arr = { 'a', 'b', 'c', 'd', 'e' };`\
`byte[] bytes = arr.GetBytesExt();`

***