<p align="center">
  <img src="media/banner.png" alt="Retina: label, train and deploy computer-vision models on your own GPU" width="100%">
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white">
  <img alt="YOLO" src="https://img.shields.io/badge/Ultralytics-YOLO11-111F68">
  <img alt="SAM" src="https://img.shields.io/badge/Segment%20Anything-SAM-7C3AED">
  <img alt="CUDA" src="https://img.shields.io/badge/GPU-CUDA-76B900?logo=nvidia&logoColor=white">
</p>

**Retina** is a self-hosted, no-code platform for computer vision that I designed and built end to end: label images,
train YOLO models on your own GPU, see exactly where a model fails, test it live, and export it for edge devices.

<p align="center">
  <img src="media/preview.gif" alt="Live pill counting, one-click Magic labelling, and tracing a crack with a dragged box" width="520"><br>
  <b>▶ Watch the demo:</b> <a href="media/retina_demo_square.mp4">1-minute cut</a> · <a href="media/retina_demo.mp4">full 80-second tour</a>
</p>

> **About this repository.** This is the public showcase: what Retina does, how it works and what it looks like.
> The source code is kept in a private repository. If you are a recruiter, hiring manager or potential collaborator
> and would like a code walkthrough or read access, open an issue here or message me on LinkedIn.

## Highlights

- **Magic labelling:** click an object and Segment Anything traces it as a box, outline or rotated box. Thin objects such as cracks are better served by a dragged box, so both work.
- **Label by text:** no model yet? Type "person" or "parcel" and YOLO-World + SAM find and outline them.
- **Distributed training:** YOLO11 / YOLOv8 on GPU workers (local or cloud) over a small HTTP job protocol, with live metrics and automatic recovery when a worker disappears.
- **Evaluation that explains itself:** per-class accuracy, a confusion matrix at the deployment threshold, the recommended confidence threshold, speed and model size.
- **Images to review:** the model's actual mistakes, labels vs predictions. For each one you record who was wrong, the label or the model, and label fixes are linked to that decision.
- **Data lineage:** every training run freezes its exact images, split and labels into a dataset version with a SHA-256 fingerprint. Each model shows the version it learned from, what has changed since, and can be re-scored on its original data or today's labels.
- **AI check:** a vision-language model (CLIP) indexes every image on your GPU. Search the dataset by text or find similar images, catch duplicate photos split across train and val, and get a second opinion on every label's consistency, all without images leaving the machine.
- **Live test:** webcam or video in the browser, detections drawn in real time.
- **Edge export:** ONNX, TensorRT, OpenVINO, NCNN, TFLite and a Hailo-8 compile bundle.

## Screenshots

<p align="center"><img src="media/projects.png" alt="Projects overview" width="100%"></p>

<table>
  <tr>
    <td width="50%"><img src="media/label.png" alt="Labelling editor"><br><b>Label</b>: boxes, outlines and rotated boxes, hotkeys, review of auto-labels.</td>
    <td width="50%"><img src="media/train.png" alt="Training dashboard"><br><b>Train</b>: live mAP, precision, recall and loss per epoch, with a plain-language verdict.</td>
  </tr>
  <tr>
    <td width="50%"><img src="media/autolabel.png" alt="Auto-labelling"><br><b>Auto-label</b>: with your own model, or by text prompt (YOLO-World + SAM).</td>
    <td width="50%"><img src="media/export.png" alt="Models and export"><br><b>Test & deploy</b>: versions, test on any image, export for edge devices.</td>
  </tr>
</table>

<p align="center"><img src="media/evaluate.png" alt="Evaluation" width="100%"><br>
<b>Evaluate</b>: recommended threshold, speed, size, per-class accuracy and a confusion matrix at the deployment threshold.</p>

<p align="center"><img src="media/gallery.png" alt="Images to review" width="100%"><br>
<b>Images to review</b>: labels in white, predictions dashed (green correct, red false alarm, amber wrong class).</p>

### AI check

A vision-language model (CLIP) runs on the GPU worker, on your own machine. It suggests; a person decides.

