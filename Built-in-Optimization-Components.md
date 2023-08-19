AggressiveOptz offers the following optimization components off the shelf:

## `aggressiveoptz:falling_block`
Buffers falling block updates per chunk and reduces entity movements by instantly teleporting blocks to ground if too high.
| Config | Description | Values |
| --- | --- | --- |
| `falling_block_queue_size` | Max falling block entities at any given time that can fall as normal | **Default:** 16.<br>Any value >= `0` is valid.
| `falling_block_max_height` | Max height from ground a falling block can fall from without being instantly teleported to ground | **Default:** 16.<br>Any value >= `0` is valid. If value is >= `256`, this feature will be disabled.
| `falling_block_max_count` | Max falling block entities at any given time in a chunk. Essentially, this should have the same value as `falling_block_queue_size`. However, if the count is greater than `falling_block_queue_size` by a value of `n`, then `n` of those blocks will teleport directly onto ground (as `falling_block_max_height` behaves). | **Default:** 16.<br>Any value is valid.

## `aggressiveoptz:liquid_falling`
Liquids flow instantly on vertical axis.

## `aggressiveoptz:network_item`
When a player holds an item in hand or changes their armor inventory, the server by default sends all other players the item's exact state including custom NBT tags. This bloats mob equipment packets with unwanted data in addition to a strenuous NBT encoding process.

This optimization component strips all NBT tags from items during the broadcasting process, except for the tags that modify an item's render properties.
Side effects of this optimization is that players will not be able to infer other players' armor and weapon name, lore, enchantments, custom nbt tags, etc. through texture packs.

Well suited for RPG-like servers where armors, weapons, and other items feature long list of item lores and custom NBT tags.