## IsNullOrWhiteSpaceExt

### Description
Maps to string.IsNullOrWhiteSpace
returns true if string null or white space, false otherwise.

### Parameters
_None_

### Usage
`string someString = "this is a string";`\
`if (someString.IsNullOrWhiteSpaceExt()) { // do something }`

***

## IsNullOrEmptyExt

### Description
maps to string.IsNullOrEmpty
returns true if string null or white space, false otherwise.

### Parameters
_None_

### Usage
`string someString = "this is a string";`\
`if (someString.IsNullOrEmptyExt()) { // do something }`

***

## CompareExt

### Description
maps to Maps to string.compareTo, sets the String comparison to Invariant Culture Ignore Case.
returns 0 if the values are the same (ignoring case) and -1 if they are different.

### Parameters
_compareTo (string)_ - The string to compare

### Usage
`string str1 = "Apples";`\
`string str2 = "apples";`\
`if (str1.CompareExt(str2) == 0) { ... }`

***

## CompareFirstExt

### Description
Returns the first element alphabetically. Of they are the same, returns an empty string.

### Parameters
_compareTo (string)_ - The string to compare

### Usage
`string str1 = "Apples";`\
`string str2 = "Bananas";`\
`str1.CompareFirstExt(str2)`\
Returns Apples.