<table>
  <tr>
    <td width="50%"><img src="media/ai_search.png" alt="Search images by text"><br><b>Find images by description</b>, or images similar to the one you are labelling, to label more of what the model gets wrong.</td>
    <td width="50%"><img src="media/ai_duplicates.png" alt="Near-duplicate frames split across train and val"><br><b>Duplicates and leakage</b>: here 18 frames of one scene were split across train and val, so the model was partly tested on copies of its training images. New training runs keep each group together.</td>
  </tr>
</table>

<p align="center"><img src="media/ai_labels.png" alt="Label consistency check" width="100%"><br>
<b>Label consistency</b>: every label is compared with how the rest of its class looks; outliers go to review with a hint of what they resemble.
On the pill example it caught 4 of 4 planted boxes on background, but only 1 of 5 half-shifted boxes (the model-based "Images to review" catches those), and most other flags were real but unusual-looking pills.</p>

### Data lineage and review

When the model and a label disagree, someone has to decide which one is wrong, and later you need to know which
labels a model actually saw. Retina keeps that record.

<p align="center"><img src="media/review.png" alt="Images to review with label wrong / model wrong / unsure decisions" width="100%"><br>
<b>Decide who was wrong</b>: "Label wrong" opens the editor and links the fix to the decision; "Model wrong" confirms the label.</p>

<table>
  <tr>
    <td width="50%"><img src="media/lineage.png" alt="Model trained on dataset v1"><br><b>Lineage</b>: the dataset version and fingerprint a model trained on, and whether labels changed since. Download that exact data with a script that verifies the hash.</td>
    <td width="50%"><img src="media/rescore.png" alt="Evaluation history on training data and current labels"><br><b>Re-score</b>: on the frozen training data (reproducible) or on today's labels for the same images, side by side.</td>
  </tr>
  <tr>
    <td width="50%"><img src="media/history.png" alt="History page with dataset versions"><br><b>History</b>: every dataset version, which models used it and what changed since; plus the review decision log and all label changes.</td>
    <td width="50%" align="center"><img src="media/label_history.png" alt="Label history of one image" width="62%"><br><b>Label history</b>: every edit is appended, never overwritten. Preview an earlier state on the image and restore it.</td>
  </tr>
</table>

<table>
  <tr>
    <td width="58%"><img src="media/magic.png" alt="Magic labelling"><br><b>Magic labelling</b>: one click, Segment Anything traces it.</td>
    <td width="42%"><img src="media/live.png" alt="Live test"><br><b>Live test</b>: each frame drawn with its own detections.</td>
  </tr>
</table>

## Example projects

One click creates a ready-to-explore project from a small public dataset, with a trained model, images left for the
Magic tool and a demo video for the Live test.

<p align="center"><img src="media/examples.png" alt="Example projects" width="100%"></p>

<table>
  <tr><th></th><th>Pill inspection</th><th>Parcel picking</th><th>Crack inspection</th></tr>
  <tr><td><b>Magic</b></td>
    <td><img src="media/ex_pills_magic.png" alt="One click on a pill gives a box"><br>One click → box</td>
    <td><img src="media/ex_parcels_magic.png" alt="One click on a parcel gives a rotated box"><br>One click → rotated box</td>
    <td><img src="media/ex_cracks_magic.png" alt="A dragged box traces a crack"><br>Drag a box → crack outline</td></tr>
  <tr><td><b>Live</b></td>
    <td><img src="media/ex_pills_live.png" alt="Pills counted live"><br>Pills counted live</td>
    <td><img src="media/ex_parcels_live.png" alt="Parcels with rotated boxes"><br>Parcels on a conveyor</td>
    <td>See the demo video</td></tr>
</table>

<p align="center"><img src="media/ex_pills_review.png" alt="Images to review for the pill model" width="100%"><br>
A coin and a bottle cap taken for pills: exactly the images to label more of before retraining.</p>

| Example | Use case | Result after a 15-epoch run on a GTX 1650 |
|---|---|---|
| Pill inspection | Pharma QC: find and count pills | 94% mAP50 |
| Parcel picking | Logistics robotics: position and angle of each parcel | 69% mAP50 |
| Crack inspection | Infrastructure: trace cracks in walls and roads | 54% box / 20% outline mAP50 (thin cracks are hard) |

## Features

