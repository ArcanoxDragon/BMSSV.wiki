Outlines the overall format for the file, SaveDataGroup, SaveDataContainer, and SaveDataEntries.

See also:
* Known Data Types

## File Format
| Name                | Length     | Data Type    |
|:------------------- |:----------:|:------------:|
| Header              | ```0x20``` | ```byte[]``` |
| SaveDataGroup Count | ```0x04``` | ```UInt32``` |
| SaveDataGroup[]     | ```0x??``` | ```byte[]``` |

<br />

## Header
The header is 32 bytes long. The first 8 bytes seem to be some kind of ID. The rest of the data is the same until offset <span style="white-space: nowrap;">`0x14`</span>. The following 4 bytes appear to be a number. The ID for common.bmssv, pkprfl.bmss, and samus.bmssv all use ID bytes <span style="white-space: nowrap;">`D0 BE 2F 66 27 8B C8 19`</span> and offset <span style="white-space: nowrap;">`0x14`</span> has a value of <span style="white-space: nowrap;">`02 00 00 00`</span>. userdata.bmssv uses an ID of <span style="white-space: nowrap;">`6C 83 AF 6F 9C A8 5C 5A`</span> and offset <span style="white-space: nowrap;">`0x14`</span> has a value of <span style="white-space: nowrap;">`01 00 00 00`</span>.

| Name    | Length     | Data Type     |
|:------- |:----------:|:-------------:|
| ID      | ```0x08``` | ```byte[]```  |
| Unknown | ```0x0C``` | ```byte[]```  |
| Index?  | ```0x04``` | ```UInt32?``` |
| Unknown | ```0x08``` | ```byte[]```  |

<br />

## SaveDataGroup Format
A SaveDataGroup is the top-level group that typically contains one SaveDataContainer. This is what describes what kind of data is being stored. The name is null-terminated and will always have a data type of <span style="white-space: nowrap;">`BD 14 06 45 6F 93 A3 F7`</span>.

| Name                    | Length     | Data Type    |
|:----------------------- |:----------:|:------------:|
| SaveDataContainer Count | ```0x04``` | ```UInt32``` |
| Name                    | ```0x??``` | ```string``` |
| Data Type               | ```0x08``` | ```UInt64``` |
| SaveDataContainer[]     | ```0x??``` | ```byte[]``` |

<br />

## SaveDataContainer Format
A SaveDataContainer is what actually houses the array of data entries. While it does not have a name, it does specify a count which is used to iterate through the entries. It will always have a data type of <span style="white-space: nowrap;">`ED 21 C6 2C 3C 8D 27 D7`</span>.

| Name                | Length     | Data Type    |
|:------------------- |:----------:|:------------:|
| SaveDataEntry Count | ```0x04``` | ```UInt32``` |
| Data Type           | ```0x08``` | ```UInt64``` |
| SaveDataEntry[]     | ```0x??``` | ```byte[]``` |

<br />

## SaveDataEntry
A SaveDataEntry can vary based on its Data Type. Below is an example of the basic format of a SaveDataEntry. The name is null-terminated.

| Name      | Length     | Data Type    |
|:--------- |:----------:|:------------:|
| Name      | ```0x??``` | ```string``` |
| Data Type | ```0x08``` | ```UInt64``` |
| Data      | ```0x??``` | ```byte[]``` |

The Known Data Types page lists the known data types and their expected formats.