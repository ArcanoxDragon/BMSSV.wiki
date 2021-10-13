A SaveDataEntry whose value is a KeyValuePair whose key is a String and value is a KeyValuePair. The KeyValuePair value is a String and the value is a Boolean. The name is null-terminated and the Data Type is `F6 EA 0D BA 9B F7 34 BF`. This data type is known to appear in:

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