| Area | What you can do |
|---|---|
| **Projects** | Object detection (boxes), instance segmentation (outlines) or rotated boxes (OBB: position + angle) |
| **Dataset** | Drag-and-drop upload, folders, status filters, bulk actions, export as COCO / YOLO / Pascal VOC |
| **Labelling** | **Magic tool**: click an object, or drag a box around thin ones, and SAM (Segment Anything) traces it as an outline, box or rotated box; more clicks refine, Alt+click excludes. Plus box, polygon and rotated-box tools, zoom/pan, move/reshape, hotkeys for classes and tools, "no objects" images as negatives |
| **Classes** | Add, rename, recolour, merge, delete |
| **Auto-labelling** | Label new images with your own trained model, or with **text prompts** (YOLO-World) + **SAM** outlines when you have no model yet. Results go to a review queue and are not trained on until a person accepts them |
| **Augmentation** | Presets (light / standard / heavy / top-down) or per-setting sliders, with a visual preview |
| **Training** | YOLO11 / YOLOv8 in sizes nano → extra-large, pretrained or continued from your last version, early stopping, live mAP / precision / recall / loss charts, cancel (keeps best epoch), plain-language verdict and advice |
| **Compute** | Training runs on **workers**: one on the local PC, any number on cloud GPUs. Pick "any", "local only" or "cloud only" per run. Jobs whose worker disappears are re-queued automatically |
| **Models** | Version history with metrics, keep/delete, download `.pt`, test on any image (starts at the recommended threshold) |
| **Evaluation** | Computed after every training run (or on demand for older versions): per-class AP50 / AP50-95 / precision / recall and object counts, the weakest class, a confusion matrix at the recommended threshold (correct, confused, missed, false alarms), the best confidence threshold by F1, precision–recall and threshold curves, time per image (preprocess / inference / postprocess, FPS), parameters, GFLOPs and file size |
| **Images to review** | Per-image error analysis at the recommended threshold: the worst validation images with labels vs predictions (correct, false alarm, wrong class) and missed objects, filterable. For each image you record **who was wrong**: *label wrong* (opens the editor; the fix is linked to the decision), *model wrong* or *unsure* |
| **AI check** | CLIP (vision-language model) indexes every image on the worker GPU. **Search by text** or find **similar images**; detect **identical and near-duplicate images** and copies split across train and val (training snapshots keep each group in one split); **label consistency** flags labels that look unlike the rest of their class, decided in the same review flow as model disagreements |
| **Dataset versions** | Starting a training run **freezes the data**: every image (id + file SHA-256), its split and its labels, hashed into one SHA-256. Each model shows the version it trained on and what has changed in the labels since. Any version downloads with a manifest and a script that verifies the hash. Deleted images are kept by hash so old versions stay rebuildable |
| **Re-scoring** | Score a model again on its **exact training data** (reproducible) or on **today's labels** for the same validation images, and compare both in the evaluation history |
| **Label history** | Every change to an image's labels (editor, review fix, auto-label, bulk action, class merge or delete, restore) is appended with author and note. Preview any earlier state on the image and restore it. A **History** page lists dataset versions, the review decision log and all label changes |
| **Live test** | Webcam or video file in the browser, detections drawn live with end-to-end FPS, model time and per-class counts |
| **Export** | ONNX (+ sample inference script), NVIDIA TensorRT bundle (build + GPU-check scripts; also builds an engine when the worker has TensorRT), OpenVINO, NCNN, TFLite, Hailo-8 bundle (ONNX + calibration images + Model Zoo compile script) |

## How it works

**Components.** One API, any number of GPU workers, everything stored on local disk.

