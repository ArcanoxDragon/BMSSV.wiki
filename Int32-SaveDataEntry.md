A SaveDataEntry whose value is a 4-byte Int32 value. The name is null-terminated and the Data Type is `1D 4F 06 0F 13 3F 1E 29`.

| Name      | Length     | Data Type    |
|:--------- |:----------:|:------------:|
| Name      | ```0x??``` | ```String``` |
| Data Type | ```0x08``` | ```UInt64``` |
| Value     | ```0x04``` | ```Int32```  |

<br />

## Sample Data
```
 Offset      00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F    Decoded Text
=================================================================================
 00000000    43 6F 6D 70 6C 65 74 69 6F 6E 00 1D 4F 06 0F 13    Completion..O...
 00000010    3F 1E 29 64 00 00 00                               ?.)d...
```