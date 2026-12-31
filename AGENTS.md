# Sliding window: notes for AI agents

One adjustable aluminium window for Blender, with one pane that slides open. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Sliding window.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Sliding window.blend", link=False) as (src, dst):
    dst.objects = ["Sliding window"]
window = dst.objects[0]
bpy.context.scene.collection.objects.link(window)

modifier = window.modifiers["Sliding window"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Open"]).value = 0.5
window.update_tag()
```

## What to rely on

- **Origin:** the middle of the bottom of the front. The front faces -Y, and the window fills Y from 0 to Depth.
- **The right pane slides** towards -X, in front of the other.
- **Material slots:** `Frame`, `Glass`, `Seal`, `Latch`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **There's no fly screen or sill.**
- **Glass slows down renders.** Hide it if nobody will notice.

## Change it

The script is `sliding-window/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render it shut and fully open, from both sides, at all three detail levels.
