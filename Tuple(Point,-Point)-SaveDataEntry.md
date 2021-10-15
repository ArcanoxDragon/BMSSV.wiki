A SaveDataEntry whose value is a Tuple consisting of two value types: Point and Point. The name is null-terminated and the Data Type is `BD AA 54 36 5A E5 50 F4`. This data type is known to appear in:

* common.bmssv
  * MINIMAP SaveDataGroup
    * MINIMAP:AreaBox[s010_cave]
    * MINIMAP:AreaBox[s020_magma]
    * MINIMAP:AreaBox[s030_baselab]
    * MINIMAP:AreaBox[s040_aqua]
    * MINIMAP:AreaBox[s050_forest]
    * MINIMAP:AreaBox[s060_quarantine]
    * MINIMAP:AreaBox[s070_basesanc]
    * MINIMAP:AreaBox[s080_shipyard]
    * MINIMAP:AreaBox[s090_skybase]


| Name             | Length     | Data Type    |
|:---------------- |:----------:|:------------:|
| Name             | ```0x??``` | ```String``` |
| Data Type        | ```0x08``` | ```UInt64``` |
| Count            | ```0x04``` | ```UInt32``` |
| Tuple Value 1 ID | ```0x08``` | ```UInt64``` |
| Tuple Value 1    | ```0x08``` | ```Point```  |
| Tuple Value 2 ID | ```0x08``` | ```UInt64``` |
| Tuple Value 2    | ```0x08``` | ```Point```  |

### Point
| Name | Length     | Data Type              |
|:---- |:----------:|:----------------------:|
| X    | ```0x04``` | ```Single (float32)``` |
| Y    | ```0x04``` | ```Single (float32)``` |

<br />

## Sample Data
```
 Offset      00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F    Decoded Text
=================================================================================
 00000000    4D 49 4E 49 4D 41 50 3A 41 72 65 61 42 6F 78 5B    MINIMAP:AreaBox[
 00000010    73 30 31 30 5F 63 61 76 65 5D 00 BD AA 54 36 5A    s010_cave].½ªT6Z
 00000020    E5 50 F4 02 00 00 00 12 96 85 4B 5C 53 0F AF 00    åPô.....–…K\S.¯.
 00000030    68 D8 C6 00 B0 1A C6 D4 A5 EC 5A 59 3A E2 4D 00    hØÆ.°.ÆÔ¥ìZY:âM.
 00000040    A4 03 47 00 E0 2B 46                               ¤.G.à+F
```