# Layout-Binaural Audio Dataset

Official dataset for **Binaural Audio Generation from Layouts Planned by Large Language Models** (AAAI 2027).

## Overview

Built upon FAIR-Play, the Layout-Binaural Audio Dataset provides manually annotated temporal layouts of sounding objects, including semantic categories and spatial bounding boxes, for fine-grained layout-guided binaural audio generation.

## Dataset Statistics

Statistics computed from the original annotation JSON prepared for release.

| Item | Count |
|---|---:|
| Video clips | 1,871 |
| Annotated frames | 190,625 |
| Bounding boxes | 290,378 |
| Object categories | 13 |
| Maximum objects per clip | 4 |

| Category | Bounding boxes |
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

Based on the maximum number of annotated objects per clip, 1,015 clips contain one object, 739 contain two, 69 contain three, and 48 contain four.

## Data Access

- Layout annotations: `Layout-Binaural.json` (upload pending).
- Original audio and video: [FAIR-Play](https://github.com/facebookresearch/FAIR-Play).

Only layout annotations are intended for redistribution in this repository. Obtain original audio and video separately from FAIR-Play.

## Annotation Format

The JSON is organized by sample ID and frame ID. The following is an excerpt containing one frame.

```json
{
  "000001": {
    "0001": {
      "box_name": ["piano"],
      "box_xyxy": [[34, 427, 368, 720]]
    }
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

## File Integrity

Expected SHA-256 of the original annotation file:

```
1ff484a677e0b36c12e38c3c2ed00fd7c32c1b4fab39ac76673cb155b5cdfbb5
```

## Citation

Please cite our paper, *Binaural Audio Generation from Layouts Planned by Large Language Models* (AAAI 2027), and the original FAIR-Play paper, *2.5D Visual Sound* (CVPR 2019).

## Acknowledgements

We thank the FAIR-Play authors for making the original audio-visual dataset available.

## License

The annotation license will be specified upon release. Original FAIR-Play data remain subject to their original terms.
