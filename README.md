# ComfyUI Smart Guides

[![English](https://img.shields.io/badge/lang-English-blue)](README.md)
[![日本語](https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-red)](README_ja.md)

> [!IMPORTANT]
> Almost the same features are now built into ComfyUI, starting with frontend 1.61.13 ([Comfy-Org/ComfyUI_frontend#23762](https://github.com/Comfy-Org/ComfyUI_frontend/pull/23762)). Many thanks to everyone who brought it into core.
>
> If your ComfyUI comes with that frontend version or later, you don't need to install this extension. If you already have it, it takes priority over the built-in one, so there's no rush to remove it. I probably won't maintain it from here on, so please uninstall it when you get a chance.

An extension for laying out nodes neatly on the ComfyUI canvas. Works with both the classic renderer and Nodes 2.0.

## Installation

Search for "Smart Guides" in ComfyUI Manager and install it.

## Smart guides

https://github.com/user-attachments/assets/a5a9083c-f81f-4f38-9ab7-d7f8246ff848

When you drag or resize a node or group, it snaps to:

- positions where wires become horizontal
- the edges of other nodes and groups
- positions right next to another node or group

Guide lines appear on aligned edges. Hold Shift while moving to turn snapping off.

## Align and distribute

https://github.com/user-attachments/assets/2e4ee913-2235-46dc-9384-d48deccdb8ff

Select two or more nodes and press the align button in the selection toolbox to open the menu.

- Align left, center, right, top, middle, or bottom
- Match width or height
- Distribute evenly, horizontally or vertically

After distributing, a handle appears in each gap. Drag one to change all the gaps together.

> [!NOTE]
> If "Show selection toolbox" is turned off in ComfyUI's settings, the align button appears next to Run.

## Group resizing

https://github.com/user-attachments/assets/e2b46283-742c-4c03-b99a-cfa1206984fe

Resize a group from any of its four corners.

## Settings

The following can be set in ComfyUI's ⚙ `Settings` → `Smart Guides` tab:

- Snap while dragging and resizing
- Snap to make wires horizontal
- Snap to other nodes' and groups' edges
- Snap distance (screen pixels)
- How far away other nodes and groups can be for their edges to snap (canvas units, 0 = no limit)
- Guide color (the theme's accent color, or a color you choose)

## License

MIT
