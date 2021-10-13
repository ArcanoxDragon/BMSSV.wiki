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
| Data Type        | ```0x08``` | ```UInt32``` |
| Count            | ```0x04``` | ```UInt32``` |
| Tuple Value 1 ID | ```0x08``` | ```UInt32``` |
| Tuple Value 1    | ```0x08``` | ```Point```  |
| Tuple Value 2 ID | ```0x08``` | ```UInt32``` |
| Tuple Value 2    | ```0x08``` | ```Point```  |

### Point
| Name | Length     | Data Type    |
|:---- |:----------:|:------------:|
| X    | ```0x04``` | ```UInt32``` |
| Y    | ```0x04``` | ```UInt32``` |