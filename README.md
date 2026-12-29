# cv-model-licenses

**Can you legally ship that model?** A maintained registry of computer-vision and vision-language models with their *actual* licenses — code **and** weights, which often differ — and whether each is safe to use in closed-source commercial products.

Benchmarks tell you which model is accurate. Nothing tells you which model your company is allowed to deploy — until legal asks. This registry exists because the answer is frequently surprising:

- The most popular detection family on GitHub is **AGPL-3.0** — using it in a network service means open-sourcing your service (or buying a commercial license).
- The most-downloaded face recognition weights are **non-commercial**, even though the library's code is MIT.
- Several model families ship **different licenses per model size** — the small one is fine, the large one isn't.
- Most released weights say **nothing checkable about their training data** — and some that do were trained on research-only sets.

> **⚠️ Not legal advice.** This is an engineer's field guide, checked against primary sources. Licenses change; model cards get edited. Always confirm against the linked source before you ship, and talk to a lawyer for anything load-bearing.

## How to read the tables

| Verdict | Meaning |
|---|---|
| ✅ | Permissive code **and** weights (MIT / Apache-2.0 / BSD). Ship it. |
| ⚠️ | Conditional — copyleft (GPL/AGPL) obligations, per-size splits, restricted weights, or a paid commercial license available. Read the notes. |
| ❌ | Non-commercial / research-only terms on the code or weights. |

**When code and weights differ, the weights govern what you can ship.** A permissive repo license grants you nothing about the pretrained checkpoint — that's the single most common licensing mistake in production CV.

The **Training data** column is a third, separate axis — it says how much is *known* about the data behind the released weights, not whether the weights are licensed for your use:

| Training data | Meaning |
|---|---|
| documented | The official source names every dataset behind the released weights, and the terms of those datasets are stated or public. |
| partial | Datasets are named but their terms aren't addressed, only part of the mix is named, or "in-house" / unreleased data sits next to public sets. |
| unknown | The official source says nothing checkable about the training data. |
| — | No pretrained weights ship with the row. |

A permissive weights license does not launder the training data. "Documented" is not a verdict either — it can reveal a research-only dataset (as it does for several face models). The column exists so you know whether there is anything to check at all.

## Quick answer: closed-source product, what do I pick?

The tables below have the detail. This is the thirty-second version, drawn from the same verdicts.

| You need | Safe picks (✅) | Watch out for |
|---|---|---|
| Object detection | RF-DETR Nano–Large, RT-DETR, D-FINE, YOLOX | Ultralytics YOLO is AGPL (buy the commercial license or open your service); YOLOv7 and YOLO-World are GPL; RF-DETR XL/2XL are proprietary; Detectron2's zoo weights are CC BY-SA 3.0, so fine-tunes inherit share-alike |
| Open-vocabulary detection | Grounding DINO, OWLv2 | YOLO-World (GPL) |
| Segmentation | SAM, SAM 2, MobileSAM | FastSAM (AGPL repo, AGPL dependency) |
| Face detection and recognition | dlib (per-model notes), serengil RetinaFace / DeepFace wrappers with permissive backends | InsightFace's default weights are non-commercial even though the code is MIT; AdaFace checkpoints were trained on research-term data |
| Depth | Depth Anything V2 **Small** | Base, Large and Giant are CC-BY-NC |
| Vision-language | Qwen3-VL, GLM-4.6V, Florence-2, InternVL, Moondream, SmolVLM | Qwen2.5-VL-3B is research-terms; PaliGemma is under Gemma terms, not an OSI license; LLaVA inherits its base LLM's terms |
| OCR | PaddleOCR, EasyOCR, docTR, Tesseract | Surya's weights are free only under US$5M funding or revenue |
| Tracking | ByteTrack, BoT-SORT, Norfair, supervision | — |

*Verified column:* **2026-08-04** = checked against the linked primary source on that date. **†** = long-stable, widely documented license; the link is authoritative, but re-verify before shipping.

*Last code-license audit:* **2026-12-26** — the repository license of every GitHub-linked row was re-read through the GitHub API (38 rows). Two corrections came out of it, FastSAM and Surya, both marked in their rows. Weights terms are checked by hand against the model cards, on the date shown in each row.

