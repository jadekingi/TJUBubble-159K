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

## Bubble Physical Size Distribution

Per-image statistics of physical bubble diameter, computed from the YOLO boxes in `Full_size/labels` using the physical resolutions above. Bubble diameter is defined as the area-equivalent circular diameter `d = sqrt(w_mm * h_mm)`, where `w_mm` and `h_mm` are the bounding-box width and height converted to millimeters using the image pixel dimensions and its physical resolution. All diameters and percentiles are in millimeters; the last four columns give the percentage of bubbles in each size range.

Dataset totals: 29 original images, 97,408 bubbles; overall median 0.424 mm, mean 0.543 mm, range 0.053–2.888 mm.

| Image | Scale ID | Res (mm/px) | N | Min | P25 | Median | Mean | P75 | P95 | Max | <0.2 mm (%) | 0.2–0.5 mm (%) | 0.5–1.0 mm (%) | ≥1.0 mm (%) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `08030-5-000006.jpg` | 5 | 0.060 | 3442 | 0.06 | 0.3 | 0.42 | 0.4604 | 0.6 | 0.84 | 1.38 | 3.75 | 60.02 | 34.34 | 1.89 |
| `08030-5_000001.jpg` | 5 | 0.060 | 2653 | 0.0849 | 0.3286 | 0.48 | 0.4979 | 0.6293 | 0.9 | 1.4097 | 2.83 | 53.86 | 41.27 | 2.04 |
| `08030-5_000003.jpg` | 5 | 0.060 | 3092 | 0.147 | 0.36 | 0.48 | 0.5406 | 0.66 | 0.9895 | 1.62 | 0.87 | 49.77 | 44.79 | 4.56 |
| `10025-4-000016.jpg` | 4 | 0.053 | 3681 | 0.106 | 0.318 | 0.477 | 0.6388 | 0.9271 | 1.431 | 2.0933 | 3.69 | 46.56 | 27.36 | 22.39 |
| `10025-4-000017.jpg` | 4 | 0.053 | 3585 | 0.106 | 0.318 | 0.477 | 0.639 | 0.954 | 1.431 | 1.961 | 4.38 | 46.44 | 26.33 | 22.85 |
| `10025-4_000013.jpg` | 4 | 0.053 | 2532 | 0.075 | 0.3435 | 0.583 | 0.7061 | 1.06 | 1.4573 | 1.9343 | 3.44 | 39.49 | 29.27 | 27.8 |
| `10025-4_000014.jpg` | 4 | 0.053 | 2381 | 0.1298 | 0.371 | 0.6089 | 0.728 | 1.06 | 1.484 | 2.0893 | 0.84 | 39.19 | 30.79 | 29.19 |
| `10025-4_000015.jpg` | 4 | 0.053 | 2698 | 0.106 | 0.371 | 0.583 | 0.7031 | 1.007 | 1.4573 | 2.0077 | 1.7 | 40.44 | 31.28 | 26.58 |
| `10025-4_000019.jpg` | 4 | 0.053 | 2578 | 0.053 | 0.4497 | 0.742 | 0.8351 | 1.1922 | 1.59 | 2.067 | 0.31 | 29.05 | 34.99 | 35.65 |
| `10025-4_000020.jpg` | 4 | 0.053 | 2557 | 0.053 | 0.477 | 0.768 | 0.843 | 1.166 | 1.59 | 2.12 | 0.2 | 27.06 | 36.33 | 36.41 |
| `10025-4_000021.jpg` | 4 | 0.053 | 2863 | 0.159 | 0.424 | 0.689 | 0.8002 | 1.1392 | 1.537 | 2.1993 | 0.52 | 31.37 | 35.38 | 32.73 |
| `14005-3-000011.jpg` | 3 | 0.053 | 2504 | 0.106 | 0.2903 | 0.371 | 0.4126 | 0.5028 | 0.715 | 1.0862 | 3.59 | 69.17 | 27.08 | 0.16 |
| `14005-3-000012.jpg` | 3 | 0.053 | 2801 | 0.106 | 0.265 | 0.371 | 0.3892 | 0.477 | 0.689 | 1.06 | 7.39 | 67.9 | 24.6 | 0.11 |
| `14005-3_000009.jpg` | 3 | 0.053 | 2076 | 0.1298 | 0.265 | 0.371 | 0.3963 | 0.477 | 0.689 | 1.06 | 3.81 | 72.5 | 23.6 | 0.1 |
| `14005-3_000010.jpg` | 3 | 0.053 | 2122 | 0.106 | 0.2903 | 0.371 | 0.3982 | 0.477 | 0.689 | 1.219 | 3.35 | 72.76 | 23.8 | 0.09 |
| `14005-3_000013.jpg` | 3 | 0.053 | 2739 | 0.1298 | 0.318 | 0.424 | 0.4366 | 0.53 | 0.742 | 1.166 | 1.72 | 66.3 | 31.84 | 0.15 |
| `14005-3_000014.jpg` | 3 | 0.053 | 2793 | 0.053 | 0.318 | 0.424 | 0.4404 | 0.5508 | 0.742 | 1.113 | 1.83 | 64.63 | 33.4 | 0.14 |
| `16020-4-000011.jpg` | 4 | 0.053 | 4508 | 0.075 | 0.2903 | 0.4497 | 0.5977 | 0.8211 | 1.4042 | 2.756 | 5.79 | 47.98 | 28.46 | 17.77 |
| `16020-4-000012.jpg` | 4 | 0.053 | 4042 | 0.106 | 0.318 | 0.477 | 0.6245 | 0.848 | 1.431 | 2.2523 | 4.08 | 46.34 | 30.43 | 19.15 |
| `16020-4_000009.jpg` | 4 | 0.053 | 3363 | 0.053 | 0.371 | 0.583 | 0.6956 | 0.954 | 1.484 | 2.86 | 1.22 | 40.11 | 35.8 | 22.87 |
| `16020-4_000010.jpg` | 4 | 0.053 | 2995 | 0.159 | 0.3966 | 0.6089 | 0.7232 | 1.007 | 1.484 | 2.6732 | 0.7 | 36.43 | 37.73 | 25.14 |
| `16020-4_000013.jpg` | 4 | 0.053 | 4386 | 0.053 | 0.371 | 0.53 | 0.6685 | 0.901 | 1.484 | 2.3584 | 0.78 | 44.76 | 33.61 | 20.86 |
| `16020-4_000014.jpg` | 4 | 0.053 | 4268 | 0.106 | 0.371 | 0.53 | 0.6727 | 0.901 | 1.484 | 2.8884 | 0.91 | 44.82 | 32.54 | 21.72 |
| `18010-5-000006.jpg` | 5 | 0.060 | 4134 | 0.06 | 0.24 | 0.3 | 0.3179 | 0.36 | 0.5091 | 0.8094 | 8.93 | 85.9 | 5.18 | 0.0 |
| `18010-5_000001.jpg` | 5 | 0.060 | 2918 | 0.12 | 0.3 | 0.36 | 0.3638 | 0.42 | 0.54 | 1.4071 | 1.41 | 89.92 | 8.53 | 0.14 |
| `18010-5_000003.jpg` | 5 | 0.060 | 5046 | 0.06 | 0.3 | 0.36 | 0.3838 | 0.449 | 0.5692 | 1.2 | 1.39 | 84.3 | 14.29 | 0.02 |
| `20015-5-000044.jpg` | 5 | 0.060 | 5205 | 0.06 | 0.24 | 0.3286 | 0.3398 | 0.42 | 0.54 | 1.5 | 7.8 | 83.02 | 9.09 | 0.1 |
| `20015-5_000039.jpg` | 5 | 0.060 | 4588 | 0.0849 | 0.3 | 0.36 | 0.3749 | 0.449 | 0.5692 | 1.14 | 2.16 | 85.7 | 12.1 | 0.04 |
| `20015-5_000041.jpg` | 5 | 0.060 | 4858 | 0.18 | 0.36 | 0.42 | 0.4276 | 0.5091 | 0.6293 | 0.96 | 0.27 | 73.26 | 26.47 | 0.0 |
