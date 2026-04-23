# People Attributes Model

> Multi-label pedestrian attribute recognition model trained on KL street surveillance footage — 79 attributes across accessories, clothing, hair, and demographics.

---

## Project Overview

This project builds a multi-label image classification model to recognize up to 79 people attributes from person-crop images captured by CCTV cameras across Kuala Lumpur. Attributes include clothing colour and style, accessories, footwear, hair, hijab, and demographic signals. The model targets deployment via the VisionSamurai platform using `yolov8s-cls`.

---

## Progress

| Date | Session | What Was Done |
|---|---|---|
| 2026-04-23 | [people-attributes-coco-conversion](sessions/2026-04-23_people-attributes-coco-conversion.md) | Converted source dataset to COCO format, ran data distribution audit, received full training config recommendation |

---

## Dataset

| Item | Detail |
|---|---|
| Type | Image Classification (multi-label) |
| Images | 4,692 person-crop images (.jpg / .png) |
| Classes | 79 people attributes |
| Format | COCO JSON (classification — no bounding boxes) |
| Split | train: 3,753 / val: 469 / test: 470 (80/10/10) |
| Avg labels/image | 14.8 |
| Source | CCTV footage, KL street locations |

---

## Model

| Item | Detail |
|---|---|
| Architecture | yolov8s-cls |
| Task | Multi-label Image Classification |
| Status | Dataset prepared — training not yet started |
| Platform | VisionSamurai (app.visionsamur.ai) |
| Recommended imgsz | 320 |

---

## Class Map

