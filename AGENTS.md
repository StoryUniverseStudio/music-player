# Music player: notes for AI agents

One adjustable pocket music player for Blender, like those of about 2005, with a small colour screen. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Music player.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Music player.blend", link=False) as (src, dst):
    dst.objects = ["Music player"]
player = dst.objects[0]
bpy.context.scene.collection.objects.link(player)

modifier = player.modifiers["Music player"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Thickness"]).value = 0.0125
player.update_tag()
```

## What to rely on

- **Origin:** under the middle. The top is towards +Y, and the screen faces up.
- **The earphone socket** is at X -0.016, on the top edge, about a third of the way up the thickness.
- **Material slots:** `Front`, `Back`, `Buttons`, `Screen`, `Trim`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **The screen's map** is laid flat, in metres.

## Change it

The script is `music-player/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render the front, the top edge and the side with the buttons, at all three detail levels.
