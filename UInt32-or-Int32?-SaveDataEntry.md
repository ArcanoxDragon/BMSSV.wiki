A SaveDataEntry whose value contains a 4-byte UInt32 or Int32 value. The name is null-terminated, however it isn't currently known which data type belongs to the respective value. The data type is either `D6 AC 6C D7 94 D8 7C B9` or `1D 4F 06 0F 13 3F 1E 29`.

| Name      | Length     | Data Type              |
|:--------- |:----------:|:----------------------:|
| Name      | ```0x??``` | ```String```           |
| Data Type | ```0x08``` | ```UInt64```           |
| Value     | ```0x04``` | ```UInt32 or Int32?``` |

<br />

## Sample Data (`D6 AC 6C D7 94 D8 7C B9`)
```
 Offset      00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F    Decoded Text
=================================================================================
 00000000    43 75 74 53 63 65 6E 65 50 6C 61 79 65 64 5B 63    CutScenePlayed[c
 00000010    75 74 73 63 65 6E 65 73 2F 30 30 30 31 67 61 6D    utscenes/0001gam
 00000020    65 69 6E 74 72 6F 5F 73 70 61 63 65 2F 30 30 30    eintro_space/000
 00000030    31 67 61 6D 65 69 6E 74 72 6F 5F 73 70 61 63 65    1gameintro_space
 00000040    2E 62 6D 73 63 75 5D 00 D6 AC 6C D7 94 D8 7C B9    .bmscu].Ö¬l×”Ø|¹
 00000050    01 00 00 00                                        ....
```

## Sample Data (`1D 4F 06 0F 13 3F 1E 29`)
```
 Offset      00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F    Decoded Text
=================================================================================
 00000000    43 6F 6D 70 6C 65 74 69 6F 6E 00 1D 4F 06 0F 13    Completion..O...
 00000010    3F 1E 29 64 00 00 00                               ?.)d...
```