A SaveDataEntry whose value contains a 4-byte Single (float32) value. The name is null-terminated and the Data Type is `51 8A D6 5E BA 59 74 93`.

| Name      | Length     | Data Type              |
|:--------- |:----------:|:----------------------:|
| Name      | ```0x??``` | ```String```           |
| Data Type | ```0x08``` | ```UInt64```           |
| Value     | ```0x04``` | ```Single (float32)``` |

<br />

## Sample Data
```
 Offset      00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F    Decoded Text
=================================================================================
 00000000    49 54 45 4D 5F 4D 41 58 5F 4C 49 46 45 00 51 8A    ITEM_MAX_LIFE.QŠ
 00000010    D6 5E BA 59 74 93 00 60 A2 44                      Ö^ºYt“.`¢D
```