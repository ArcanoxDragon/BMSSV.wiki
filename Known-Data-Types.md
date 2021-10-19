## Data Types
Listed below are the currently identified data types:

| Data Type         | Byte Value                    |
|:----------------- |:----------------------------- |
| [Section](https://github.com/KhaosVoid/BMSSV/wiki/Format-Overview#section-format) | ```BD 14 06 45 6F 93 A3 F7``` |
| [PropertyDictionary](https://github.com/KhaosVoid/BMSSV/wiki/Format-Overview#propertydictionary-format) | ```ED 21 C6 2C 3C 8D 27 D7``` |
| [MissionLogEntries[]](https://github.com/KhaosVoid/BMSSV/wiki/MissionLogEntries%5B%5D-Property) | ```4D E6 1C A4 71 BE DC D2``` |
| [GlobalMapIcons[]](https://github.com/KhaosVoid/BMSSV/wiki/GlobalMapIcons%5B%5D-Property) | ```F0 58 F8 69 AB 5A 36 F9``` |
| [AreaBox](https://github.com/KhaosVoid/BMSSV/wiki/AreaBox-Property) | ```BD AA 54 36 5A E5 50 F4``` |
| [String[]](https://github.com/KhaosVoid/BMSSV/wiki/String%5B%5D-Property) | ```25 E0 94 78 B1 D2 6A CF``` |
| [String](https://github.com/KhaosVoid/BMSSV/wiki/String-Property) | ```F6 EA 0D BA 9B F7 34 BF``` |
| [String](https://github.com/KhaosVoid/BMSSV/wiki/String-Property) | ```E0 D4 E7 13 F7 81 97 79``` |
| [MapTutorialTypes[]](https://github.com/KhaosVoid/BMSSV/wiki/MapTutorialTypesArray-Property) | ```7E C5 E3 B4 F4 3F 87 24``` |
| [Single (float)](https://github.com/KhaosVoid/BMSSV/wiki/Single-(float)-Property) | ```51 8A D6 5E BA 59 74 93``` |
| [UInt32](https://github.com/KhaosVoid/BMSSV/wiki/UInt32-Property) | ```D6 AC 6C D7 94 D8 7C B9``` |
| [Int32](https://github.com/KhaosVoid/BMSSV/wiki/Int32-Property) | ```1D 4F 06 0F 13 3F 1E 29``` |
| [Boolean](https://github.com/KhaosVoid/BMSSV/wiki/Boolean-Property) | ```2B 1A 8B 33 DE 7B 0C 6A``` |

<br />

## Property IDs
Listed below are the currently identified "Property IDs" that are found within the value array for a Property:

| Name                  | Byte Value                    |
|:--------------------- |:-----------------------------:|
| MissionLogEntryType   | ```72 CF CC 42 4A 22 84 98``` |
| MissionLogLabelText   | ```31 D9 0A 80 FF 58 3F C1``` |
| LissionLogCaptionIds  | ```8E F5 1A 47 A8 CC A2 55``` |
| GlobalMapIconId       | ```E9 26 F0 1F 5C 40 70 D0``` |
| GlobalMapIconPosition | ```9A 71 4C 5B DF E4 E5 0F``` |
| AreaBoxMin            | ```12 96 85 4B 5C 53 0F AF``` |
| AreaBoxMax            | ```D4 A5 EC 5A 59 3A E2 4D``` |