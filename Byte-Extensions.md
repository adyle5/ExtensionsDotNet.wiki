## ToBase64StringExt

**Description**\
Maps to [Convert.ToBase64String](https://docs.microsoft.com/en-us/dotnet/api/system.convert.tobase64string)

**Parameters**\
_None_

**Usage**
```csharp
byte[] bytes = { 64, 23, 1, 77, 12, 65, 45 };
string str64 = bytes.ToBase64StringExt();
```
***

## GetBytesExt

**Description**\
Maps to [Encoding.GetBytes](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding.getbytes)\
Converts a char array to a byte array.\
Optional index and count parameters

**Parameters**\
_index (int)_ - Optional\
_count (int)_ - Optional

**Usage**
```csharp
char[] arr = { 'a', 'b', 'c', 'd', 'e' };
byte[] bytes = arr.GetBytesExt();
```
[![GetBytesExt](https://img.youtube.com/vi/vYQE9GZ0pV4/0.jpg)](https://www.youtube.com/watch?v=vYQE9GZ0pV4)

***

## GetBytesUtf8Ext

**Description**\
Maps to [Encoding.UTF8.GetBytes](https://docs.microsoft.com/en-us/dotnet/api/system.text.utf8encoding.getbytes)\
Converts a char array to a byte array.\
Optional index and count parameters

**Parameters**\
_index (int)_ - Optional\
_count (int)_ - Optional

**Usage**
```csharp
char[] arr = { 'a', 'b', 'c', 'd', 'e' };
byte[] bytes = arr.GetBytesUtf8Ext();
```
***

## GetBytesUtf7Ext [Deprecated]

**Description**\
Maps to [Encoding.UTF7.GetBytes](https://docs.microsoft.com/en-us/dotnet/api/system.text.utf7encoding.getbytes)\
Converts a char array to a byte array.\
Optional index and count parameters

**Parameters**\
_index (int)_ - Optional\
_count (int)_ - Optional

**Usage**
```csharp
char[] arr = { 'a', 'b', 'c', 'd', 'e' };
byte[] bytes = arr.GetBytesUtf7Ext();
```
***

## GetBytesUtf32Ext

**Description**\
Maps to [Encoding.UTF32.GetBytes](https://docs.microsoft.com/en-us/dotnet/api/system.text.utf32encoding.getbytes)\
Converts a char array to a byte array.\
Optional index and count parameters

**Parameters**\
_index (int)_ - Optional\
_count (int)_ - Optional

**Usage**
```csharp
char[] arr = { 'a', 'b', 'c', 'd', 'e' };
byte[] bytes = arr.GetBytesUtf32Ext();
```
***

## GetBytesUnicodeExt

**Description**\
Maps to [Encoding.Unicode.GetBytes](https://docs.microsoft.com/en-us/dotnet/api/system.text.unicodeencoding.getbytes)\
Converts a char array to a byte array.\
Optional index and count parameters

**Parameters**\
_index (int)_ - Optional\
_count (int)_ - Optional

**Usage**
```csharp
char[] arr = { 'a', 'b', 'c', 'd', 'e' };
byte[] bytes = arr.GetBytesUnicodeExt();
```
***

## GetBytesASCIIExt

**Description**\
Maps to [Encoding.ASCII.GetBytes](https://docs.microsoft.com/en-us/dotnet/api/system.text.asciiencoding.getbytes)\
Converts a char array to a byte array.\
Optional index and count parameters

**Parameters**\
_index (int)_ - Optional\
_count (int)_ - Optional

**Usage**
```csharp
char[] arr = { 'a', 'b', 'c', 'd', 'e' };
byte[] bytes = arr.GetBytesASCIIExt();
```
***

## GetBytesBigEndianUnicodeExt

**Description**\
Maps to [Encoding.BigEndianUnicode.GetBytes](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding.bigendianunicode)\
Converts a char array to a byte array.\
Optional index and count parameters

**Parameters**\
_index (int)_ - Optional\
_count (int)_ - Optional

**Usage**
```csharp
char[] arr = { 'a', 'b', 'c', 'd', 'e' };
byte[] bytes = arr.GetBytesBigEndianUnicodeExt();
```
***

## GetStringExt

**Description**\
Maps to [System.Text.Encoding.GetString](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding.getstring)

**Parameters**\
_None_

**Usage**
```csharp
byte[] bytes = new byte[] { 100, 52, 3, 65, 76, 12 };
string s = bytes.GetStringExt();
```
***

## GetStringUTF8Ext

**Description**\
Maps to [System.Text.Encoding.UTF8.GetString](https://docs.microsoft.com/en-us/dotnet/api/system.text.utf8encoding.getstring)

**Parameters**\
_None_

**Usage**
```csharp
byte[] bytes = new byte[] { 100, 52, 3, 65, 76, 12 };
string s = bytes.GetStringUTF8Ext();
```
***

## GetStringUTF7Ext [Deprecated]

**Description**\
Maps to [System.Text.Encoding.UTF7.GetString](https://docs.microsoft.com/en-us/dotnet/api/system.text.utf7encoding.getstring)

**Parameters**\
_None_

**Usage**
```csharp
byte[] bytes = new byte[] { 100, 52, 3, 65, 76, 12 };
string s = bytes.GetStringUTF7Ext();
```
***

## GetStringUTF32Ext

**Description**\
Maps to [System.Text.Encoding.UTF32.GetString](https://docs.microsoft.com/en-us/dotnet/api/system.text.utf32encoding.getstring)

**Parameters**\
_None_

**Usage**
```csharp
byte[] bytes = new byte[] { 100, 52, 3, 65, 76, 12 };
string s = bytes.GetStringUTF32Ext();
```
***

## GetStringUnicodeExt

**Description**\
Maps to [System.Text.Encoding.Unicode.GetString](https://docs.microsoft.com/en-us/dotnet/api/system.text.unicodeencoding.getstring)

**Parameters**\
_None_

**Usage**
```csharp
byte[] bytes = new byte[] { 100, 52, 3, 65, 76, 12 };
string s = bytes.GetStringUnicodeExt();
```
***

## GetStringASCIIExt

**Description**\
Maps to [System.Text.Encoding.ASCII.GetString](https://docs.microsoft.com/en-us/dotnet/api/system.text.asciiencoding.getstring)

**Parameters**\
_None_

**Usage**
```csharp
byte[] bytes = new byte[] { 100, 52, 3, 65, 76, 12 };
string s = bytes.GetStringASCIIExt();
```
***

## GetStringBigEndianUnicodeExt

**Description**\
Maps to [System.Text.Encoding.BigEndianUnicode.GetString](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding.bigendianunicode)

**Parameters**\
_None_

**Usage**
```csharp
byte[] bytes = new byte[] { 100, 52, 3, 65, 76, 12 };
string s = bytes.GetStringBigEndianUnicodeExt();
```