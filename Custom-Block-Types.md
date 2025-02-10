# Custom Block Types
All block types in WesterosBlocks share a set of common properties defined in the base Block schema. These properties are inherited by every specific block type (e.g., solid, door, crop, etc.). Below is a detailed explanation of these shared properties.

Property | Type | Description | Default Value | Required
-- | -- | -- | -- | --
blockName | string | The name of the block type. Must be lowercase. The full block name will be westerosblocks: + this name. | - | Yes
blockType | string | The type of block being defined (e.g., solid, door, crop, etc.). | - | Yes
hardness | integer | The hardness or durability of the block. | - | No
stepSound | string | The sound played when walking on the block. | "stone" | No
material | string | The material type of the block (e.g., stone, wood, iron, etc.). | "stone" | Yes
resistance | integer | The block's explosion resistance. | - | No
harvestLevel | array | Tool and level required to harvest the block. Each item contains tool and level properties. | - | No
creativeTab | string | The creative tab where the block will appear in the inventory. | - | Yes
lightValue | number | The light level emitted by the block (0 = none, 1 = max light level 16). | 0 | No
label | string | The display name or label for the block. | - | Yes
legacyBlockID | string | The legacy block ID and metadata value from Minecraft 1.12.2. | - | No
alphaRender | boolean | If true, the block uses alpha blending (translucent rendering). | false | No
nonOpaque | boolean | If true, the block is not solid and opaque. | false | No


