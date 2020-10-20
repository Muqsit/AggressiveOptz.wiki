AggressiveOptz offers the following optimization components off the shelf:

## `aggressiveoptz:falling_block`
Buffers falling block updates per chunk and reduces entity movements by instantly teleporting blocks to ground if too high.
| Config | Description | Values |
| --- | --- | --- |
| `falling_block_queue_size` | Max falling block entities that can exist in a chunk at any given time | **Default:** 16.<br>Any value >= `0` is valid.
| `falling_block_max_height` | Max height from ground a falling block can fall from without being instantly teleported to ground | **Default:** 16.<br>Any value >= `0` is valid. If value is >= `256`, this feature will be disabled.

## `aggressiveoptz:liquid_falling`
Liquids flow instantly on vertical axis.