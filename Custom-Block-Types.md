# Block Types Reference

This page details all available block types and their specific properties.

## Simple Block Types

### Solid Block (`solid`)
Basic full block with customizable textures for each face.

```json
{
  "blockType": "solid",
  "textures": [
    "bottom", "top", "north", 
    "south", "west", "east"
  ]
}
```

Optional: `rotateRandom`, `colorMult`, `collisionBoxes`, `supportBoxes`

### Sand Block (`sand`)
Falling block that behaves like sand.

```json
{
  "blockType": "sand",
  "textures": ["texture"]
}
```

Optional: `rotateRandom`, `colorMult`

### Layer Block (`layer`)
Similar to snow layers, with 8 height levels (1-8).

```json
{
  "blockType": "layer",
  "textures": ["texture"]
}
```

### Log Block (`log`)
Wood log block with special orientation properties.

```json
{
  "blockType": "log",
  "textures": [
    "bottom", "top", "side"
  ]
}
```

## Building Blocks

### Stairs (`stair`)
Stair block that requires a model block reference.

```json
{
  "blockType": "stair",
  "modelBlockName": "base_block",
  "isCustomModel": false
}
```

Optional: `ambientOcclusion`, `colorMult`, `overlayTextures`

### Slab (`slab`)
Half-height block.

```json
{
  "blockType": "slab",
  "textures": [
    "bottom", "top", "side"
  ]
}
```

Optional: `ambientOcclusion`, `colorMult`, `overlayTextures`

### Wall (`wall`)
Connection-aware wall block.

```json
{
  "blockType": "wall",
  "textures": [
    "bottom", "top", "side"
  ]
}
```

Optional: `overlayTextures`

## Interactive Blocks

### Door (`door`)
Two-block high door with open/close states.

```json
{
  "blockType": "door",
  "textures": ["top", "bottom"],
  "type": "locked:true"
}
```

### Fence (`fence`)
Connection-aware fence block.

```json
{
  "blockType": "fence",
  "textures": [
    "bottom", "top", "side"
  ]
}
```

Optional: `overlayTextures`

### Fence Gate (`fencegate`)
Gate that connects to fences.

```json
{
  "blockType": "fencegate",
  "textures": ["texture"],
  "type": "locked:true"
}
```

### Trapdoor (`trapdoor`)
Single-block door that can be placed on any face.

```json
{
  "blockType": "trapdoor",
  "textures": ["texture"],
  "type": "locked:true"
}
```

## Decoration Blocks

### Torch (`torch`)
Wall or floor torch with light emission.

```json
{
  "blockType": "torch",
  "textures": ["texture"]
}
```

### Plant (`plant`)
Small decorative plant.

```json
{
  "blockType": "plant",
  "textures": ["texture"],
  "colorMult": "grass"
}
```

Optional: `rotateRandom`, states for growth stages

### Crop (`crop`)
Farmable crop with growth stages.

```json
{
  "blockType": "crop",
  "textures": ["texture"],
  "states": [
    {
      "stateID": "stage0",
      "textures": ["stage0"]
    }
  ]
}
```

### Leaves (`leaves`)
Tree leaves with decay and transparency.

```json
{
  "blockType": "leaves",
  "textures": [
    "up_down", "sides",
    "branch", "overlay_up",
    "overlay_side"
  ],
  "type": "better-foliage,no-decay"
}
```

## Special Blocks

### Sound (`sound`)
Block that can play sounds.

```json
{
  "blockType": "sound",
  "soundList": ["sound1", "sound2"],
  "type": "period:30,random-add:10"
}
```

### Beacon (`beacon`)
Complex block with multiple parts.

```json
{
  "blockType": "beacon",
  "textures": [
    "outer_bottom", "outer_top",
    "outer_sides", "inner_all"
  ]
}
```

### Furnace (`furnace`)
Functional furnace block.

```json
{
  "blockType": "furnace",
  "textures": [
    "bottom", "top", "side",
    "front_on", "front_off"
  ]
}
```

## Advanced Block Types

### Cuboid Variants
- `cuboid`: Basic custom-shaped block
- `cuboid-ne`: North-east connecting
- `cuboid-nsew`: Four-way connecting
- `cuboid-nsewud`: Six-way connecting
- `cuboid-16way`: 16-direction connecting
- `cuboid-nsew-stack`: Stackable connecting blocks

These types share similar properties but have different connection behaviors.

Basic cuboid configuration:
```json
{
  "blockType": "cuboid",
  "textures": ["texture1", "texture2"],
  "cuboids": [
    {
      "xMin": 0,
      "xMax": 1,
      "yMin": 0,
      "yMax": 1,
      "zMin": 0,
      "zMax": 1,
      "sideTextures": [0, 0, 0, 0, 0, 0]
    }
  ]
}
```

All cuboid types support:
- Multiple cuboid shapes
- Custom textures per face
- State-based variations
- Random rotation
- Color multiplication
- Custom models