A SaveDataEntry whose value contains a null-terminated string. The name is null-terminated and there appear to be at least two Data Types for this entry. One is `E0 D4 E7 13 F7 81 97 79` while the other is `F6 EA 0D BA 9B F7 34 BF`.

| Name      | Length     | Data Type    |
|:--------- |:----------:|:------------:|
| Name      | ```0x??``` | ```String``` |
| Data Type | ```0x08``` | ```UInt64``` |
| Value     | ```0x??``` | ```String``` |

<br />

## Sample Data (`E0 D4 E7 13 F7 81 97 79`)
```
 Offset      00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F    Decoded Text
=================================================================================
 00000000    44 65 73 63 72 69 70 74 69 6F 6E 00 E0 D4 E7 13    Description.àÔç.
 00000010    F7 81 97 79 5B 21 3A 23 47 55 49 5F 4D 49 53 43    ÷.—y[!:#GUI_MISC
 00000020    30 30 33 5D 20 2F 20 31 30 3A 31 38 3A 35 37 20    003] / 10:18:57 
 00000030    2F 20 20 20 30 25 20                               /   0% 
```

## Sample Data (`F6 EA 0D BA 9B F7 34 BF`)
```
 Offset      00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F    Decoded Text
=================================================================================
 00000000    41 44 41 4D 44 49 41 4C 4F 47 55 45 00 F6 EA 0D    ADAMDIALOGUE.öê.
 00000010    BA 9B F7 34 BF 44 49 41 47 5F 41 44 41 4D 5F 53    º›÷4¿DIAG_ADAM_S
 00000020    48 49 50 5F 32 00                                  HIP_2.
```