| ID | Class | Notes |
|---|---|---|
| 0 | accessoryFaceMask | 234 samples (5.0%) |
| 1 | accessoryHairBand | 218 samples (4.6%) |
| 2 | accessoryHat | 428 samples (9.1%) |
| 3 | accessoryNothing | 3,508 samples (74.8%) — dominant |
| 4 | accessoryOther | 215 samples (4.6%) |
| 5 | accessorySunglasses | 126 samples (2.7%) |
| 6 | carryingBackpack | 516 samples (11.0%) |
| 7 | carryingMessengerBag | 991 samples (21.1%) |
| 8 | carryingNothing | 2,576 samples (54.9%) |
| 9 | carryingOther | 552 samples (11.8%) |
| 10 | carryingPlasticBags | 370 samples (7.9%) |
| 11 | footwearBlack | 2,507 samples (53.4%) |
| 12 | footwearBrown | 255 samples (5.4%) |
| 13 | footwearColorOther | 253 samples (5.4%) |
| 14 | footwearGrey | 175 samples (3.7%) |
| 15 | footwearLeatherShoes | 385 samples (8.2%) |
| 16 | footwearOther | **6 samples** ⚠️ drop/merge |
| 17 | footwearSandals | 1,016 samples (21.7%) |
| 18 | footwearShoes | 416 samples (8.9%) |
| 19 | footwearSneakers | 2,816 samples (60.0%) |
| 20 | footwearWhite | 1,454 samples (31.0%) |
| 21 | hairBald | 340 samples (7.2%) |
| 22 | hairBlack | 3,106 samples (66.2%) |
| 23 | hairBrown | 145 samples (3.1%) |
| 24 | hairColorOther | 86 samples (1.8%) |
| 25 | hairGrey | 247 samples (5.3%) |
| 26 | hairLong | 648 samples (13.8%) |
| 27 | hairShort | 2,911 samples (62.0%) |
| 28 | hijabBlack | 142 samples (3.0%) |
| 29 | hijabBrown | 35 samples (0.7%) ⚠️ low |
| 30 | hijabColorOther | 28 samples (0.6%) |
| 31 | hijabGreen | **4 samples** ⚠️ drop/merge |
| 32 | hijabGrey | 178 samples (3.8%) |
| 33 | hijabOrange | **1 sample** ⚠️ drop/merge |
| 34 | hijabPurple | **11 samples** ⚠️ drop/merge |
| 35 | hijabRed | **19 samples** ⚠️ drop/merge |
| 36 | hijabWhite | 299 samples (6.4%) |
| 37 | hijabYellow | **2 samples** ⚠️ drop/merge |
| 38 | lowerBodyBlack | 2,144 samples (45.7%) |
| 39 | lowerBodyBlue | 1,209 samples (25.8%) |
| 40 | lowerBodyBrown | 272 samples (5.8%) |
| 41 | lowerBodyCasual | 4,529 samples (96.5%) — catch-all |
| 42 | lowerBodyColorOther | 281 samples (6.0%) |
| 43 | lowerBodyFormal | 163 samples (3.5%) |
| 44 | lowerBodyGrey | 423 samples (9.0%) |
| 45 | lowerBodyJeans | 1,089 samples (23.2%) |
| 46 | lowerBodyLongSkirt | 557 samples (11.9%) |
| 47 | lowerBodyOther | **14 samples** ⚠️ drop/merge |
| 48 | lowerBodyShortSkirt | 128 samples (2.7%) |
| 49 | lowerBodyShorts | 743 samples (15.8%) |
| 50 | lowerBodyTrousers | 2,156 samples (46.0%) |
| 51 | lowerBodyWhite | 342 samples (7.3%) |
| 52 | personalFemale | 1,679 samples (35.8%) |
| 53 | personalLarger60 | 277 samples (5.9%) |
| 54 | personalLess15 | 132 samples (2.8%) |
| 55 | personalLess30 | 1,448 samples (30.9%) |
| 56 | personalLess45 | 2,121 samples (45.2%) |
| 57 | personalLess60 | 719 samples (15.3%) |
| 58 | personalMale | 3,012 samples (64.2%) |
| 59 | upperBodyBlack | 1,241 samples (26.4%) |
| 60 | upperBodyBlue | 635 samples (13.5%) |
| 61 | upperBodyBrown | 230 samples (4.9%) |
| 62 | upperBodyCasual | 4,537 samples (96.7%) — catch-all |
| 63 | upperBodyColorOther | 364 samples (7.8%) |
| 64 | upperBodyFormal | 156 samples (3.3%) |
| 65 | upperBodyGreen | 186 samples (4.0%) |
| 66 | upperBodyGrey | 318 samples (6.8%) |
| 67 | upperBodyJacket | 294 samples (6.3%) |
| 68 | upperBodyLogo | 185 samples (3.9%) |
| 69 | upperBodyLongSleeve | 1,668 samples (35.5%) |
| 70 | upperBodyNoSleeve | 132 samples (2.8%) |
| 71 | upperBodyOther | 1,648 samples (35.1%) |
| 72 | upperBodyPink | 183 samples (3.9%) |
| 73 | upperBodyRed | 294 samples (6.3%) |
| 74 | upperBodyShortSleeve | 2,825 samples (60.2%) |
| 75 | upperBodyStripes | 237 samples (5.1%) |
| 76 | upperBodyTshirt | 2,410 samples (51.4%) |
| 77 | upperBodyWhite | 1,093 samples (23.3%) |
| 78 | upperBodyYellow | 142 samples (3.0%) |

---

## Key Files

| File | Purpose |
|---|---|
| `sessions/` | Per-session progress logs |
| `PROGRESS.md` | Session index |
| `convert_to_coco.py` | Dataset conversion script (local: `/Users/paulrydrickpuri/Downloads/`) |

---

## Tech Stack
- Python 3 + Pillow 12.1.1
- COCO JSON format
- YOLOv8s-cls (VisionSamurai platform)
- Dataset: 4,692 KL CCTV person crops

---

## Next Steps
- [ ] Verify multi-label (sigmoid) support in VisionSamurai for yolov8s-cls
- [ ] Drop/merge hijab colour classes with < 20 samples into `hijabColorOther`
- [ ] Re-run `convert_to_coco.py` after label cleanup
- [ ] Upload converted dataset to VisionSamurai and create dataset version
- [ ] Launch training with recommended config (imgsz=320, batch=32, epochs=200)
- [ ] Monitor per-class AP on validation — especially minority classes

---

*Generated by [session-github-journal](https://github.com/PaulrydrickPuri/personattribute) — Claude Code skill*
