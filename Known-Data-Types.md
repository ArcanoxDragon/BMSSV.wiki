## Data Types
Listed below are the currently identified data types:

| Data Type         | Byte Value                    |
|:----------------- |:----------------------------- |
| [SaveDataGroup](https://github.com/KhaosVoid/BMSSV/wiki/Format-Overview#savedatagroup-format) | ```BD 14 06 45 6F 93 A3 F7``` |
| [SaveDataContainer](https://github.com/KhaosVoid/BMSSV/wiki/Format-Overview#savedatacontainer-format) | ```ED 21 C6 2C 3C 8D 27 D7``` |
| [String[]](https://github.com/KhaosVoid/BMSSV/wiki/String%5B%5D-SaveDataEntry) | ```25 E0 94 78 B1 D2 6A CF``` |
| [String](https://github.com/KhaosVoid/BMSSV/wiki/String-SaveDataEntry) | ```E0 D4 E7 13 F7 81 97 79``` |
| [String](https://github.com/KhaosVoid/BMSSV/wiki/String-SaveDataEntry) | ```F6 EA 0D BA 9B F7 34 BF``` |
| [Single (float32)](https://github.com/KhaosVoid/BMSSV/wiki/Single-(float32)-SaveDataEntry) | ```51 8A D6 5E BA 59 74 93``` |
| [UInt32 or Int32?](https://github.com/KhaosVoid/BMSSV/wiki/UInt32-or-Int32%3F-SaveDataEntry) | ```D6 AC 6C D7 94 D8 7C B9``` |
| [UInt32 or Int32?](https://github.com/KhaosVoid/BMSSV/wiki/UInt32-or-Int32%3F-SaveDataEntry) | ```1D 4F 06 0F 13 3F 1E 29``` |
| [Boolean](https://github.com/KhaosVoid/BMSSV/wiki/Boolean-SaveDataEntry) | ```2B 1A 8B 33 DE 7B 0C 6A``` |
| [Tuple<UInt32, String, String[]>[]](https://github.com/KhaosVoid/BMSSV/wiki/Tuple(UInt32,-String,-String%5B%5D)%5B%5D-SaveDataEntry) | ```4D E6 1C A4 71 BE DC D2``` |
| [Dictionary<String, Tuple<String, Point>[]>](https://github.com/KhaosVoid/BMSSV/wiki/Dictionary(String,-Tuple(String,-Point%3F)%5B%5D)-SaveDataEntry) | ```F0 58 F8 69 AB 5A 36 F9``` |
| [Tuple<Point, Point>](https://github.com/KhaosVoid/BMSSV/wiki/Tuple(Point,-Point)-SaveDataEntry) | ```BD AA 54 36 5A E5 50 F4``` |
| [Enum?](https://github.com/KhaosVoid/BMSSV/wiki/Enum%3F-SaveDataEntry) | ```7E C5 E3 B4 F4 3F 87 24``` |
| [KeyValuePair<String, KeyValuePair<String, Boolean>>](https://github.com/KhaosVoid/BMSSV/wiki/KeyValuePair(String,-KeyValuePair(String,-Boolean))-SaveDataEntry) | ```F6 EA 0D BA 9B F7 34 BF``` |

<br />

## Tuple Value IDs
Listed below are the currently identified "Tuple Value IDs" that are found within the value array for a Tuple:

| Name                                  | Byte Value                    |
|:------------------------------------- |:-----------------------------:|
| MISSION_LOG -> Tuple Value 1          | ```72 CF CC 42 4A 22 84 98``` |
| MISSION_LOG -> Tuple Value 2          | ```31 D9 0A 80 FF 58 3F C1``` |
| MISSION_LOG -> Tuple Value 3          | ```8E F5 1A 47 A8 CC A2 55``` |
| MINIMAP:GlobalIcons -> Tuple Value 1  | ```E9 26 F0 1F 5C 40 70 D0``` |
| MINIMAP:GlobalIcons -> Tuple Value 2  | ```9A 71 4C 5B DF E4 E5 0F``` |
| MINIMAP:AreaBox[???] -> Tuple Value 1 | ```12 96 85 4B 5C 53 0F AF``` |
| MINIMAP:AreaBox[???] -> Tuple Value 2 | ```D4 A5 EC 5A 59 3A E2 4D``` |