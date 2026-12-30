# Sliding window

One adjustable aluminium window for Blender, with one pane that slides open.

![A silver aluminium window with one pane slid part of the way open](images/preview.jpg)

- **It opens:** one pane slides behind the other
- **Real glass:** two panes with black seals, bars and a latch
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Sliding window.blend`, or append the **Sliding window** object to your scene. Select it and change the settings in its **Sliding window** modifier.
2. **For a ready-made one,** append it from the Hero, Standard or Background file.
3. Replace the placeholder materials: **Frame** goes with [Powder coat](https://github.com/StoryUniverseStudio/powder-coat), **Glass** with [Window glass](https://github.com/StoryUniverseStudio/window-glass), and **Seal** and **Latch** with [Plastic](https://github.com/StoryUniverseStudio/plastic).

It stands along X. The origin is at the bottom, in the middle of the front. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Width | Side to side |
| Height | The height |
| Depth | Front to back |
| Bar width | Of the frame and the panes |
| Open | How far the right pane has slid |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Frame, Glass, Seal, Latch | The materials |
| Detail | Hero, Standard or Background |

## Ready-made

| Object | Size | What it is |
|---|---|---|
| Window 1460 | 1.46 m × 93 mm × 1.22 m | Shut |
| Window 1460 open | 1.46 m × 93 mm × 1.22 m | Nearly half open |
| Window 910 | 910 mm × 93 mm × 910 mm | Small and square |

Sizes are X × Y × Z.

Names, sizes and origins match in every file, so you can swap one level for another.

## Where the design comes from

The shape and sizes are estimates, from general knowledge of modern American windows. It's made to go with [Dorm room](https://github.com/StoryUniverseStudio/dorm-room).

## Rebuilding it

From this folder, run:

```
blender -b --factory-startup --python-exit-code 1 -P source/build.py
```

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Powder coat](https://github.com/StoryUniverseStudio/powder-coat), [Window glass](https://github.com/StoryUniverseStudio/window-glass) and [Plastic](https://github.com/StoryUniverseStudio/plastic).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version