```mermaid
flowchart TB
  subgraph UI["Browser: React + TypeScript"]
    direction LR
    P1["Dataset · Classes · Label<br/>SVG editor + Magic tool"]
    P2["Auto-label · Train<br/>live charts"]
    P3["Test & deploy<br/>evaluation · live camera"]
    P4["AI check · History"]
  end

  subgraph RT["API: FastAPI endpoints"]
      direction LR
      R1["Projects & labels"]
      R2["Jobs: train · evaluate<br/>export · auto-label"]
      R3["Lineage · label history<br/>reviews"]
      R4["AI check: search<br/>duplicates · label report"]
  end
  subgraph CORE["API core"]
      direction LR
      V["Versioning<br/>snapshots · SHA-256 · revisions"]
      CPU["Quick models on CPU<br/>SAM clicks · YOLO test · CLIP text"]
      Q[["Job queue<br/>atomic claim · stale requeue"]]
      WP["Worker protocol<br/>claim · dataset · progress · artifact · finish"]
  end

  subgraph ST["Local disk: data/"]
    direction LR
    DB[("SQLite<br/>projects · images · labels · jobs<br/>model versions · dataset versions<br/>label revisions · review decisions")]
    IMG[("Images<br/>deleted ones kept by hash")]
    ART[("Artifacts<br/>weights · exports · CLIP index")]
  end

  subgraph WK["GPU workers: this PC or cloud (Docker)"]
    direction LR
    H["Jobs: train · evaluate · export<br/>autolabel · zero-shot label<br/>embed · label_check"]
    M["YOLO11 / v8 · YOLO-World<br/>SAM · CLIP"]
    H --- M
  end

  UI -- "REST /api" --> RT
  RT --> CORE
  CORE --> ST
  WK -- "HTTP + worker token" --> CORE
```

- **API**: stores images on disk and metadata in SQLite. Heavy work never runs inside a request;
  it becomes a job in a queue. Quick, interactive models (Magic tool clicks, test predictions, the CLIP text encoder for
  search) run on CPU in the API, so they never compete with a training run for a single GPU.
- **Workers**: claim jobs over HTTP with a shared token, download what the job needs, and
  upload results. No shared disk or database, so the same worker runs on this PC or a rented cloud GPU. Claims are
  atomic, so many workers can share one queue, and a job whose worker goes silent is re-queued automatically.
- **Versioning**: starting a training run freezes the data as a dataset version (every image's file hash, split and
  labels, hashed with SHA-256). Label edits are appended to a history, never overwritten; deleted images are kept by hash.
- **AI check**: the worker turns every image into a CLIP vector (the index); search, duplicate detection and the label
  consistency check all use it.
- **Frontend**: React + TypeScript with no UI or chart libraries; the labelling editor and charts are plain SVG and canvas.

**A training run, step by step.**

```mermaid
sequenceDiagram
  autonumber
  participant U as Browser
  participant A as API
  participant D as SQLite + disk
  participant W as GPU worker
  U->>A: Start training
  A->>D: Freeze dataset version: images, split, labels, SHA-256
  Note over A,D: Duplicate groups stay in one split. Later label edits do not leak into this run.
  A->>D: Queue the job, linked to that version
  W->>A: claim (with the job kinds it can run)
  A-->>W: job
  W->>A: download dataset.zip
  A-->>W: built from the frozen manifest
  loop every epoch
    W->>A: progress: one metrics row (also the heartbeat)
    A-->>W: cancel or carry on
  end
  W->>A: upload best.pt and evaluation details
  W->>A: finish
  A->>D: New model version, linked to its dataset version
  U->>A: Later: re-score on the training data or on today's labels
```

**The data-quality loop.** Every disagreement ends in a logged decision, and every fix lands in the label history and the next dataset version.

```mermaid
flowchart LR
  L["Label<br/>manual · Magic · auto-label"] --> T["Train<br/>freezes a dataset version"]
  T --> E["Images to review<br/>model vs label"]
  L --> C["AI check<br/>duplicates · label consistency"]
  E --> D{"Who was wrong?"}
  C --> D
  D -- "label wrong" --> F["Fix in the editor<br/>linked to the decision"]
  D -- "label is fine" --> K["Decision logged"]
  F --> H["Label history<br/>append-only"]
  H --> T
```

## How Retina compares

Commercial and open-source tools cover the same ground, most of them with far more polish, team features and scale.
Retina's niche is **everything on your own machine, end to end, in readable code**. Snapshot from the vendors' own
pages, December 2026; plans and features change often, so check the linked pages before deciding.

