### Current functionality (1.20.1+)
- Inserting and extracting items from the backpack storage slots is possible from any side.
- Inserting and extracting items from backpack upgrades or tool slots is not possible.
- Inserting and extracting fluid from the fluid tanks:
  - **Left Tank** - input and output are on the left side of the tank.
  - **Right Tank** - input and output are on the right side of the tank.
  - **Left Tank** - accessed by default from any side other than those listed above.

**Notes:**
- A slot marked as unsortable will not allow insertion or extraction of any items.
- A slot marked as unsortable with a memorized stack will only allow the insertion of that specific item.
- If there is a match for a memorized stack in any slot, the item will be inserted into that slot with priority.

***

### Old functionality

- Inserting and extracting items from base backpack inventory - input is on the top, output is on the bottom of the backpack.
- Inserting and extracting items from crafting grid - input is on the rear side, output is on the front side of the backpack.
- Inserting and extracting fluid from fluid tanks:
  - Left Tank - input and output is on the left side of the tank.
  - Right Tank - input and output is on the right side of the tank.

Note: Bucket and Tool slots can't be automated.