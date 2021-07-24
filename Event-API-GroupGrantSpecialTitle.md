Grant a special title for a member of the group.

## Definition
  `GroupGrantSpecialTitle`

## Parameters
  | Name | C Type | Description |
  | -- | -- | -- |
  | Bot | uint32_t | Bot account |
  | Group | uint32_t | Group uin |
  | Member| uint32_t | Member uin |
  | Seconds | uint32_t | Expired time<sup>[1]</sup> |
  | Title | const char* | Special title |

## Return

  The return type is an `uint32_t`.

  | Return Value | Description |
  | -- | -- |
  | SUCCESS<br/>0 | Operation successfully. |
  | FAILED<br/>-1 | Operation failed. |
  | DENIED<br/>-2 | Lack the permission. |

## Remarks
[1] **Expired time**:  
Expired time in seconds for the special title.  
Set the value to -1 means never expired.
