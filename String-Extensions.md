## IsNullOrWhiteSpaceExt

**Description**\
Maps to [string.IsNullOrWhiteSpace](https://docs.microsoft.com/en-us/dotnet/api/system.string.isnullorwhitespace)\
returns true if string is null or white space, false otherwise.

**Parameters**\
_None_

**Usage**
```csharp
string someString = "this is a string";
if (someString.IsNullOrWhiteSpaceExt()) { 
    // do something 
}
```
***

## IsNullOrEmptyExt

**Description**\
maps to [string.IsNullOrEmpty](https://docs.microsoft.com/en-us/dotnet/api/system.string.isnullorempty)\
returns true if string is null or white space, false otherwise.

**Parameters**\
_None_

**Usage**
```csharp
string someString = "this is a string";
if (someString.IsNullOrEmptyExt())
{ 
    // do something 
}
```
***
## IsNotNullOrWhiteSpaceExt

**Description**\
Returns false if string is null or white space, otherwise returns true.

**Parameters**\
_None_

**Usage**
```csharp
string someString = " ";
if (someString.IsNotNullOrWhiteSpaceExt()) { 
    // This is true!
}
```
***

## IsNotNullOrEmptyExt

**Description**\
Returns false if string is null or empty, otherwise returns true.

**Parameters**\
_None_

**Usage**
```csharp
string someString = string.Empty;
if (someString.IsNotNullOrEmptyExt())
{ 
    // This is true!
}
```
***

## CompareExt

****Description\
maps to Maps to [string.compareTo](https://docs.microsoft.com/en-us/dotnet/api/system.string.compareto)\
In addition, sets the String comparison to Invariant Culture Ignore Case.
returns 0 if the values are the same (ignoring case) and -1 if they are different.

**Parameters**\
_compareTo (string)_ - The string to compare

**Usage**
```csharp
string str1 = "Apples";
string str2 = "apples";
if (str1.CompareExt(str2) == 0)
{ 
    ...
}
```
***

## CompareFirstExt

**Description**\
Returns the first element alphabetically. If they are the same, returns an empty string.

**Parameters**\
_compareTo (string)_ - The string to compare

**Usage**
```csharp
string str1 = "Apples";
string str2 = "Bananas";
str1.CompareFirstExt(str2)
```
Returns Apples.

***

## CompareOrdinalExt

**Description**\
Maps to [string.CompareOrdinal](https://docs.microsoft.com/en-us/dotnet/api/system.string.compareordinal)\
Returns integer indicating which comes first in the sort order. If the compareTo value comes first, returns 1. If the compareToValue doesn't come first returns -1. If they are equal, returns 0.

There is also a version where you can pass in an index for each string and a length. For more information see Microsoft's documentation for string.CompareOrdinal.

**Parameters**\
_compareTo (string)_ - The string to compare

**Usage**
```csharp
string str1 = "Apples";
string str2 = "Bananas";
str1.CompareOrdinalExt(str2)
```
Returns -1.

***

## ConcatExt

**Description**\
Concatenate the specified text and n number of strings. Can be a list of strings or an array
Similar to [string.Concat](https://docs.microsoft.com/en-us/dotnet/api/system.string.concat).
Returns a concatenated string which includes the target and any additional strings.

**Parameters**\
_toAdd (params string[])_ - one or more strings

**Usage**
```csharp
string str1 = "fu";
string str2 = "bar";
string str3 = " star";
string str4 = str1.ConcatExt(str2, str3);
```
str4 equals fubar star.

***

## CopyExt [Deprecated]

**Description**\
Maps to string.Copy\
Deep copy.

**Parameters**\
_None_

**Usage**
```csharp
string str1 = "fubar";
string str2 = str1.CopyExt();
```
str2 equals fubar.

***

## FormatExt

**Description**\
Maps to [string.Format](https://docs.microsoft.com/en-us/dotnet/api/system.string.format)\
Checks that paramaters not null. If null, returns original value.

**Parameters**\
_values (params object[])_

**Usage**
```csharp
string str1 = "fu{0}{1}";
string str2 = "bar";
string str3 = " star";
string str4 = str1.FormatExt(str2, str3);
```
str4 equal fubar star.

***

## InternExt

**Description**\
Maps to [string.Intern](https://docs.microsoft.com/en-us/dotnet/api/system.string.intern)\
Returns the Intern

**Parameters**\
_None_

**Usage**
```csharp
string str1 = "test";
string str2 = str1.InternExt();
```
***

## IsInternExt

**Description**\
Maps to [string.IsInterned](https://docs.microsoft.com/en-us/dotnet/api/system.string.isinterned)\
Returns the Intern.

**Parameters**\
_None_

**Usage**
```csharp
string str1 = "test";
string str2 = str1.IsInternExt();
```
***

## JoinExt

**Description**\
Maps to [string.Join](https://docs.microsoft.com/en-us/dotnet/api/system.string.join)\
Returns the Intern.

**Parameters**\
_separator (string)_\
_value (string[])_

Overload:\
_startIndex (int)_\
_length (int)_\

**Usage**
```csharp
string str1 = "fu";
string str2 = "bar";
string separator = " ";
string newString = str1.JoinExt(separator, str2);
```
newString equals fu bar

***

## ReferenceEqualsExt

**Description**\
Maps to [string.ReferenceEquals](https://docs.microsoft.com/en-us/dotnet/api/system.object.referenceequals)\
Determines if two strings are the same instance.

**Parameters**\
_compareTo (string)_

**Usage**
```csharp
string str1 = "test";
string str2 = str1;
bool sameRef = str1.ReferenceEqualsExt(str2);
```
sameRef equals True.

***

## ToDateTimeExt

**Description**\
Maps to [Convert.ToDateTime](https://docs.microsoft.com/en-us/dotnet/api/system.convert.todatetime)\
Converts a string to a DateTime.

**Parameters**\
_None_

**Usage**
```csharp
string dateString = "01/01/2018";
DateTime date = dateString.ToDateTimeExt();
```
***

## FromBase64StringExt

**Description**\
Maps to [Convert.FromBase64StringExt](https://docs.microsoft.com/en-us/dotnet/api/system.convert.frombase64string)\
Converts a base64 string to a byte array.

**Parameters**\
_None_

**Usage**
```csharp
string str1 = "AAEPISo=";
byte[] bytes = Convert.FromBase64String(str1);
```
***

## FromBase64String2Ext

**Description**\
Converts a base64 string into a standard string using default encoding.

**Parameters**\
_None_

**Usage**
```csharp
string str1 = "AAEPISo=";
string b64String = str1.FromBase64String2Ext();
```
***

## ToTitleCaseExt

**Description**\
Maps to [TitleInfo.ToTitleCase](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.textinfo.totitlecase)\
Converts string to title cased string.

**Parameters**\
_None_

**Usage**
```csharp
string str1 = "AAEPISo=";
byte[] b64 = Convert.FromBase64String(str1);
string str1 = "fubar";
string str2 = str1.ToTitleCaseExt();
```
str2 equals Fubar.

***

## ReverseExt

**Description**\
Reverses a string

**Parameters**\
_None_

**Usage**
```csharp
string str1 = "fubar";
string str2 = str1.ReverseExt();
```
str2 equals rabuf.

***

## IsPalindromeExt

**Description**\
Returns a bool indicating if the text is a palindrome

**Parameters**\
_None_

**Usage**
```csharp
string str1 = "mom";
bool isPalindrome = str1.IsPalindromeExt();
```
isPalindrome equals True.

***

## WriteToConsoleExt

**Description**\
Maps to [Console.Write](https://docs.microsoft.com/en-us/dotnet/api/system.console.write)

**Parameters**\
_None_

**Usage**
```csharp
string str1 = "test";
str1.WriteToConsoleExt();
```
Will print **test** in the console.

***

## WriteLineToConsoleExt

**Description**\
Maps to [Console.WriteLine](https://docs.microsoft.com/en-us/dotnet/api/system.console.writeline)

**Parameters**\
_None_

**Usage**
```csharp
string str1 = "test";
str1.WriteLineToConsoleExt();
```
Will print **test** in the console.

***

## WriteToDebugExt

**Description**\
Maps to [Debug.Write](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.debug.write)

**Parameters**\
_None_

**Usage**
```csharp
string str1 = "test";
str1.WriteToDebugExt();
```
Will print **test** in the debug window.

***

## WriteIfToDebugExt

**Description**\
Maps to [Debug.WriteIf](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.debug.writeif)

**Parameters**\
_None_

**Usage**
```csharp
string str1 = "test";
str1.WriteIfToDebugExt();
```
Will write **test** to the trace listeners in the Listeners collection if a condition is true.

***

## WriteIfLineToDebugExt

**Description**\
Maps to [Debug.WriteLineIf](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.debug.writelineif)

**Parameters**\
_None_

**Usage**
```csharp
string str1 = "test";
str1.WriteIfLineToDebugExt();
```
Will write **test** to the trace listeners in the Listeners collection if a condition is true.

***

## GetBytesExt

**Description**\
Maps to [Encoding.GetBytes](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding.getbytes?System_Text_Encoding_GetBytes_System_String)

**Parameters**\
_None_

**Usage**
```csharp
string s = "test";
byte[] bytes = s.GetBytesExt();
```
***

## GetBytesUtf8Ext

**Description**\
Maps to [Encoding.UTF8.GetBytes](https://docs.microsoft.com/en-us/dotnet/api/system.text.utf8encoding.getbytes)

**Parameters**\
_None_

**Usage**
```csharp
string s = "test";
byte[] bytes = s.GetBytesUtf8Ext();
```
***

## GetBytesUtf7Ext [Deprecated]

**Description**\
Maps to [Encoding.UTF7.GetBytes](https://docs.microsoft.com/en-us/dotnet/api/system.text.utf7encoding.getbytes)

**Parameters**\
_None_

**Usage**
```csharp
string s = "test";
byte[] bytes = s.GetBytesUtf7Ext();
```
***

## GetBytesUtf32Ext

**Description**\
Maps to [Encoding.UTF32.GetBytes](https://docs.microsoft.com/en-us/dotnet/api/system.text.utf32encoding.getbytes)

**Parameters**\
_None_

**Usage**
```csharp
string s = "test";
byte[] bytes = s.GetBytesUtf32Ext();
```
***

## GetBytesUnicodeExt

**Description**\
Maps to [Encoding.Unicode.GetBytes](https://docs.microsoft.com/en-us/dotnet/api/system.text.unicodeencoding.getbytes)

**Parameters**\
_None_

**Usage**
```csharp
string s = "test";
byte[] bytes = s.GetBytesUnicodeExt();
```
***

## GetBytesASCIIExt

**Description**\
Maps to [Encoding.ASCII.GetBytes](https://docs.microsoft.com/en-us/dotnet/api/system.text.asciiencoding.getbytes)

**Parameters**\
_None_

**Usage**
```csharp
string s = "test";
byte[] bytes = s.GetBytesASCIIExt();
```
***

## GetBytesBigEndianUnicodeExt

**Description**\
Maps to [Encoding.BigEndianUnicode.GetBytes](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding.bigendianunicode)

**Parameters**\
_None_

**Usage**
```csharp
string s = "test";
byte[] bytes = s.GetBytesBigEndianUnicodeExt();
```
***

## UrlEncodeExt

**Description**\
Maps to [System.Web.HttpUtility.UrlEncode](https://docs.microsoft.com/en-us/dotnet/api/system.web.httputility.urlencode)\
Encodes a URL string.

**Parameters**\
_None_

**Usage**
```csharp
string s = "This & That";
string encodedString = s.UrlEncodeExt();
```
Result: **This+%26+That**

***

## UrlDecodeExt

**Description**\
Maps to [System.Web.HttpUtility.UrlDecode](https://docs.microsoft.com/en-us/dotnet/api/system.web.httputility.urldecode)\
Decodes a URL string.

**Parameters**\
_None_

**Usage**
```csharp
string s = "This+%26+That";
string decodedString = s.UrlDecodeExt();
```
Result: **This & That**

## HtmlEncodeExt

**Description**\
Maps to [System.Web.HttpUtility.htmlEncode](https://docs.microsoft.com/en-us/dotnet/api/system.web.httputility.htmlencode)\
Converts a string to an html encoded string.

**Parameters**\
_None_

**Usage**
```csharp
string s = "This & That";
string htmlString = s.HtmlEncodeExt();
```
Result: **This \&amp; That**

***

## HtmlDecodeExt

**Description**\
Maps to [System.Web.HttpUtility.Htmldecode](https://docs.microsoft.com/en-us/dotnet/api/system.web.httputility.htmldecode)\
Converts a string from an html encoded string.

**Parameters**\
_None_

**Usage**
```csharp
string s = "This &amp; That";
string decodedString = s.HtmlDecodeExt();
```
Result: **This & That**

***

## HtmlAttributeEncodeExt

**Description**\
Maps to [System.Web.HttpUtility.HtmlAttributeEncode](https://docs.microsoft.com/en-us/dotnet/api/system.web.httputility.htmlattributeencode)

**Parameters**\
_None_

**Usage**
```csharp
string s = "This & That";
string encodedAttrString = s.HtmlAttributeEncodeExt();
```
Result: **This \&amp; That**

***

## JavaScriptStringEncodeExt

**Description**\
Maps to [System.Web.HttpUtility.JavaScriptStringEncode](https://docs.microsoft.com/en-us/dotnet/api/system.web.httputility.javascriptstringencode)

**Parameters**\
_None_

**Usage**
```csharp
string s = "<script>function {};</script>";
string jsEncoded = s.JavaScriptStringEncodeExt();
```
Result: **\u003cscript\u003efunction {};\u003c/script\u003e**

***

## UrlEncodeToBytesExt

**Description**\
Maps to [System.Web.HttpUtility.UrlEncodeToBytes](https://docs.microsoft.com/en-us/dotnet/api/system.web.httputility.urlencodetobytes)

**Parameters**\
_e (Encoding)_ - Optional

**Usage**
```csharp
string s = "This & That";
byte[] bytes = s.UrlEncodeToBytesExt();
```
***

## UrlDecodeToBytesExt

**Description**\
Maps to [System.Web.HttpUtility.UrlDecodeToBytes](https://docs.microsoft.com/en-us/dotnet/api/system.web.httputility.urldecodetobytes)

**Parameters**\
_e (Encoding)_ - Optional

**Usage**
```csharp
string s = "This+%26+That";
byte[] bytes = s.UrlDecodeToBytesExt();
```
***

## CapitalizeExt

**Description**\
Capitalizes the first character in every sentence of a string. A sentence is defined by a string fragment that terminates in a period or a string with no periods. If the string is null or empty, returns the original string.

**Parameters**\
_None_

**Usage**
```csharp
string s = "this is a test string.";
string capitalized = s.CapitalizeExt();
```
capitalized equals "This is a test string."

```csharp
string s2 = "this is a test string. this is another test string.";
string capitalized2 = s2.CapitalizeExt();
```
capitalized2 equals "This is a test string. This is another test string."

***

## DuplicateExt

**Description**\
Duplicates the value of a string the specified number of times.\
String can be of any valid string value including a character, word, sentence, empty space, white space, or null.\
Useful for adding padding.

**Parameters**\
_length (int)_

**Usage**
```csharp
string s = "s";
string sDuplicated = s.DuplicateExt(5);
```
sDuplicated equals "sssss"

***

## CenterExt

**Description**\
Centers the string and adds leading and trailing characters.\
Optional char parameter specifies the fill in the beginning and the end.\
If the word is larger then the specified length, the original word is returned.

**Parameters**\
_length (int)_\
_fill (char)_ - Optional

**Usage**
```csharp
string test = "test";
string centered = test.CenterExt(14);
string centered2 = test.CenterExt(14, 'a');
```
centered equals "     test     "
centered2 equals "aaaaatestaaaaa"

***

## IsAlphaNumericExt

**Description**\
Returns true if all characters inside the string are either numbers or letters, otherwise returns false. All characters evaluated including blank spaces.

**Parameters**\
_None_

**Usage**
```csharp
string text = "abc123";
if (text.IsAlphaNumericExt())
{
    // Do Something...
}
```
***

## IsAlphaExt

**Description**\
Returns true if all characters inside the string are letters, otherwise returns false. All characters evaluated including blank spaces.

**Parameters**\
_None_

**Usage**
```csharp
string text = "abc";
if (text.IsAlphaExt())
{
    // Do Something...
}
```
***

## IsNumericExt

**Description**\
Returns true if all characters inside the string are numeric, otherwise returns false. All characters evaluated including blank spaces. A decimal number returns false since it contains a non-numeric character (period).

**Parameters**\
_None_

**Usage**
```csharp
string text = "123";
if (text.IsNumericExt())
{
    // Do Something...
}
```
***

## IsASCIIExt

**Description**\
Returns true if all characters in the string are within the ASCII number range (0-126), otherwise returns false.

**Parameters**\
_None_

**Usage**
```csharp
string text = "æ";
if (!text.IsASCIIExt())
{
    Console.WriteLine("Non-ASCII characters are not permitted.");
}
```
***

## IsLowerExt

**Description**\
Returns true if all characters in the string are letters and lower case, otherwise returns false. Null, empty string, and white space return false.

**Parameters**\
_None_

**Usage**
```csharp
text = "zzz";
if (text.IsLowerExt())
{
    Console.WriteLine("All characters are lowercase.");
}
```
***

## IsUpperExt

**Description**\
Returns true if all characters in the string are letters and upper case, otherwise returns false. Null, empty string, and white space return false.

**Parameters**\
_None_

**Usage**
```csharp
text = "AAA";
if (text.IsUpperExt())
{
    Console.WriteLine("All characters are uppercase.");
}
```
***

## IsMatchExt

**Description**\
Returns true if the string matches the regular expression pattern parameter, otherwise returns false.\
Maps to Regex.IsMatch

**Parameters**\
_pattern (string)_\
_options (RegexOptions)_ - Overload\
_matchTimeout (TimeSpan)_ - Overload

**Usage**
```csharp
string text = "Lorem ipsum dolor sit amet consectetur adipiscing elit";
string pattern = "^[a-zA-Z.\\s]+$";
if (text.IsMatchExt())
{
    Console.WriteLine("text matches pattern.");
}
```
***

## ToUriExt

**Description**\
Converts a string to a Uri.\
If the supplied string is not a valid uri, with throw a System.UriFormatException.

**Parameters**\
_None_

**Usage**
```csharp
string url = "https://www.example.com";
Uri uri = url.ToUriExt();
```
***

## ToHttpWebRequest

**Description**\
Creates an HttpWebRequest from the string.

**Parameters**\
_method (string)_ - Optional\
_contentType (string)_ - Optional\
_accept (string)_ - Optional\
_host (string)_ - Optional\
_timeout (int)_ - Optional\
_mediaType (string)_ - optional\
_userAgent (string)_ - optional\
_headers (Tuple<string,string>)_ - Optional

**Usage**
```csharp
string url = "https://www.example.com";
HttpWebRequest request = url.ToHttpWebRequest();
```
***

## ToBase64StringExt

**Description**\
Converts a standard string into a base64 encoded string.

**Parameters**\
_None_

**Usage**
```csharp
string text = "Lorem ipsum dolor amet";
string text64 = text.ToBase64StringExt();
```
***

## PrintExt

**Description**\
From MSDN: Writes a message followed by a line terminator to the trace listeners in the Listeners collection.\
Maps to [Debug.Print](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.debug.print)

**Parameters**\
_None_

**Usage**
```csharp
string text = "test";
text.PrintExt();
```
***

## TraceErrorExt

**Description**\
Writes an error message to the trace listener.\
Maps to [Trace.TraceError](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.trace.traceerror)

**Parameters**\
_None_

**Usage**
```csharp
string message = "An error occurred.";
message.TraceErrorExt();
```
***

## TraceWarningExt

**Description**\
Writes a warning message to the tace listener.\
Maps to [Trace.TraceWarning](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.trace.tracewarning)

**Parameters**\
_None_

**Usage**
```csharp
string message = "Warning!";
message.TraceWarningExt();
```
***

## TraceInformationExt

**Description**\
Write an information message to the trace listener.\
Maps to [Trace.TraceInformation](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.trace.traceinformation)

**Parameters**\
_None_

**Usage**
```csharp
string message = "File opened...";
message.TraceInformationExt();
```
***

## ToXmlExt

**Description**\
Returns a string as Xml from the extended string.\
Root name is optional. If not supplied to the method, the root element will be Root.\
Namespace is optional.

**Parameters**\
_root (string)_ Default value is "root"\
_ns (string)_ Default value is ""

**Usage**
```csharp
string text = "Some text to create XML.";
string root = "Name";
string nameSpace = "https://www.namespace.com";
string xmlString = text.ToXmlExt(root, nameSpace);
```
***

## ToXDocumentExt

**Description**\
Returns an XDocument from the extended string.\
Root name is optional. If not supplied to the method, the root element will be Root.\
Namespace is optional.

**Parameters**\
_root (string)_ Default value is "root"\
_ns (string)_ Default value is ""

**Usage**
```csharp
string text = "Some text to create XML.";
string root = "Name";
string nameSpace = "https://www.namespace.com";
XDocument xDocument = text.ToXDoumentExt(root, nameSpace);
```
***

## ShuffleExt

**Description**\
Rearranges the letters in a string. Letters are shuffled within word groupings, so if a string has 3 word groupings it will remain 3 word groupings.

**Parameters**\
_None_

**Usage**
```csharp
string text = "abcdefghijklmnop";
string shuffled = text.ShuffleExt();
```
***

## ScrubExt

**Description**\
Replaces text with a dummy character for storing sensitive data. \
Contains two optional parameters. \
The first parameter character is the char used to replace the text. If not provided, it will use an asterisk. \
The second parameter length is an int that specifies how many characters you want to replace. \
If left blank or a negative int is passed in will replace the entire string.

**Parameters**\
_length (int?)_

**Usage**
```csharp
string text = "P@ssw0rd#";
string scrubbed = text.ScrubExt(); // "*********";
string scrubbed2 = text.ScrubExt(length: 5); // "P@ss*****";
string scrubbed3 =  text.ScrubExt('#', 8); // "P########"; 
```
***

## TabExt

**Description**\
Tabs the extended string the number of times specified in the numTabs parameter.

**Parameters**\
_numOfTabs (int)_

**Usage**
```csharp
string text = "Lorem ipsum dolor amet.";
string tabbed = text.TabExt(5);
```
***

## LineBreakExt

**Description**\
Added the number of line breaks specified in the paramater below the extended string.

**Parameters**\
_numOfLines (int)_

**Usage**
```csharp
string text = "Lorem ipsum dolor amet.";
string tabbed = text.LineBreakExt(3);
```

## IsJsonExt (.NET 6+ only)

**Description**\
Returns true if the string is valid JSON, otherwise returns false.

**Parameters**\
_None_

**Usage**
```csharp
string text = "{\"name\": \"Bob\"}";
if (text.IsJsonExt())
{
    var person = JsonSerializer.Deserialize<Person>(text)!;
}
```