A SaveDataEntry whose value contains a Dictionary whose key is a string and value is a Tuple array of Strings and Points. The name is null-terminated and the Data Type is `F0 58 F8 69 AB 5A 36 F9`. This data type is known to appear in:

* common.bmssv
  * MINIMAP SaveDataGroup
    * MINIMAP:GlobalIcons

| Name      | Length     | Data Type                                            |
|:--------- |:----------:|:---------------------------------------------------- |
| Name      | ```0x??``` | ```String```                                         |
| Data Type | ```0x08``` | ```UInt32```                                         |
| Count     | ```0x04``` | ```UInt32```                                         |
| Value     | ```0x??``` | ```KeyValuePair<String, Tuple<String, Point>[]>[]``` |

### KeyValuePair<String, Tuple<String, Point>[]>
| Name  | Length     | Data Type                    |
|:----- |:----------:|:---------------------------- |
| Key   | ```0x??``` | ```String```                 |
| Value | ```0x??``` | ```Tuple<String, Point>[]``` |


### Tuple<String, Point>[]
| Name  | Length     | Data Type    |
|:----- |:----------:|:------------:|
| Count | ```0x04``` | ```UInt32``` |
| Value | ```0x??``` | ```Byte[]``` |

### Tuple<String, Point>
| Name             | Length     | Data Type    |
|:---------------- |:----------:|:------------:|
| Count            | ```0x04``` | ```UInt32``` |
| Tuple Value 1 ID | ```0x08``` | ```UInt32``` |
| Tuple Value 1    | ```0x??``` | ```String``` |
| Tuple Value 2 ID | ```0x08``` | ```UInt32``` |
| Tuple Value 2    | ```0x08``` | ```Point```  |

### Point
| Name | Length     | Data Type    |
|:---- |:----------:|:------------:|
| X    | ```0x04``` | ```UInt32``` |
| Y    | ```0x04``` | ```UInt32``` |