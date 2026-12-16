Blender needs a plugin to import or export Kenshi's models, skeletons, animations, and collision files. Since MeitouClient reads the exact same asset formats as the original game, the same Blender plugins work for both.

Three plugins are actively maintained today, each targeting a different range of Blender versions. The notes below come from testing in November 2026: each plugin imported and exported 37 base-game models along with the male human mesh, skeleton, and 174 animations, and the output was compared against the original files. You can also find an up-to-date version of this list on [kenshi.wiki](https://kenshi.wiki/modding/blender-plugins).

## Which plugin to use

| Plugin | Version | Supported Blender versions | Tested in |
|---|---|---|---|
| [Ragnarking's kenshi_io_blender5](https://github.com/Ragnarking/kenshi_io_blender5/releases/tag/v1.4.0) | 1.4.0 | 4.4 and later | 5.2.3 |
| [Lucius64's Kenshi IO Tools](https://github.com/Lucius64/kenshi_io_blender) | 1.3.3 | 2.79 to 5.3 (the 1.3.3 extension package needs 4.4 or later) | 4.5.16 (1.3.2) and 5.3.1 (1.3.3) |
| [Kindrad's Kenshi_IO_Continued](https://codeberg.org/Kindrad/Kenshi_IO_Continued) | 2024.8.21 | 3.3 to 4.0 | 3.6.23 and 4.0.2 |

Skip Lo-Fi's original 2.79/2.80 plugin from the Lo-Fi forums. It is outdated and was not tested; use one of the three above instead.

## Vanilla animations (all plugins)

Re-exporting existing base-game animations introduces rotation drift on fast motions: usually a few degrees, and up to 20 to 70 degrees in the worst cases. Creating brand-new animations works fine, just avoid round-tripping vanilla animations if you need them to stay exact.

## Ragnarking's kenshi_io_blender5

[Download version 1.4.0 on GitHub](https://github.com/Ragnarking/kenshi_io_blender5/releases/tag/v1.4.0)

- A fork of Lucius64's plugin that replaces its closed-source binary module with pure Python so it works on Blender 5. It is fairly new (November 2026) and maintained by a single author.
- **Import settings:** set **Merge vertices** to "not merge" and enable **Create materials**. Leaving these off can turn double-sided faces into single-sided ones and rename materials.

## Lucius64's Kenshi IO Tools

[Kenshi IO Tools on GitHub](https://github.com/Lucius64/kenshi_io_blender)

- Version 1.3.3 (December 2026) added Blender 5.3 support. In a quick check it enabled in Blender 5.3.1 and exported four base-game meshes, including the male human mesh, that re-imported with the same faces.
- Version 1.3.2 failed to enable in Blender 5.1 and 5.2, and crashed Blender 5 out of 6 times when exporting a small multi-part model. That crash has not been rechecked on 1.3.3.
- Use the same import settings as Ragnarking's plugin above (**Merge vertices** off, **Create materials** on).

## Kindrad's Kenshi_IO_Continued

[Kenshi_IO_Continued on Codeberg](https://codeberg.org/Kindrad/Kenshi_IO_Continued)

- Does not work in Blender 4.1 or later.
- Collision export does nothing under the default "Selected Children" mode; switch it to "Selection".
- Multi-part models that share a single material fail to export unless you select the 1.10 converter.
- Cannot import collision files, and exporting sphere, capsule, or convex collisions is unreliable.
- Crashes on meshes with vertex colors but no UV map, and on single-polygon meshes.
- Vertex colors can shift slightly on export.
