A SaveDataEntry whose value contains a 4-byte Uint32 or Int32 value. The name is null-terminated, however it isn't currently known which data type belongs to the respective value. The data type is either `D6 AC 6C D7 94 D8 7C B9` or `1D 4F 06 0F 13 3F 1E 29`.

| Name      | Length     | Data Type              |
|:--------- |:----------:|:----------------------:|
| Name      | ```0x??``` | ```string```           |
| Data Type | ```0x08``` | ```UInt32```           |
| Value     | ```0x04``` | ```UInt32 or Int32?``` |