# Format: WAD file

## File format

|Type|Value|Description|
|:---|:----|:----------|
|`char[4]`|"WWAD"|File signature|
|`uint32`|Count|Number of file entries|
|*`cstring[]`*|Names|Entry file paths relative to inside the WAD file|
|*`cstring[]`*|BuildNames|Absolute file paths taken when building the WAD file|
|*[[Entry\|Format: WAD file#Entry structure]]\[\]*|Entries|Entry file data information and location|

### Entry structure

|Type|Value|Description|
|:---|:----|:----------|
|`uint32`|Version|Version number for this file (usually `1`)|
|`uint32`|Size|Size of the file data|
|`uint32`|Size2|Always the same as Size(?)|
|`uint32`|Offset|Absolute offset to file data|
