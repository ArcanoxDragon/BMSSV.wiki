A SaveDataEntry whose value contains a null-terminated string. The name is null-terminated and the Data Type is `E0 D4 E7 13 F7 81 97 79`.

| Name      | Length     | Data Type    |
|:--------- |:----------:|:------------:|
| Name      | ```0x??``` | ```String``` |
| Data Type | ```0x08``` | ```UInt32``` |
| Value     | ```0x??``` | ```String``` |

<br />

## Sample Data
```
 Offset      00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F    Decoded Text
=================================================================================
 00000000    44 65 73 63 72 69 70 74 69 6F 6E 00 E0 D4 E7 13    Description.àÔç.
 00000010    F7 81 97 79 5B 21 3A 23 47 55 49 5F 4D 49 53 43    ÷.—y[!:#GUI_MISC
 00000020    30 30 33 5D 20 2F 20 31 30 3A 31 38 3A 35 37 20    003] / 10:18:57 
 00000030    2F 20 20 20 30 25 20                               /   0% 
```