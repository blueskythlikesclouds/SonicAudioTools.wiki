Main data table format of CRI. Contains values with various rows using set of fields, like a Data Table.
# Format
All data is in big endian byte order, and all offsets are non-absolute, which means that you need to add 8 to them to get the true value.
## Data Types
This format contains some special data types. They will be used in structures, so don't forget about these.
## string
```CSharp
uint stringOffset;
```
### stringOffset
* Offset to null-terminated string. 
* Value is related to `stringPoolOffset` (see Header), so sum those two values to get the true value.
* If string value equals `<NULL>` (or simply if `stringOffset` is 0), that means it is a null empty string. In ADX2, in files like ACB, `<NULL>` doesn't exist anymore so it points to table name instead. Take this in mind while reading `tableName` in header, since table name is the first string in the string pool.
## byteData
```CSharp
uint dataOffset;
uint dataSize;
```
### dataOffset
* Offset of byte data. 
* It is related to `dataPoolOffset` (see Header), so sum those two values to get the true value.
* If this is set to 0, the data doesn't exist and it's set to null **IF** the size is also set to zero.
### dataSize
* Size of byte data.
* In some ACB files, data containing UTF table bytes have offset not set to zero but have size set to zero instead. Go to `dataOffset + 8` and read an uint (and add 8 to value) to get the size.
## Header
```CSharp
char signature[4] = "@UTF";
uint tableSize;
byte reserved1;
byte encodeType;
ushort rowsOffset;
uint dataPoolOffset;
uint stringPoolOffset;
string tableName;
ushort fieldCount;
ushort rowSize;
uint rowCount;
```
### tableSize
* Size of table. 
* It starts from offset 8, so add 8 to value to get the true value.
### encodeType
* Encoding for strings in table.
    * 0: Shift-JIS
    * 1: UTF-8
### rowsOffset
* Offset to the start of rows.
### dataPoolOffset
* Offset to data pool where the data of all `byteData` is stored.
* Each data is aligned to a certain alignment value from the start of data. They may vary:
    * CSB/CPK/AAX/USM: 8
    * ACB/ACF: 32
### stringPoolOffset
* Offset to string pool where strings are stored. 
* All of the strings are null-terminated. 
* They are encoded using the type specified in `encodeType`
* It either starts with `<NULL>` or table name. `<NULL>` isn't used anymore in ACB/ACF.
### tableName
* Name of table. 
* If this is 0, it doesn't mean it's null, since table name can be the first string in the pool.
### fieldCount
* Count of fields.
### rowSize
* Size of a row.
### rowCount
* Count of rows.
## Body
Fields and rows. Each of them come after each other, no alignment is applied here.
## Fields
After header, read fields for `fieldCount` times.
```CSharp
byte flags;
if (flags & hasName)
    string name;
if (flags & hasConstantValue)
    var constantValue;
```
### flags
* Defines bit flags for field.
* First nybble has general field flags:
    * 0x10: `hasName`
        * Determines whether field has a name. This flag is applied to every field I've ever seen.
    * 0x20: `hasConstantValue`
        * Determines whether field has a constant value applied to every row. Value changes depending on field's data type.
    * 0x40: `hasRowValue`
        * Determines whether rows have their own value for this field.
* In some rare cases, a field may have `hasConstantValue` and `hasRowValue` at the same time (for example CPK files.) In that case, read the constant value as usual, but just ignore it and use row's own value.
* Second nybble determines the data type for this field.
    * 0x00: `unsigned byte`
    * 0x01: `signed byte`
    * 0x02: `unsigned short`
    * 0x03: `signed short`
    * 0x04: `unsigned int`
    * 0x05: `signed int`
    * 0x06: `unsigned long`
    * 0x07: `signed long`
    * 0x08: `float`
    * 0x09: `double`
    * 0x0A: `string`(the one in Data Types)
    * 0x0B: `byteData` (the one in Data Types)
### name
* Name of field.
### constantValue
* Constant value of field. Value's type is defined from flags. This doesn't exist at all if `hasConstantValue` is not applied.
## Rows
Rows, containing data using the fields. Go to `rowsOffset` and read the rows for `rowCount` times.
```CSharp
{
    if (fieldThisTurn.flags & hasRowValue)
        var value;
    else if (fieldThisTurn.flags & hasConstantValue)
        var value = fieldThisTurn.constantValue;
} values[fieldCount];
```
* Rows contain values using every field in an order. That way, there's no proper structure for a row, since it's always various.
* To read them, you have to iterate through every field and read row's values using field's data type. 
* There are some cases you need to have in mind:
    * You can read only if field has `hasRowValue` flag.
    * If field has `hasConstantValue` flag, row will use field's constant value.
    * It doesn't have `hasRowValue` nor `hasConstantValue`? Then row's value for this field will be null.
## Decryption
There are some cases UTF tables are encrypted, like CPK files. Luckily, UTF tables use a pretty simple encryption algorithm.
* You have two variables in hand, XOR value and multiplier.
* Each byte is XORed using the XOR value, and every time that's done, the XOR value is multiplied with the multiplier value.
* In pseudocode:
```CSharp
void mask(byte *input, byte *output, long length, uint xorValue, uint xorMultiplier)
{
    while (length--)
    {
        *(output++) = (byte)(*(input++) ^ xorValue);
        xorValue *= xorMultiplier;
    }
}
```
* Both encryption and decryption can be done using the same method.
## Finding Decryption Keys
* Loop through encrypted signature and try every XOR and multiplier value until you get the letters "@UTF"
* In pseudocode:
```CSharp
void findKeys(byte *encryptedSignature, byte *xorValue, byte *xorMultiplier)
{
    for (int xor = 0; xor < 256; xor++)
    {
        if ((encryptedSignature[0] ^ xor) == '@')
        {
            for (int mul = 0; mul < 256; mul++)
            {
                if (((encryptedSignature[1] ^ (byte)(xor * mul)) == 'U') &&
                    ((encryptedSignature[2] ^ (byte)(xor * mul * mul)) == 'T') &&
                    ((encryptedSignature[3] ^ (byte)(xor * mul * mul * mul)) == 'F'))
                {
                     xorValue = (byte)xor;
                     xorMultiplier = (byte)mul;
                     return;
                }
            }
        }
    }
}
```