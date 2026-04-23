# Session Log — 2026-04-23
**Project:** People Attributes Model — COCO Dataset Preparation  
**Working directory:** `/Users/paulrydrickpuri/Downloads/`  
**Duration context:** Single session, dataset conversion + config advisory

---

## Summary

The goal of this session was to convert an existing multi-label people attribute dataset (`training_dataset_people_attributes_model`) into COCO JSON format suitable for training on the VisionSamurai platform. The source dataset contained 4,692 person-crop images labelled with 79 attributes stored in a flat CSV. The dataset was successfully converted into a train/val/test split with per-split `annotations.json` files matching the exact COCO structure from a reference export. The session also included a full data distribution audit and a VisionSamurai training configuration recommendation for `yolov8s-cls`.

---

## What Was Built

### 1. COCO Format Converter Script
- **File:** `/Users/paulrydrickpuri/Downloads/convert_to_coco.py`
- Reads `labels.csv` (filename → space-separated integer label IDs, 0-indexed) and `attributes.txt` (79 class names, one per line)
- Reads actual image dimensions using Pillow for each image
- Randomly splits dataset 80/10/10 (train/val/test) with `random.seed(42)` for reproducibility
- Writes COCO-format `annotations.json` per split under `train/`, `val/`, `test/` subdirectories
- Copies images into their respective split directories
- **Initial version** included `bbox`, `bbox_mode`, `area` fields (detection format); updated to **classification format** (annotations contain only `id`, `image_id`, `category_id`) after user clarified this is a classification task

### 2. Converted COCO Dataset
- **Output:** `/Users/paulrydrickpuri/Downloads/(COCO)people_attributes_model/`
- Structure mirrors the reference export `(COCO)groundbunch-paul(20Apr2026-12_14_09)(pt1)`

```
(COCO)people_attributes_model/
├── train/
│   ├── *.png / *.jpg   (3,753 images)
│   └── annotations.json
├── val/
│   ├── *.png / *.jpg   (469 images)
│   └── annotations.json
└── test/
    ├── *.png / *.jpg   (470 images)
    └── annotations.json
```

**Annotation counts:**
| Split | Images | Annotations |
|---|---|---|
| train | 3,753 | 55,523 |
| val | 469 | 6,953 |
| test | 470 | 6,959 |
| **Total** | **4,692** | **69,435** |

**`annotations.json` structure (per split):**
```json
{
  "info": { "year": "2026", "version": "1", "description": "...", ... },
  "licenses": [{ "id": 1, "url": "", "name": "Unknown" }],
  "categories": [
    { "id": 0, "name": "accessoryFaceMask", "supercategory": "accessoryFaceMask" },
    ...
  ],
  "images": [
    { "id": 0, "license": 1, "file_name": "...", "height": 135, "width": 78, "date_captured": "..." }
  ],
  "annotations": [
    { "id": 0, "image_id": 0, "category_id": 3 }
  ]
}
```

---

## Key Decisions & Rationale

| Decision | Choice Made | Why |
|---|---|---|
| Annotation format | No bbox (classification only) | Source data is full-person crops — the whole image IS the subject. No localization needed. Initial version included bbox spanning full image but revised after task clarification. |
| Train/val/test split | 80 / 10 / 10 | Standard split for medium-sized datasets; 3,753 train images sufficient for fine-tuning, 469/470 enough for stable validation metrics |
| Random seed | `seed=42` | Reproducibility across re-runs |
| Category IDs | 0-indexed (0–78) | Verified from CSV: labels range 0–78 exactly, confirmed 0-indexed |
| Image filenames | Kept original | Traceability back to source camera/location encoded in filename; no need for UUID rename |
| Recommended imgsz | 320 (not 640) | Person crops are small (median 74×192px). Using 640 would mean ~9× upscaling on width — wasteful and artifact-prone. 320 covers 90.4% of images natively. |
| Data sampler | RepeatFactorTrainingSampler | Severe class imbalance confirmed by audit (hijabOrange=1 sample vs accessoryNothing=3,508) |

---

## Findings & Observations

1. **Dataset is 4,692 images with exactly 79 classes, all 0-indexed.** Label IDs span 0–78 without gaps.
2. **Each image has 11–18 labels (avg 14.8)** — this is a dense multi-label classification problem, not sparse.
3. **Image sizes are portrait-oriented person crops:** median 74×192px, max 343×673px. Width is consistently much smaller than height (narrow person silhouettes).
4. **98% of images fit within 416px on both dimensions.** All 4,692 fit within 640px.
5. **Dominant catch-all classes create false signal:**
   - `lowerBodyCasual` (id=41): 96.5% of images — nearly always true
   - `upperBodyCasual` (id=62): 96.7% of images
   - `accessoryNothing` (id=3): 74.8% of images
   These will be easy to predict but contribute little to model discriminability.
6. **7 classes have critically low sample counts (under 50 samples each):**
   - `hijabOrange` (id=33): **1 sample**
   - `hijabYellow` (id=37): **2 samples**
   - `hijabGreen` (id=31): **4 samples**
   - `footwearOther` (id=16): **6 samples**
   - `hijabPurple` (id=34): **11 samples**
   - `lowerBodyOther` (id=47): **14 samples**
   - `hijabRed` (id=35): **19 samples**
7. **`hijabBrown` (id=29) has only 35 samples** — borderline, candidate for merging into `hijabColorOther` (id=30, which has 28 samples).
8. **YOLOv8s-cls uses softmax (single-label output).** Multi-label classification requires sigmoid head. This is a platform-level concern to verify in VisionSamurai before training.
9. **Reference COCO dataset** (`groundbunch-paul`) used UUID filenames and object detection annotations with bboxes — people attributes dataset differs in task type and image structure.
10. **Total annotation density:** 69,435 annotations across 4,692 images = ~14.8 labels/image — this is consistent and shows no anomalous labelling gaps.

