This is a 3.0.0 feature, and does not exist in older versions.

Block light info is managed by resources, so you can create and modify them with just a resource pack. Having block light info in a resource pack without Vibrancy installed will not cause any errors, so you don't need to have it separate.

Block light infos are stored as .json values under the `rtx/block_lights/` folder in `assets/namespace/`. There are then two folders below that, `by_block` and `by_tag`. Putting a json in `by_block` will assign it to the block of that namespace and id. Putting it under `by_tag` will apply to all blocks in that tag. It looks up the tag every time you join a world, so if a server modifies the tag, then those changes will apply here.

If you want to remove a Vibrancy light from another pack for whatever reason, just make the json's contents be
```json
{
  "enabled": false
}
```
It's a hardcoded check and will just throw away the block light completely, so you don't need to worry about performance.

# State Functions

An important feature of the block light info system is the block state property dependent values (that's a mouthful). These are called State Functions. All values in block lights are state functions, except for the `type` field. 

Let's look at the json for copper bulbs:
```json
{
  "type": "vibrancy:raytraced_point",
  "color": [ 1, 0.86, 0.6 ],
  "brightness": 0.6,
  "radius": 16,
  "enabled": {
    "default": true,
    "entries": [
      {
        "matches": {
          "lit": "false"
        },
        "value": false
      }
    ]
  }
}
```
You can see that `"enabled"` is a State Function. It has a default value of `true`. Then, it iterates through all of the `entries`. For each value in `matches`, if the block's value of that property is not the specified value, it skips that entry and tries the next. If all of the properties match, then it uses `value`, and ignores the rest of the `entries`.

Note: You can simplify this:
```json
"key": {
  "default": value
}
```
to just this:
```json
"key": value
```

# Types

## Raytraced Point

Raytraced Point lights are lights with proper shadows, and variable radius. Examples are torches, lanterns, copper bulbs, etc.

Their `type` value is `vibrancy:raytraced_point`. They have 5 fields:

**Color** is a 3-element RGB array of floating point/decimal values. They range from 0 to 1, so you'll have to divide regular RGB values by 255.

**Radius** is the radius in blocks that the light has. All builtin raytraced lights have a radius of 16, with the exception of Wathe lights which have a radius of 8, to fit the murder mystery aesthetic.

**Brightness** is a single floating point/decimal value that the color gets multiplied by. Only a couple builtin lights have a brightness of 1, it varies a lot. Look at the builtin lights [here](https://github.com/TheTypholorian/vibrancy/tree/1.21/common/src/main/resources/assets/minecraft/rtx/block_lights) for reference.

**Offset** is a 3-element XYZ offset of floating point/decimal values, in blocks. The absolute position of a block light is the lower corner of the block's 3D cell added to the offset. Most blocks have an offset of `[0.5, 0.5, 0.5]`, though blocks like torches and lanterns do have different offsets, to be perfectly in line with their models. Offset is an optional field, and not specifying it will default to the center of the block.

**Enabled** is a true/false field, and is primarily meant to be a complex State Function, so blocks like campfires that can be turned off won't have block lights when turned off. It defaults to true if not specified.

## Subtle Lights

Subtle Lights are small lights with a 4 block radius, and no shadows. They are very cheap, and meant for background blocks like glow berries and lava.

Their `type` value is `vibrancy:subtle`. They have the same fields as raytraced point lights, but without the `radius` field.