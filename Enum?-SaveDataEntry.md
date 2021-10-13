A SaveDataEntry whose value is not currently known. It may be an Enum definition or an Array consisting Enum or numerical values. The name is null-terminated and the Data Type is `7E C5 E3 B4 F4 3F 87 24`. This data type is known to appear in:

* common.bmssv
  * MINIMAP SaveDataGroup
    * MINIMAP:DoneMapTutos


| Name             | Length     | Data Type      |
|:---------------- |:----------:|:--------------:|
| Name             | ```0x??``` | ```String```   |
| Data Type        | ```0x08``` | ```UInt32```   |
| Count            | ```0x04``` | ```UInt32```   |
| Value            | ```0x??``` | ```UInt32[]``` |