| | **Retina** | [Roboflow](https://roboflow.com) | [Ultralytics Platform](https://docs.ultralytics.com/platform/) | [CVAT](https://www.cvat.ai) | [Label Studio](https://labelstud.io) |
|---|---|---|---|---|---|
| **What it is** | Self-hosted label → train → evaluate → export | Cloud platform: label, train, deploy | Cloud platform: annotate, train, export, deploy | Labelling tool | Labelling tool |
| **Where your images live** | Only on your machine | Roboflow cloud (inference can be self-hosted) | Ultralytics cloud; Enterprise "On Premise" keeps images on a local worker | Self-hosted or cloud | Self-hosted or cloud |
| **Cost** | Free; your own hardware | Free tier with 10 credits/month; paid credits and plans ([pricing](https://roboflow.com/pricing)) | Free with signup credit; Pro about $29–30 per seat per month ([billing](https://docs.ultralytics.com/platform/account/billing)) | Open source; cloud plans from about $23/month | Open source; paid cloud and enterprise editions |
| **AI-assisted labelling** | SAM click or box (Magic), text prompts (YOLO-World + SAM), your own model | SAM 3 Smart Select, batch Auto Label with SAM 3 or a trained model ([docs](https://docs.roboflow.com/datasets/annotate/annotate/ai-labeling)) | SAM Smart Annotation on cloud datasets, not on On Premise datasets ([docs](https://docs.ultralytics.com/platform/data/annotation)) | SAM 2 / SAM 3; built in on paid cloud plans, self-hosted via your own model functions | SAM / SAM 2 through the ML backend (points and rectangles) ([tutorial](https://labelstud.io/tutorials/segment_anything_model)) |
| **Training** | YOLO11 / YOLOv8 on your GPU or any cloud GPU running the worker | Hosted training (RF-DETR, YOLO) | 20+ cloud GPU types, or local training that streams metrics to the platform | No (labelling only) | Not built in (ML-backend hooks) |
| **Evaluation** | Per-class metrics, confusion matrix at the recommended threshold, PR / F1 curves, worst-images gallery with logged "label wrong / model wrong" decisions |
| **Data lineage** | Every model tied to a hashed, downloadable dataset version; per-image label history; re-score on training data or current labels |
| **Dataset search and QA** | Text and similar-image search, duplicate and train/val leakage detection, label-consistency check (CLIP, local) | Model evaluation with a confusion matrix at the optimal threshold ([docs](https://docs.roboflow.com/models/evaluate/evaluate-trained-models)) | Training metrics and validation results | – | – |
| **Export / deploy** | ONNX, TensorRT, OpenVINO, NCNN, TFLite, Hailo bundle; in-browser camera and video test | 40+ dataset formats; hosted API and self-hosted Inference | About 17–24 model formats (sources differ); deployment | Dataset formats | Dataset formats |
| **Teams and scale** | Single user | Workspaces, collaboration | Seats, teams | Teams, review workflows | Teams |
| **Source** | Private, available on request (built on AGPL-3.0 Ultralytics) | Platform closed; Inference and Supervision libraries open | Platform closed; YOLO library AGPL-3.0 | Open source | Open source |

Notes: Roboflow states that commercial self-hosted use of YOLO models needs its Enterprise add-on. CVAT's
built-in SAM 2 / SAM 3 auto-labelling is part of its paid cloud plans, while self-hosted CVAT can plug in models
as auto-annotation functions. Neither labelling tool trains models.

**When to use what**
- **Roboflow or Ultralytics Platform:** a team that wants managed GPUs, hosted APIs and support, and is fine with images in the cloud.
- **CVAT or Label Studio:** large labelling projects with many annotators, feeding your own training pipeline.
- **Retina:** data that must stay on-site (factories, medical), training on hardware you already own, or a codebase you want to understand and change.

## Tech stack

Python · FastAPI · SQLAlchemy · PyTorch / CUDA · Ultralytics YOLO11 · Segment Anything (MobileSAM) · YOLO-World · CLIP ·
OpenCV · React 18 · TypeScript · Vite · Playwright (UI tests and demo recording) · Docker (cloud worker)

## Credits and licences

- Pill images: Ultralytics *medical-pills* dataset (AGPL-3.0).
- Parcel images: *factory_package* on Roboflow Universe, revised by Ultralytics as *package-seg* (CC BY 4.0).
- Bus and football photos: Ultralytics sample images (AGPL-3.0).
- The crack image is procedurally generated for this showcase.
- Built on [Ultralytics YOLO](https://github.com/ultralytics/ultralytics), [Segment Anything](https://segment-anything.com) and [OpenAI CLIP](https://github.com/openai/CLIP) (MIT).

© 2026 harshasanthapur. The text, screenshots and videos in this repository are shared for viewing only; all rights
reserved. Third-party images remain under their own licences above.
