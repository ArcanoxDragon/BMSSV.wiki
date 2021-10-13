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
| Data Type | ```0x08``` | ```UInt32```                            |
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
