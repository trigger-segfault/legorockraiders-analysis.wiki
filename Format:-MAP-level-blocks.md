# Format: MAP level blocks

TODO


## File format

**Byte Order:** Little Endian

### MAP Header

|Off/Len|Type      |Value |Description
|:------|:---------|:-----|:-|
|`0,4`  |`char[4]` |"MAP "|File signature|
|`4,4`  |`uint32`  |FileSize|Total size of file - `8`|
|`8,4`  |`uint32`  |Width |Level dimensions width|
|`c,4`  |`uint32`  |Height|Level dimensions height|
|`10,2N`|`uint16[w*h]`|Blocks|Grid of block values|

### MAP Block

A block value is always a 2-byte word. Many map types may truncate away the high byte.

<!--
Type      |Value |Description
|:--------|:-----|:-|
|`uint16` |Value |Value whose meaning varies by map type|
-->

### CryOre (`cror.map`)

**No Spawn:** `0000`

|Spawn |CryLv0|OreLv0|CryLv1|OreLv1|
|:----:|-----:|-----:|-----:|-----:|
|**1** |`0001`|`0002`|`0003`|`0004`|
|**3** |`0005`|`0006`|`0007`|`0008`|
|**5** |`0009`|`000a`|`000b`|`000c`|
|**10**|`000d`|`000e`|`000f`|`0010`|
|**25**|`0011`|`0012`|`0013`|`0014`|

<!--
**No Spawn:** `00`

|Spawns     |1   |3   |5   |10  |25  |
|:----------|:---|:---|:---|:---|:---|
|**Cry Lv0**|`01`|`05`|`09`|`0d`|`11`|
|**Ore Lv0**|`02`|`06`|`0a`|`0e`|`12`|
|**Cry Lv1**|`03`|`07`|`0b`|`0f`|`13`|
|**Ore Lv1**|`04`|`08`|`0c`|`10`|`14`|

|Spawns |CryLv0|OreLv0|CryLv1|OreLv1|
|:------|:---|:---|:---|:---|
|1      |`01`|`02`|`03`|`04`|
|3      |`05`|`06`|`07`|`08`|
|5      |`09`|`0a`|`0b`|`0c`|
|10     |`0d`|`0e`|`0f`|`10`|
|25     |`11`|`12`|`13`|`14`|

|Spawns |Crystal Lv0|Ore Lv0|Crystal Lv1|Ore Lv1|
|:------|:---|:---|:---|:---|
|1      |`01`|`02`|`03`|`04`|
|3      |`05`|`06`|`07`|`08`|
|5      |`09`|`0a`|`0b`|`0c`|
|10     |`0d`|`0e`|`0f`|`10`|
|25     |`11`|`12`|`13`|`14`|
-->
