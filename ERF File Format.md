# ERF File Format

## ERF v1.0

**Header v1.0**

| Offset | Size | Type  | Description            |
| ------ | ---- | ----- | ---------------------- |
| 0      | 4    | CHAR  | Signature 'ERF '       |
| 4      | 4    | CHAR  | Version 'V1.0'         |
| 8      | 4    | DWORD | LanguageCount          |
| 12     | 4    | DWORD | Local String Size      |
| 16     | 4    | DWORD | FileEntries Count      |
| 20     | 4    | DWORD | Local String Offset    |
| 24     | 4    | DWORD | FileEntries Offset     |
| 28     | 4    | DWORD | ResourceEntries Offset |
| 32     | 4    | DWORD | Build Year             |
| 36     | 4    | DWORD | Build Day              |
| 40     | 4    | DWORD | DescriptionStrRef      |
| 44     | 116  | BYTE  | NULL padding           |


**FileEntries v1.0**

| Offset | Size | Type  | Description   |
| ------ | ---- | ----- | ------------- |
| 0      | 16   | BYTE  | ResourceName  |
| 16     | 4    | DWORD | ResourceIndex |
| 20     | 2    | WORD  | ResourceType  |
| 22     | 2    | WORD  | Unknown       |

**ResourceEntries v1.0**

| Offset | Size | Type  | Description    |
| ------ | ---- | ----- | -------------- |
| 0      | 4    | DWORD | ResourceOffset |
| 4      | 4    | DWORD | ResourceSize   |