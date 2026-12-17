# Gage Block Stack Maker

A small web tool that builds a gage block stack for any target dimension. Enter a size, pick your block set, and it finds the fewest blocks that wring together to make that length. A picture of the case shows where each block sits, so you can find them quickly.

## Features

- **Fewest-block stacks.** Finds exact stacks of 1 to 5 blocks and shows up to 3 options.
- **Case layouts that match real sets.** The on-screen case copies the row and slot order of the physical case, so the blocks in a stack light up where you'd reach for them.
- **Unavailable blocks.** Tap a block in the case to mark it missing or in use elsewhere. The stack is rebuilt without it. Each set remembers its own list, and "Reset all" clears it.
- **Second stack.** Build a second stack from the blocks left over, either the same size or a different size. It shows in a second color in the case.
- **Inch and metric sets.** Switch sets from a dropdown, and the target field and defaults follow the set's unit.

## Supported sets

| Set | Blocks | Unit |
|---|---|---|
| MSC 81-piece inch | 81 | in |
| Mitutoyo 81-piece inch | 81 | in |
| Haas 81-piece inch | 81 | in |
| Haas 83-piece metric | 83 | mm |
| Generic 88-piece metric | 88 | mm |

## Request a new set

Don't see your set? Open a new issue on this repo and attach a clear, top-down photo of the open case with every tray and label visible. Include the manufacturer and piece count if you know them, and the layout can be added to the dropdown.
