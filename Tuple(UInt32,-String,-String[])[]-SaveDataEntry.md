A SaveDataEntry whose value contains a Tuple array consisting of Tuples with three value types: UInt32, String, and String[]. The name is null-terminated and the Data Type is `4D E6 1C A4 71 BE DC D2`. This data type is known to appear in:

* common.bmssv
  * MISSION_LOG SaveDataGroup
    * MISSION_LOG:EventsList
    * MISSION_LOG:TutosList
* pkprfl.bmssv
  * MISSION_LOG SaveDataGroup
    * MISSION_LOG:EventsList
    * MISSION_LOG:TutosList


| Name      | Length     | Data Type                               |
|:--------- |:----------:|:---------------------------------------:|
| Name      | ```0x??``` | ```String```                            |
| Data Type | ```0x08``` | ```UInt64```                            |
| Count     | ```0x04``` | ```UInt32```                            |
| Value     | ```0x??``` | ```Tuple<UInt32, String, String[]>[]``` |

### Tuple<UInt32, String, String[]>
| Name             | Length     | Data Type      |
|:---------------- |:----------:|:--------------:|
| Count            | ```0x04``` | ```UInt32```   |
| Tuple Value 1 ID | ```0x08``` | ```UInt32```   |
| Tuple Value 1    | ```0x04``` | ```UInt32```   |
| Tuple Value 2 ID | ```0x08``` | ```UInt32```   |
| Tuple Value 2    | ```0x??``` | ```String```   |
| Tuple Value 3 ID | ```0x08``` | ```UInt32```   |
| Tuple Value 3    | ```0x??``` | ```Byte[]```   |

### Tuple Value 3
| Name  | Length     | Data Type      |
|:----- |:----------:|:--------------:|
| Count | ```0x04``` | ```UInt32```   |
| Value | ```0x??``` | ```String[]``` |

<br />

## Sample Data
```
 Offset      00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F    Decoded Text
=================================================================================
 00000000    4D 49 53 53 49 4F 4E 5F 4C 4F 47 3A 45 76 65 6E    MISSION_LOG:Even
 00000010    74 73 4C 69 73 74 00 4D E6 1C A4 71 BE DC D2 01    tsList.Mæ.¤q¾ÜÒ.
 00000020    00 00 00 03 00 00 00 72 CF CC 42 4A 22 84 98 01    .......rÏÌBJ"„˜.
 00000030    00 00 00 31 D9 0A 80 FF 58 3F C1 23 4D 4C 4F 47    ...1Ù.€ÿX?Á#MLOG
 00000040    5F 41 44 41 4D 5F 43 41 56 45 00 8E F5 1A 47 A8    _ADAM_CAVE.Žõ.G¨
 00000050    CC A2 55 0A 00 00 00 23 44 49 41 47 5F 41 44 41    Ì¢U....#DIAG_ADA
 00000060    4D 5F 43 41 56 45 5F 31 5F 50 41 47 45 5F 31 00    M_CAVE_1_PAGE_1.
 00000070    23 44 49 41 47 5F 41 44 41 4D 5F 43 41 56 45 5F    #DIAG_ADAM_CAVE_
 00000080    31 5F 50 41 47 45 5F 32 00 23 44 49 41 47 5F 41    1_PAGE_2.#DIAG_A
 00000090    44 41 4D 5F 43 41 56 45 5F 31 5F 50 41 47 45 5F    DAM_CAVE_1_PAGE_
 000000A0    33 00 23 44 49 41 47 5F 41 44 41 4D 5F 43 41 56    3.#DIAG_ADAM_CAV
 000000B0    45 5F 31 5F 50 41 47 45 5F 34 00 23 44 49 41 47    E_1_PAGE_4.#DIAG
 000000C0    5F 41 44 41 4D 5F 43 41 56 45 5F 31 5F 50 41 47    _ADAM_CAVE_1_PAG
 000000D0    45 5F 35 00 23 44 49 41 47 5F 41 44 41 4D 5F 43    E_5.#DIAG_ADAM_C
 000000E0    41 56 45 5F 31 5F 50 41 47 45 5F 35 5F 42 00 23    AVE_1_PAGE_5_B.#
 000000F0    44 49 41 47 5F 41 44 41 4D 5F 43 41 56 45 5F 31    DIAG_ADAM_CAVE_1
 00000100    5F 50 41 47 45 5F 36 00 23 44 49 41 47 5F 41 44    _PAGE_6.#DIAG_AD
 00000110    41 4D 5F 43 41 56 45 5F 31 5F 50 41 47 45 5F 36    AM_CAVE_1_PAGE_6
 00000120    5F 42 00 23 44 49 41 47 5F 41 44 41 4D 5F 43 41    _B.#DIAG_ADAM_CA
 00000130    56 45 5F 31 5F 50 41 47 45 5F 36 5F 43 00 23 44    VE_1_PAGE_6_C.#D
 00000140    49 41 47 5F 41 44 41 4D 5F 43 41 56 45 5F 31 5F    IAG_ADAM_CAVE_1_
 00000150    50 41 47 45 5F 37 00                               PAGE_7.
```