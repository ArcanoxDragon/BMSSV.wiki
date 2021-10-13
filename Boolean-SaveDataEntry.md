A SaveDataEntry whose value contains a single byte that represents a boolean value. The name is null-terminated and the Data Type is `2B 1A 8B 33 DE 7B 0C 6A`.

| Name      | Length     | Data Type     |
|:--------- |:----------:|:-------------:|
| Name      | ```0x??``` | ```String```  |
| Data Type | ```0x08``` | ```UInt64```  |
| Value     | ```0x01``` | ```Boolean``` |

<br />

## Sample Data
```
 Offset      00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F    Decoded Text
=================================================================================
 00000000    54 65 6C 65 70 6F 72 74 57 6F 72 6C 64 55 6E 6C    TeleportWorldUnl
 00000010    6F 63 6B 65 64 00 2B 1A 8B 33 DE 7B 0C 6A 01       ocked.+.‹3Þ{.j.
```