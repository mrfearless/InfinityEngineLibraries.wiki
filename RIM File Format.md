# RIM File Format

## RIM v1.0

**Header v1.0**

| Offset | Size | Type  | Description           |
| ------ | ---- | ----- | --------------------- |
| 0      | 4    | CHAR  | Signature 'RIM '      |
| 4      | 4    | CHAR  | Version 'V1.0'        |
| 8      | 4    | DWORD | Unknown               |
| 12     | 4    | DWORD | Number of FileEntries |
| 16     | 4    | DWORD | Offset to FileEntries |
| 20     | 4    | DWORD | RIM Version           |
| 24     | 96   | BYTE  | Null value padding    |


**FileEntries v1.0**

| Offset | Size | Type  | Description    |
| ------ | ---- | ----- | -------------- |
| 0      | 16   | BYTE  | ResourceName   |
| 16     | 4    | DWORD | ResourceType   |
| 20     | 4    | DWORD | ResourceIndex  |
| 24     | 4    | DWORD | ResourceOffset |
| 28     | 4    | DWORD | ResourceSize   |

