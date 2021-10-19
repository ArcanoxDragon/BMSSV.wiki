A Property whose value contains an array of MapTutorialTypes enum values. The key is null-terminated and the Data Type is `7E C5 E3 B4 F4 3F 87 24`. This Data Type is known to appear in:

* common.bmssv
  * MINIMAP SaveDataGroup
    * MINIMAP:DoneMapTutos


| Name      | Length     | Data Type                |
|:--------- |:----------:|:------------------------:|
| Key       | ```0x??``` | ```String```             |
| Data Type | ```0x08``` | ```UInt64```             |
| Count     | ```0x04``` | ```UInt32```             |
| Value     | ```0x??``` | ```MapTutorialTypes[]``` |

<br />

### MapTutorialTypes Enum
| Name  | Value |
|:----- |:-----:|
| Type0 | 0     |
| Type1 | 1     |
| Type2 | 2     |

<br />

## Sample Data
```
 Offset      00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F    Decoded Text
=================================================================================
 00000000    4D 49 4E 49 4D 41 50 3A 44 6F 6E 65 4D 61 70 54    MINIMAP:DoneMapT
 00000010    75 74 6F 73 00 7E C5 E3 B4 F4 3F 87 24 03 00 00    utos.~Åã´ô?‡$...
 00000020    00 00 00 00 00 01 00 00 00 02 00 00 00             .............
```