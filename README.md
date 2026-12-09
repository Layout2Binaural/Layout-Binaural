# Layout-Binaural Audio Dataset

![Dataset overview](assets/dataset-overview.svg)

## Overview

Built upon FAIR-Play, the Layout-Binaural Audio Dataset provides manually annotated temporal layouts of sounding objects, including semantic categories and spatial bounding boxes, for fine-grained layout-guided binaural audio generation.

![Illustrative temporal layouts](assets/temporal-layout.svg)

*Illustrative example of time-varying sounding-object layouts (not an actual dataset sample).*

## Dataset Statistics

| Item | Count |
|---|---:|
| Video clips | 1,871 |
| Annotated frames | 190,625 |
| Bounding boxes | 290,378 |
| Object categories | 13 |
| Maximum objects per clip | 4 |

### Category distribution

![Category distribution](assets/category-distribution.svg)

| Category | Annotations |
|---|---:|
| piano | 89,969 |
| guitar | 43,298 |
| woman | 35,723 |
| drums | 30,180 |
| cello | 22,835 |
| keyboard | 15,425 |
| trumpet | 13,186 |
| harp | 12,428 |
| ukulele | 8,914 |
| upright bass | 8,352 |
| man | 4,420 |
| banjo | 3,512 |
| tambourine | 2,136 |

### Single-source and multi-source distribution

![Single-source and multi-source distribution](assets/source-distribution.svg)

Single-source clips contain at most one annotated sounding object per frame; multi-source clips contain two or more annotated sounding objects in at least one frame.

## Data Access

- Layout annotations: [Layout-Binaural.json](https://raw.githubusercontent.com/Layout2Binaural/Dataset/main/Layout-Binaural.json) (16.54 MB).
- Original audio and video: [FAIR-Play](https://github.com/facebookresearch/FAIR-Play).

Only layout annotations are intended for redistribution in this repository. Obtain original audio and video separately from FAIR-Play.

## Annotation Format

The JSON is organized by sample ID and frame ID. The following is an excerpt containing one frame.

```json
{
  "000001": {
    "0001": {
      "box_name": [
        "piano"
      ],
      "box_xyxy": [
        [
          34,
          427,
          368,
          720
        ]
      ]
    },
    "max_num_obj": 1
  }
}
```

Each sample also includes `max_num_obj`, the maximum number of annotated objects in the sample.

- `box_name`: list of sounding object categories.
- `box_xyxy`: corresponding bounding boxes in original image pixel coordinates, using `[x_min, y_min, x_max, y_max]`.
- `max_num_obj`: maximum number of annotated objects in the sample, useful for padding and batching.

Category and bounding-box lists are aligned by index. Preserve leading zeros in sample and frame IDs. Layouts may vary over time.

## Usage

After downloading the annotation file, use Python to access frame-level layouts:

```python
import json

with open("Layout-Binaural.json", encoding="utf-8") as f:
    layouts = json.load(f)

sample = layouts["000001"]
for frame_id, frame in sample.items():
    if frame_id == "max_num_obj":
        continue
    for category, box in zip(frame["box_name"], frame["box_xyxy"]):
        print(frame_id, category, box)
```

## Acknowledgements

We thank the FAIR-Play authors for making the original audio-visual dataset available.
