# SEG_Instance_Query_OneFormer

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 1).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | KITTI-MOTS test sequences (COCO car / person) |
| Verdict | **pass** - better than the trivial reference |
| Metric | AP50 (11-pt) = **0.7207** (reference: chance / trivial baseline = 0.0) |
| Compute | 0.011 GPU-h on one RTX 4090, seed 777 |


## Notes

car 0.778, pedestrian 0.663 (COCO 'car' / 'person'); boxes from predicted instance masks

## Method and Workshop deviations

See the docstring at the top of `code/infer.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/infer.py --task pano --model oneformer
python - <<'EOF'
import json; print(json.load(open("runs/pano_oneformer/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