---

## Problems & Fixes

| Problem | Root Cause | Fix Applied |
|---|---|---|
| Initial annotations included `bbox`, `bbox_mode`, `area` fields | Started with detection format before task type was confirmed | Removed bbox fields; annotations now only have `id`, `image_id`, `category_id` |
| `rm -rf` failed on output directory | macOS `rm` without `-f` flag on non-empty dir | Used `rm -rf` (force recursive) to fully clear before regenerating |
| Python `datetime.utcnow()` deprecation warning | Python 3.12+ deprecates `utcnow()` | Non-breaking warning only; functional output unaffected (fix: use `datetime.now(datetime.UTC)`) |
| `yolov26` — unrecognized model name | User typo | Clarified as `yolov8s-cls`; confirmed VisionSamurai supports YOLOv8 variants |

---

## ML / Training Config

Recommended config for `yolov8s-cls` on People Attributes dataset on VisionSamurai:

```
PROJECT : People Attributes Model
TASK    : Image Classification (multi-label)
MODEL   : yolov8s-cls
DATASET : 4,692 images | 79 classes | ~880 annotations/class avg

▸ MODEL
  Architecture : yolov8s-cls
  Fine-Tune    : ✅ Yes (ImageNet pretrained)

▸ DATA SETTINGS
  Input Shape  : 320    ← NOT 640; person crops are small (median 74×192px)
  Batch Size   : 32     ← can increase due to smaller imgsz

▸ TRAINING SETTINGS
  Base LR  : 0.001
  Epochs   : 200
  Patience : 20

▸ SOLVER SETTINGS
  Warmup Epochs       : 5
  Evaluation Interval : 10
  Event Interval      : 5
  Checkpoint Interval : 10

▸ OPTIMIZER
  Type              : SGD
  Weight Decay      : 0.0001
  Nesterov Momentum : ✅
  Gradient Clipping : ☐

▸ LR SCHEDULER
  Type             : WarmupMultiStepLR
  Scheduler Steps  : [80, 140]
  Final LR         : 0

▸ DATA SAMPLING
  Sampler : RepeatFactorTrainingSampler

▸ AUGMENTATION
  ✅ Brightness  (0.8–1.2, 50%)   ✅ Contrast    (0.8–1.2, 50%)
  ✅ Saturation  (0.8–1.2, 50%)   ✅ HSV         (±5/±15/±15, 50%)
  ✅ Flip L/R    (50%)            ✅ Rotation    (0°–15°, 40%)
  ✅ Blur        (0.1–1.5, 40%)   ✅ Dropout     (0.05–0.10, 30%)
  ✅ Gray        (20%)            ✅ Shadow      (40%)
  ✅ Lighting    (40%)
  ☐  Rain  ☐  Fog  ☐  Snow  ☐  Perspective  ☐  Gravel
```

**Rationale:** Medium dataset (3,753 train) with 79 classes needs moderate LR and 200 epochs. `imgsz=320` chosen because 90.4% of images fit natively within 320px — using 640 would upscale median-sized images ~9× on width, wasting compute. Blur, Shadow, and Lighting augmentations mimic real surveillance camera conditions (outdoor CCTV footage). Perspective avoided as it distorts full-body crops and corrupts clothing/attribute signals.

---

## Files Created / Modified

| File | Location | Purpose |
|---|---|---|
| `convert_to_coco.py` | `/Users/paulrydrickpuri/Downloads/` | Converts source dataset to COCO classification format |
| `train/annotations.json` | `(COCO)people_attributes_model/train/` | COCO annotations for training split (3,753 images, 55,523 annotations) |
| `val/annotations.json` | `(COCO)people_attributes_model/val/` | COCO annotations for validation split (469 images, 6,953 annotations) |
| `test/annotations.json` | `(COCO)people_attributes_model/test/` | COCO annotations for test split (470 images, 6,959 annotations) |
| Copied images | Each split subdirectory | 4,692 person crop images (.jpg / .png) distributed across train/val/test |

---

## Next Steps / Open Questions

- [ ] **Verify multi-label support in VisionSamurai** — `yolov8s-cls` uses softmax by default; confirm the platform uses sigmoid head for multi-label classification
- [ ] **Drop or merge low-count hijab colour classes** before training: `hijabOrange`(1), `hijabYellow`(2), `hijabGreen`(4), `footwearOther`(6), `hijabPurple`(11), `lowerBodyOther`(14), `hijabRed`(19) — consider merging all into their respective `*ColorOther` categories
- [ ] **Re-run `convert_to_coco.py`** after cleaning labels to regenerate dataset with reduced class count
- [ ] **Upload converted dataset to VisionSamurai** and create a new dataset version
- [ ] **Launch training run** with recommended config above
- [ ] **Monitor per-class AP** on validation set — especially for minority hijab colour classes
- [ ] Fix Python deprecation warning in script: replace `datetime.utcnow()` with `datetime.now(datetime.UTC)`

---

## Session Metadata
- **Date:** 2026-04-23
- **Model:** Claude (claude-sonnet-4-6)
- **Working directory:** `/Users/paulrydrickpuri/Downloads/`
- **Key packages used:** Python 3, Pillow 12.1.1, csv, json, shutil, random
- **Platform target:** VisionSamurai (app.visionsamur.ai)
- **GitHub repo:** https://github.com/PaulrydrickPuri/personattribute
