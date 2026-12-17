# TJUBubble-159K

A bubble microscopy image dataset in YOLO format. It provides full-resolution original images (`Full_size`), non-scaled tiles cut directly from the originals (`1x`), and degraded versions at different severity levels (`0.5x`, `0.25x`, `SRDataset`).

## Directory Structure

```
TJUBubble-159K/
├── Full_size/              # Original full-size images and YOLO labels
│   ├── images/             # 29 original images (native resolution)
│   └── labels/             # YOLO-format .txt labels
├── 1x/                     # Tiles cut directly from Full_size, same physical resolution
│   ├── images/{train,val,test}/        # Tile images (160×160)
│   ├── images_clear/{train,val,test}/  # Clear versions of the tile images
│   └── labels/{train,val,test}/        # YOLO labels for the tiles
├── 0.5x/                   # 0.5x degraded images, for degradation experiments only
├── 0.25x/                  # 0.25x degraded images, for degradation experiments only
├── SRDataset/              # Super-resolution (HR/LR) paired data
├── physical_resolution.json  # Physical resolution manifest (companion to this README)
└── README.md
```

## Physical Resolution

### Naming Rule

File names of both original images and tiles carry a **scale id** that encodes the physical resolution:

- Original images: `<prefix>-<scale_id>_<frame>.jpg` or `<prefix>-<scale_id>-<frame>.jpg`
- Tiles: `<prefix>-<scale_id>_<frame>_s<tile_index>.jpg` or `<prefix>-<scale_id>-<frame>_s<tile_index>.jpg`

The **scale id is the number between the first `-` and the following `_` or `-`** in the file name. It takes the values `3`, `4`, and `5`, which correspond to the following physical resolutions (mm/px, i.e. the physical size represented by one pixel):

| Scale ID | Physical resolution (mm/px) | Example |
| --- | --- | --- |
| 3 | 0.053 | `14005-3_000009` |
| 4 | 0.053 | `10025-4_000013` |
| 5 | 0.060 | `08030-5_000001` |

> Note: scale IDs 3 and 4 share the same physical resolution (0.053 mm/px), while scale ID 5 is 0.060 mm/px.

### Physical Resolution by Folder

- **`Full_size/images/`**: Original images; the physical resolution is determined by the scale id in the file name (see table above).
- **`1x/`**: Cut directly (without scaling) from the corresponding images in `Full_size`, so each tile has **exactly the same physical resolution as its source image**. Tile file names keep the source image name as a prefix, so they map back to the source image directly.
- **`0.5x/`, `0.25x/`**: Images degraded to different degrees; **physical resolution is not annotated for these**.
- **`SRDataset/`**: Auxiliary super-resolution pairs (`hr`/`lr`), outside the scope of the physical resolution manifest.

## Physical Resolution Manifest: `physical_resolution.json`

This file provides the physical resolution of every original image and every `1x` tile for programmatic access.

### Field Descriptions

Top-level fields:

| Field | Description |
| --- | --- |
| `unit` | Unit of physical resolution, always `mm/px` |
| `scale_id_to_physical_resolution` | Mapping from scale id (3/4/5) to physical resolution |
| `naming_rule` | Description of how the scale id is parsed from file names |
| `full_size_images` | Original image manifest, keyed by relative path |
| `slices` | `1x` tile manifest, keyed by relative path |

Each entry in `full_size_images` contains:

| Field | Description |
| --- | --- |
| `scale_id` | Scale id from the file name (3/4/5) |
| `physical_resolution_mm_per_px` | Physical resolution (mm/px) |
| `width_px` / `height_px` | Image width / height in pixels |
| `physical_width_mm` / `physical_height_mm` | Physical width / height in millimeters |

Each entry in `slices` contains:

| Field | Description |
| --- | --- |
| `source_image` | Relative path of the original image the tile was cut from |
| `scale_id` | Scale id inherited from the source image |
| `physical_resolution_mm_per_px` | Physical resolution (mm/px), identical to the source image's |

`slices` covers all tiles under both `1x/images/{train,val,test}/` and `1x/images_clear/{train,val,test}/`.

### Usage Example

```python
import json

with open("physical_resolution.json", encoding="utf-8") as f:
    meta = json.load(f)

# Physical resolution of an original image
info = meta["full_size_images"]["Full_size/images/10025-4_000013.jpg"]
print(info["physical_resolution_mm_per_px"])  # 0.053

# Physical resolution of a tile
info = meta["slices"]["1x/images/train/10025-4_000013_s0.jpg"]
print(info["physical_resolution_mm_per_px"], info["source_image"])  # 0.053 Full_size/images/10025-4_000013.jpg
```

### Statistics

- `Full_size/images/`: 29 original images; 20 at 0.053 mm/px (scale IDs 3/4) and 9 at 0.060 mm/px (scale ID 5).
- `1x` tiles: 1096 in `train`, 313 in `val`, 157 in `test`, 1566 in total (`images_clear` has the same counts).

## Notes

- `Full_size/labels/` contains, in addition to the labels for the 29 original images, several label files with no corresponding image in `Full_size/images/`; treat files actually present in `images/` as the canonical set for both original images and tiles.
- Tiles in `0.5x/` and `0.25x/` match those in `1x/` one-to-one in file name and split (`train`/`val`/`test`); the same file-name prefix can be used to trace a tile back to its source.
