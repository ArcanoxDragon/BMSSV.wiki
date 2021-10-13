A SaveDataEntry whose value is a KeyValuePair whose key is a String and value is a KeyValuePair. The KeyValuePair key is a String and the value is a Boolean. The name is null-terminated and the Data Type is `F6 EA 0D BA 9B F7 34 BF`. This data type is known to appear in:

* common.bmssv
  * GAME_PROGRESS SaveDataGroup
    * ADAMDIALOGUE

| Name      | Length     | Data Type                           |
|:--------- |:----------:|:----------------------------------- |
| Name      | ```0x??``` | ```String```                        |
| Data Type | ```0x08``` | ```UInt32```                        |
| Key       | ```0x??``` | ```String```                        |
| Value     | ```0x??``` | ```KeyValuePair<String, Boolean>``` |

### KeyValuePair<String, Boolean>
| Name            | Length     | Data Type     |
|:--------------- |:----------:|:------------- |
| Key             | ```0x??``` | ```String```  |
| Value Data Type | ```0x08``` | ```UInt32```  |
| Value           | ```0x01``` | ```Boolean``` |

<br />

## Sample Data
```
 Offset      00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F    Decoded Text
=================================================================================
 00000000    41 44 41 4D 44 49 41 4C 4F 47 55 45 00 F6 EA 0D    ADAMDIALOGUE.öê.
 00000010    BA 9B F7 34 BF 44 49 41 47 5F 41 44 41 4D 5F 53    º›÷4¿DIAG_ADAM_S
 00000020    48 49 50 5F 32 00 53 48 4F 57 41 44 41 4D 44 49    HIP_2.SHOWADAMDI
 00000030    41 4C 4F 47 55 45 00 2B 1A 8B 33 DE 7B 0C 6A 01    ALOGUE.+.‹3Þ{.j.
```