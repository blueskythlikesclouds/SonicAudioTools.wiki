Audio container used in ADX2.
# Format
Everything is in little endian byte order.
## Header
```CSharp
char signature[4] = "AFS2";
byte afs2Type = 0x1;
byte offsetFieldSize;
byte idFieldSize = 0x2;
byte reserved1 = 0x0;
uint alignment = 0x20;
uint entryCount;
```
### byte afs2Type
Type of AFS2 Archive. 1 means ID archive, other types are unknown and probably never used.
### byte offsetFieldSize
Size of offset value of an entry. 
* 2 if **fileSize** < 0xFFFF
* 4 if **fileSize** < 0xFFFFFFFF
* 8 if **fileSize** < 0xFFFFFFFFFFFFFFFF
### byte idFieldSize
Size of id value of an entry. 2 is always used.
### uint alignment
Value used to align the offsets of entries. 0x20 is always used.
### uint entryCount
Total count of entries. Usually less than 0xFFFF
## Body
```CSharp
unsigned var ids[entryCount];
unsigned var offsets[entryCount];
unsigned var fileSize;
byte data[]
```
### unsigned var ids[]
Ids of entries in a row. Size of value depends on **idFieldSize**, but it's mostly 2.
### unsigned var offsets[]
Offsets of entries in a row. Offset is raw, so you must align the number to **alignment** to get the true value. Size of value depends on **offsetFieldSize**
### unsigned var fileSize
Size of AFS2 archive. Size of value depends on **offsetFieldSize**
### byte data[]
Entry data in a row.