*Training data column added:* **2026-12-28** — every row classified from the official model card, README or paper (never from memory), with the datasets named in the cell. Of 44 rows: 9 documented, 29 partial, 4 unknown, 2 ship no weights. The uncomfortable part: three ✅ rows — SAM, ByteTrack and timm's ImageNet weights — are permissively licensed models trained on research-only data, and no face-recognition row reaches "documented".

## Object detection

| Model | Code | Weights | Training data | Ship closed-source? | Notes | Source | Verified |
|---|---|---|---|---|---|---|---|
| Ultralytics YOLO (v5, v8, 11, 26) | AGPL-3.0 | AGPL-3.0 | documented — each model page states the set per task: COCO (detect, segment, pose), ImageNet (classify), DOTAv1 (OBB), Open Images V7 for the -oiv7 variants; dataset terms not discussed | ⚠️ | AGPL's network clause reaches services that merely *use* the model. Paid Enterprise License removes obligations. Applies to fine-tuned models too. | [ultralytics/ultralytics](https://github.com/ultralytics/ultralytics), [license page](https://www.ultralytics.com/license) | 2026-08-04 |
| RF-DETR (Nano–Large) | Apache-2.0 | Apache-2.0 | partial — only COCO is named for the released checkpoints; the DINOv2 backbone's pretraining data is not described | ✅ | The go-to license-safe YOLO alternative. **But:** XL/2XL live in [rf-detr_plus](https://github.com/roboflow/rf-detr_plus) under proprietary PML 1.0 — only Nano–Large are Apache. | [roboflow/rf-detr](https://github.com/roboflow/rf-detr) | 2026-08-04 |
| RT-DETR / RT-DETRv2 | Apache-2.0 | Apache-2.0 | documented — per-row dataset column: COCO, and Objects365 + COCO for the R18/R50/R101 rows; Objects365 is academic-use only per its download page | ✅ |  | [lyuwenyu/RT-DETR](https://github.com/lyuwenyu/RT-DETR) | † |
| D-FINE | Apache-2.0 | Apache-2.0 | documented — COCO and Objects365 per row; the README itself warns that the obj365 checkpoints may be subject to the Objects365 terms | ✅ |  | [Peterande/D-FINE](https://github.com/Peterande/D-FINE) | † |
| YOLOX | Apache-2.0 | Apache-2.0 | partial — COCO is implied by the results table and reproduction commands; no explicit "trained on" statement for the released weights | ✅ | The permissive YOLO of its generation | [Megvii-BaseDetection/YOLOX](https://github.com/Megvii-BaseDetection/YOLOX) | † |
| YOLOv7 | GPL-3.0 | GPL-3.0 | partial — COCO is implied by the results table and training commands; no explicit statement for the released weights | ⚠️ | GPL, not AGPL — no network clause, but distributing a binary that links it triggers copyleft. Code is a YOLOR / YOLOv5 descendant (the utils files are the YOLOv5 ones, copied before YOLOv5 went AGPL in April 2023), with no `import ultralytics` and no Ultralytics package in requirements.txt — so GPL-3.0 holds by origin as well as by declaration | [WongKinYiu/yolov7](https://github.com/WongKinYiu/yolov7) | 2026-12-29 |
| YOLO-NAS (SuperGradients) | Apache-2.0 | Custom Deci terms | partial — Deci's own repo names only COCO; the "COCO + Objects365 + Roboflow 100" wording appears only on third-party docs | ⚠️ | Weights carry a bespoke license, and SuperGradients is effectively unmaintained since Deci's NVIDIA acquisition — read the weights terms yourself | [Deci-AI/super-gradients](https://github.com/Deci-AI/super-gradients) | † |
| Detectron2 | Apache-2.0 | **CC BY-SA 3.0** (model zoo) | documented — every baseline states its set: COCO train2017, LVIS, Cityscapes, VOC 07+12, ImageNet backbones; dataset terms not stated | ⚠️ | The code is Apache-2.0, but the model zoo page licenses every downloadable checkpoint under CC BY-SA 3.0: commercial use is allowed with attribution, and weights fine-tuned from them must be shared under the same terms. An earlier version of this table said Apache-2.0 — corrected | [facebookresearch/detectron2](https://github.com/facebookresearch/detectron2), [MODEL_ZOO.md § License](https://github.com/facebookresearch/detectron2/blob/main/MODEL_ZOO.md#license) | 2026-12-28 |
| MMDetection | Apache-2.0 | Apache-2.0 | documented — the zoo's common settings say all models were trained on coco_2017_train; other sets named per config page | ✅ | Individual configs reproduce papers — check exotic ones | [open-mmlab/mmdetection](https://github.com/open-mmlab/mmdetection) | † |
| YOLO-World (open-vocab) | GPL-3.0 | GPL-3.0 | documented — README model table names the mix: Objects365 v1 + GoldG + CC-LiteV2 (a re-annotated CC3M subset); Objects365 is academic-use only | ⚠️ | Commercial license available from authors | [AILab-CVC/YOLO-World](https://github.com/AILab-CVC/YOLO-World/blob/master/LICENSE) | 2026-08-04 |
| Grounding DINO (open-vocab) | Apache-2.0 | Apache-2.0 | partial — Objects365, GoldG and Cap4M are named, but Cap4M is an internal pseudo-labelled web-caption set that is not public | ✅ |  | [IDEA-Research/GroundingDINO](https://github.com/IDEA-Research/GroundingDINO) | † |
| OWL-ViT / OWLv2 (open-vocab) | Apache-2.0 | Apache-2.0 | partial — v1: CLIP backbone on public image-caption data, fine-tuned on COCO + OpenImages; v2: self-trained on Google's private WebLI; HF card still carries the v1 text | ✅ |  | [google-research/scenic](https://github.com/google-research/scenic) | † |

## Face detection & recognition

| Model | Code | Weights | Training data | Ship closed-source? | Notes | Source | Verified |
|---|---|---|---|---|---|---|---|
| InsightFace (buffalo_l, antelopev2, model zoo) | MIT | **Non-commercial research only** | partial — recognition sets named per pack (WebFace600K, Glint360K, MS1MV2); SCRFD detector data unstated; MS1M was withdrawn by Microsoft in 2019 | ❌ | The classic trap: permissive library, restricted checkpoints — includes the auto-downloaded defaults. Commercial licensing via InsightFace directly. | [model zoo README](https://github.com/deepinsight/insightface/blob/master/model_zoo/README.md) | 2026-08-04 |
| AdaFace | MIT | MIT (repo releases) | partial — every checkpoint names its set (CASIA-WebFace, VGGFace2, WebFace4M/12M, MS1MV2/V3); dataset terms unaddressed, and VGGFace2 and MS1M are withdrawn | ⚠️ | Code and released checkpoints are MIT, but they're trained on research-terms datasets (MS1M/WebFace) — a gray zone many ship anyway; worth a counsel check for high-stakes use | [mk-minchul/AdaFace](https://github.com/mk-minchul/AdaFace/blob/master/LICENSE) | 2026-08-04 |
| RetinaFace (detector) | MIT (serengil impl) / MIT code (insightface impl) | Varies by weights source | partial — serengil's README names no data; the insightface original is trained on WIDER FACE, whose dataset card says CC BY-NC-ND 4.0 | ⚠️ | The insightface-distributed weights inherit the model-zoo non-commercial terms; serengil's package is MIT | [serengil/retinaface](https://github.com/serengil/retinaface) | † |
| DeepFace | MIT | Wrapped models vary | partial — README names no recognition sets and defers to each backend's licence and data terms; attribute models cite IMDB-WIKI, FairFace, FER2013 | ⚠️ | The wrapper is MIT; each backend model (VGG-Face, ArcFace, Facenet…) carries its own weight terms | [serengil/deepface](https://github.com/serengil/deepface) | † |
| dlib | Boost Software License | Per-model notes | partial — recognition model: ~3M faces, about half VGG + FaceScrub, the rest scraped; 68-landmark model: iBUG 300-W, which excludes commercial use | ✅ | Face recognition model notes permit commercial use; check [dlib-models](https://github.com/davisking/dlib-models) per file | [davisking/dlib](https://github.com/davisking/dlib) | † |

## Segmentation & depth

| Model | Code | Weights | Training data | Ship closed-source? | Notes | Source | Verified |
|---|---|---|---|---|---|---|---|
| SAM | Apache-2.0 | Apache-2.0 | documented — SA-1B, whose own licence is research-only, non-commercial (SA-1B Dataset Research License) | ✅ |  | [facebookresearch/segment-anything](https://github.com/facebookresearch/segment-anything) | † |
| SAM 2 | Apache-2.0 | Apache-2.0 | partial — SA-V (CC BY 4.0) plus a 10% SA-1B subset (research-only) and 62.9K internal licensed videos that are not released (paper §5) | ✅ |  | [facebookresearch/sam2](https://github.com/facebookresearch/sam2) | 2026-08-04 |
| MobileSAM | Apache-2.0 | Apache-2.0 | partial — distilled from SAM on 1% of SA-1B; the data's research-only terms are not addressed | ✅ |  | [ChaoningZhang/MobileSAM](https://github.com/ChaoningZhang/MobileSAM/blob/master/LICENSE) | 2026-08-04 |
| FastSAM | AGPL-3.0 | No separate weights license; the repo's AGPL terms apply | partial — trained on 2% of SA-1B; the data's research-only terms are not addressed | ⚠️ | The repo's LICENSE file has been AGPL-3.0 since November 2023 (commit "Update LICENSE to AGPL-3.0 to align with YOLOv8"); an earlier version of this table said Apache-2.0 — corrected. It also **imports the AGPL `ultralytics` package at runtime**, so the AGPL question arrives twice | [CASIA-LMC-Lab/FastSAM](https://github.com/CASIA-LMC-Lab/FastSAM/blob/main/LICENSE) | 2026-12-26 |
| Depth Anything V2 | Apache-2.0 | **Small: Apache-2.0 · Base/Large/Giant: CC-BY-NC-4.0** | partial — paper names 5 synthetic sets and 8 unlabeled real sets (incl. SA-1B, ImageNet-21K); README names none; no dataset terms discussed | ⚠️ | The textbook per-size split — only the 25M-param Small checkpoint is commercially usable | [DepthAnything/Depth-Anything-V2](https://github.com/DepthAnything/Depth-Anything-V2) | 2026-08-04 |
| DINOv2 | Apache-2.0 | Apache-2.0 | partial — LVD-142M, a curated web crawl seeded from ImageNet-22k/1k and Google Landmarks; the dataset is not released and no terms are given | ✅ | Relicensed from CC-BY-NC in 2023 — older docs still say non-commercial | [facebookresearch/dinov2](https://github.com/facebookresearch/dinov2) | † |

## Vision-language models

| Model | Code | Weights | Training data | Ship closed-source? | Notes | Source | Verified |
|---|---|---|---|---|---|---|---|
| Qwen2.5-VL | Apache-2.0 | **7B/32B: Apache-2.0 · 3B: Qwen Research · 72B: Qwen license** | partial — tech report names DataComp and PixMo alongside "proprietary data" and synthetic sets; the model card says nothing | ⚠️ | Per-size split. 3B (the edge-friendly one!) is research-terms; 72B's Qwen license allows commercial use below 100M MAU | [Qwen2.5-VL-72B card](https://huggingface.co/Qwen/Qwen2.5-VL-72B-Instruct) | 2026-08-04 |
| Florence-2 | MIT | MIT | partial — FLD-5B built from ImageNet-22k, Objects365, Open Images, Conceptual Captions and LAION; FLD-5B itself is not released and no terms discussed | ✅ |  | [microsoft/Florence-2](https://huggingface.co/microsoft/Florence-2-large) | † |
| LLaVA | Apache-2.0 | Inherits base LLM terms | partial — all sets named (LAION/CC/SBU 558K, Instruct-150K, COCO, GQA, OCR-VQA, TextVQA, VG); data README says each keeps its original licence plus OpenAI terms | ⚠️ | Weights are deltas/merges over Llama/Vicuna — the base model's license governs | [haotian-liu/LLaVA](https://github.com/haotian-liu/LLaVA) | † |
| InternVL | MIT | MIT | partial — the most detailed mix in this table (200+ named sets in the 2.5 paper) but with synthetic and "newly acquired" data; no dataset terms | ✅ |  | [OpenGVLab/InternVL](https://github.com/OpenGVLab/InternVL) | † |
| PaliGemma | Gemma Terms of Use | Gemma Terms of Use | partial — card names WebLI, CC3M-35L, VQ²A-CC3M-35L, OpenImages, WIT; WebLI is not public; no dataset terms | ⚠️ | Commercial use allowed, subject to Google's prohibited-use policy — not an OSI license | [google/paligemma](https://ai.google.dev/gemma/terms) | † |
| Moondream | Apache-2.0 | Apache-2.0 | unknown — nothing on the model card or README | ✅ |  | [vikhyat/moondream](https://github.com/vikhyat/moondream) | † |
| SmolVLM | Apache-2.0 | Apache-2.0 | partial — The Cauldron and Docmatix (MIT); Cauldron's card says each of its 50 sub-sets keeps its own licence, not tabled | ✅ |  | [HuggingFaceTB](https://huggingface.co/HuggingFaceTB) | † |
| Qwen3-VL (2B · 8B · 30B-A3B) | Apache-2.0 | Apache-2.0 | partial — report names COCO, Objects365, OpenImages, RefCOCO, PixMo, Omni3D plus 30M in-house OCR samples and 4M internal documents; card says nothing | ✅ | The whole family ships Apache-2.0 — no per-size split this time, unlike Qwen2.5-VL. Verified on the 2B, 8B and 30B-A3B Instruct cards; check any other size you pick | [Qwen/Qwen3-VL-8B-Instruct](https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct) | 2026-12-26 |
| GLM-4.6V / GLM-4.6V-Flash | MIT | MIT | partial — report names LAION, DataComp, DFN, MMC4, OmniCorpus plus 100M+ digitised books and proprietary video; card says nothing | ✅ | Both the full model and the small Flash variant carry MIT on their model cards | [zai-org/GLM-4.6V-Flash](https://huggingface.co/zai-org/GLM-4.6V-Flash) | 2026-12-26 |

## OCR

| Model | Code | Weights | Training data | Ship closed-source? | Notes | Source | Verified |
|---|---|---|---|---|---|---|---|
| PaddleOCR | Apache-2.0 | Apache-2.0 | partial — the PaddleOCR 3.0 report describes synthetic text lines, data mined from PDFs and e-books, and auto-labelled handwriting; no public dataset is named | ✅ |  | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | † |
| EasyOCR | Apache-2.0 | Apache-2.0 | unknown — README and model hub give downloads only; nothing states what the shipped recognition weights were trained on | ✅ |  | [JaidedAI/EasyOCR](https://github.com/JaidedAI/EasyOCR) | † |
| Tesseract | Apache-2.0 | Apache-2.0 | partial — LSTM models are font-rendered synthetic text from Google's langdata (Apache-2.0), ~400k lines over ~4,500 fonts for Latin; text corpora and font licences not listed | ✅ |  | [tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract) | † |
| docTR | Apache-2.0 | Apache-2.0 | unknown — docs name FUNSD and CORD as evaluation sets and give the vocabulary, but not the training data of the pretrained weights | ✅ |  | [mindee/doctr](https://github.com/mindee/doctr) | † |
| Surya | Apache-2.0 | Modified AI Pubs OpenRAIL-M | unknown — README says only "trained on diverse document images" | ⚠️ | Code (repo and the `surya-ocr` package) is Apache-2.0; the **weights** are free for research, personal use and startups under US$5M in funding or revenue, not for use that competes with the Datalab API, and paid above that — the README's License section lists each part. An earlier version of this table said US$2M — corrected Read [LICENSE](https://github.com/datalab-to/surya/blob/master/LICENSE) and the model terms | [datalab-to/surya](https://github.com/datalab-to/surya#license) | 2026-12-28 |

## Tracking & utilities

| Model | Code | Weights | Training data | Ship closed-source? | Notes | Source | Verified |
|---|---|---|---|---|---|---|---|
| ByteTrack | MIT | MIT | documented — model zoo names every set: CrowdHuman, MOT17, Cityperson, ETHZ (MOT20 model: CrowdHuman + MOT20); CrowdHuman is non-commercial research only and MOT17 is CC BY-NC-SA, so the MIT weights carry non-commercial data | ✅ |  | [FoundationVision/ByteTrack](https://github.com/FoundationVision/ByteTrack) | † |
| BoT-SORT | MIT | MIT | partial — reuses ByteTrack's detectors and trains its ReID models on MOT17 and MOT20 patches; CrowdHuman and the others behind those detectors are not mentioned | ✅ |  | [NirAharon/BoT-SORT](https://github.com/NirAharon/BoT-SORT) | † |
| Norfair | BSD-3-Clause | — | — | ✅ |  | [tryolabs/norfair](https://github.com/tryolabs/norfair) | † |
| supervision | MIT | — | — | ✅ |  | [roboflow/supervision](https://github.com/roboflow/supervision) | † |
| MediaPipe | Apache-2.0 | Apache-2.0 | partial — model cards (e.g. BlazeFace) describe Google-internal consented smartphone images with fairness breakdowns; no public dataset is named; check each task's card | ✅ |  | [google-ai-edge/mediapipe](https://github.com/google-ai-edge/mediapipe) | † |
| timm | Apache-2.0 | Mostly Apache-2.0 | documented (per weight) — each Hugging Face card names its set, e.g. ImageNet-1k for resnet50.a1_in1k; dataset terms are not restated, and ImageNet is research-use, so check per weight | ✅ | A few ported weights cite original papers' terms — check the model card for exotic backbones | [huggingface/pytorch-image-models](https://github.com/huggingface/pytorch-image-models) | † |
| OpenCV | Apache-2.0 (4.5+) | — | partial — Haar/LBP cascades: training data undocumented; opencv_zoo's YuNet is trained on WIDER FACE (CC BY-NC-ND 4.0) per its training repo, not stated on the zoo card | ✅ | `opencv_contrib` "non-free" modules (some patented algorithms) are excluded from default builds — SIFT moved to core after its patent expired | [opencv/opencv](https://github.com/opencv/opencv) | † |

## License changes worth knowing about

- **YOLOv5 went GPL-3.0 → AGPL-3.0** (2023, alongside YOLOv8) — projects that adopted it under GPL got a materially stricter license on upgrade.
- **DINOv2 weights went CC-BY-NC → Apache-2.0** (2023) — the rare change in the *permissive* direction; older blog posts still warn it's non-commercial.
- **RF-DETR split at 1.4.0** (2026) — XL/2XL detection models moved to the separate `rf-detr_plus` repo under proprietary PML 1.0; Nano–Large remain Apache-2.0 ([issue #592](https://github.com/roboflow/rf-detr/issues/592)).
- **Qwen's trajectory** — Qwen2.5-VL-32B shipped Apache-2.0 (2025) where 72B had a custom license, and newer Qwen releases have leaned further permissive; per-size checks still required.
- **FastSAM's repository went AGPL-3.0 in November 2023** ("to align with YOLOv8"); this registry listed it as Apache-2.0 until December 2026. The runtime dependency on `ultralytics` is AGPL too.
- **Detectron2's model zoo has always been CC BY-SA 3.0**, stated in the zoo's License section, while the code is Apache-2.0; this registry listed the weights as Apache-2.0 until December 2026.
- **Surya's code settled on Apache-2.0** with the OpenRAIL-M terms kept on the weights only (README License section, 2026).
- **SIFT's patent expired** (2020) — it moved from `opencv_contrib` non-free into core OpenCV; a decade of "you can't use SIFT commercially" advice went stale overnight.

## Contributing

Found an error, or a license changed? [Corrections are very welcome](CONTRIBUTING.md) — cite the primary source and quote the restrictive clause.

## License

Registry content: [CC BY 4.0](LICENSE) © Aayush Charde. The documented projects remain under their own licenses.
