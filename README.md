# LIDAR_Seg_RangeNetPP

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.segmentation` |
| Learning paradigm (method) | supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 2/2 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI object LiDAR scans, 4 classes from the 3D boxes |
| Verdict | **pass** - converged, above the reference: position prior (labels of another scan) |
| Metric | val point mIoU (4 classes) = **0.4089** (reference: chance / trivial baseline = 0.242) |
| Training loss, first 10 % → last 10 % | 0.59284 → 0.29388 |
| Compute | 0.026 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 2/2 pass |

![training loss](results/curve.png)

## Notes

RangeNet++ (Milioto et al. 2019): 2D encoder-decoder on the spherical range image, predictions returned to all points with a k-nearest-neighbour vote in range. Workshop: 64 x 512 image of the front view, small residual encoder; class IoU [0.955, 0.423, 0.233, 0.024], reference [0.919, 0.046, 0.002, 0.001]; 8000 steps, batch 8; peak VRAM 2.3 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/scene4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/scene4.py --model rangenetpp
python - <<'EOF'
import json; print(json.load(open("runs/scn4_rangenetpp/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
