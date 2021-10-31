## WriteToFileExt

**Description**\
Write text to a file. If file exists it will overwrite.

**Parameters**\
_path (string)_

**Usage**
```csharp
string lorem = "Lorem ipsum dolor sit amet, consectetur adipiscing elit.";
lorem.WriteToFileExt("c:\\temp\\lorem.txt");
```
Will write **Lorem ipsum dolor sit amet, consectetur adipiscing elit.** to a file located at **c:\temp\lorem.txt**. If the file already exists, it will overwrite the existing content.

***

## WriteToGZippedFileExt

**Description**\
Writes string to a compressed file with the extension gz.

**Parameters**\
_compressedFilePath (string)_

**Usage**
```csharp
string lorem = "Lorem ipsum dolor sit amet, consectetur adipiscing elit.";
lorem.WriteToGZippedFileExt("c:\\temp\\lorem.txt");
```
Will compress the string **lorem** and write to a file located at **c:\temp\lorem.txt**. If the file already exists, it will overwrite the existing content.

***

## ReadFromGZippedFileExt

**Description**\
Reads a GZipped compressed file and returns the content as a decompressed string.

**Parameters**\
_None_

**Usage**
```csharp
string path = "c:\\temp\\lorem.gz";
string decompressedString = path.ReadFromGZippedFileExt();
```
Will read a file located at **c:\temp\lorem.txt** and decompress the contents to a string called **decompressedString**. If file does not exist, will throw a _FileNotFoundException_ exception.

***

## AppendToFileExt

**Description**\
Append Text to a file or creates new file.

**Parameters**\
_path (string)_

**Usage**
```csharp
string lorem = "Lorem ipsum dolor sit amet, consectetur adipiscing elit.";
lorem.AppendToFileExt("c:\\temp\\lorem.txt");
```
Will write **Lorem ipsum dolor sit amet, consectetur adipiscing elit.** to a file located at **c:\temp\lorem.txt**. If the file already exists, it will add the new text to whatever is already in the file. If the file doesn't exist, it will create it and add the new text.