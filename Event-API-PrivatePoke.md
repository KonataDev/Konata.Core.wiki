Poke a member of the group.

## Definition
  `GroupPokeMember`

## Parameters
  | Name | C Type | Description |
  | -- | -- | -- |
  | Bot | uint32_t | Bot account |
  | Friend | uint32_t | Friend uin |

## Return

  The return type is an `uint32_t`.

  | Return Value | Description |
  | -- | -- |
  | SUCCESS<br/>0 | Operation successfully. |
  | FAILED<br/>-1 | Operation failed. |
  | DISABLED<br/>-2 | Friend disabled him this function. |
