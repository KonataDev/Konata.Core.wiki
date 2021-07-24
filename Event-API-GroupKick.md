Kick out a member from the group.

## Definition
  `GroupKick`

## Parameters
  | Name | C Type | Description |
  | -- | -- | -- |
  | Bot | uint32_t | Bot account |
  | Group | uint32_t | Group uin |
  | Member| uint32_t | Member uin |
  | Toggle | bool | Prevent request<sup>[1]</sup> |

## Return

  The return type is an `uint32_t`.

  | Return Value | Description |
  | -- | -- |
  | SUCCESS<br/>0 | Operation successfully. |
  | FAILED<br/>-1 | Operation failed. |
  | DENIED<br/>-2 | Lack the permission. |

## Remarks
[1] **Prevent member**:  
  Prevent request is a `boolean` value in `uint32_t`,  
  specifies the operation is the prevent or no.

  | Type | Description |
  | -- | -- |
  | true | Prevent his join request the next time. |
  | false | Not do that. |
