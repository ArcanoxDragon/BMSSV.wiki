A SaveDataEntry whose value contains a null-terminated string array. The values can be iterated through based on the Count value. The name is null-terminated and the Data Type is `25 E0 94 78 B1 D2 6A CF`.

| Name      | Length     | Data Type      |
|:--------- |:----------:|:--------------:|
| Name      | ```0x??``` | ```String```   |
| Data Type | ```0x08``` | ```UInt32```   |
| Count     | ```0x04``` | ```UInt32```   |
| Value     | ```0x??``` | ```String[]``` |

<br />

## Sample Data
```
 Offset      00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F    Decoded Text
=================================================================================
 00000000    4D 49 4E 49 4D 41 50 3A 49 63 6F 6E 4C 61 62 65    MINIMAP:IconLabe
 00000010    6C 73 48 69 64 64 65 6E 00 25 E0 94 78 B1 D2 6A    lsHidden.%à”x±Òj
 00000020    CF 02 00 00 00 4D 61 67 6E 65 74 53 75 72 66 61    Ï....MagnetSurfa
 00000030    63 65 00 50 72 6F 70 48 79 70 65 72 42 65 61 6D    ce.PropHyperBeam
 00000040    00                                                 .
```

