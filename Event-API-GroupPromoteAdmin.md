Promote or demote a member of the group.

## Definition
  `GroupPromoteAdmin`

## Parameters
  | Name | C Type | Description |
  | -- | -- | -- |
  | Bot | uint32_t | Bot account |
  | Group | uint32_t | Group uin |
  | Member| uint32_t | Member uin |
  | Toggle | bool | Promote type<sup>[1]</sup> |

## Return

  The return type is an `uint32_t`.

  | Return Value | Description |
  | -- | -- |
  | SUCCESS<br/>0 | Operation successfully. |
  | FAILED<br/>-1 | Operation failed. |
  | DENIED<br/>-2 | Lack the permission. |

## Remarks
  [1] **Promote type**:  
  Promote type is a `boolean` value in `uint32_t`,  
  specifies the operation is promoted or demoted.

  | Type | Description |
  | -- | -- |
  | true | Promote member as an admin. |
  | false | Demote member. |
