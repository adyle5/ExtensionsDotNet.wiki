## ComputeHash256Ext

**Description**\
Computes the SHA256 hash value for the string.

**Parameters**\
_None_

**Usage**
```csharp
string x = "test";
byte[] hash = x.ComputeHash256Ext();
```
***

## ComputeHash512Ext

**Description**\
Computes the SHA512 hash value for the string.

**Parameters**\
_None_

**Usage**
```csharp
string x = "test";
byte[] hash = x.ComputeHash512Ext();
```
***

## ComputeHash512Ext

**Description**\
Computes the MD5 hash value for the string.

**Parameters**\
_None_

**Usage**
```csharp
string x = "test";
byte[] hash = x.ComputeHashMD5Ext();
```
***

## GenerateRandomBytesExt

**Description**\
Fills the extended byte array with cryptographically strong random bytes.\
Bytes filled can be zero.

**Parameters**\
_None_

**Usage**
```csharp
byte[] bytes = new byte[64];
byte[] randomBytes = bytes.GenerateRandomBytesExt();
```
***

## GenerateRandomNonZeroBytesExt

**Description**\
Fills the extended byte array with cryptographically strong random bytes.\
Bytes will be non-zero.

**Parameters**\
_None_

**Usage**
```csharp
byte[] bytes = new byte[64];
byte[] randomBytes = bytes.GenerateRandomNonZeroBytesExt();
```