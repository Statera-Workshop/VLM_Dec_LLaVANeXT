# VLM_Dec_LLaVANeXT

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 1).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | KITTI-MOTS test frames, balanced yes/no questions |
| Verdict | **pass** - answers above chance |
| Metric | yes/no accuracy = **0.99** (reference: chance / trivial baseline = 0.5) |
| Compute | 0.027 GPU-h on one RTX 4090, seed 777 |


## Notes

llava-hf/llava-v1.6-mistral-7b-hf; 100 balanced questions; said yes 49

## Method and Workshop deviations

See the docstring at the top of `code/vlm.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/vlm.py --model llava_next
python - <<'EOF'
import json; print(json.load(open("runs/vlm_llava_next/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
