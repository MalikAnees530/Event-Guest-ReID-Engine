# 🛡️ Event ReID Engine: AI-Powered Guest Photo Retrieval

🤖 **Event ReID Engine** is an offline-first Person Re-Identification (ReID) service that finds every event photo of a guest from a single selfie. It was designed and built as an independent project.

[![Engine CI Status](https://github.com/MalikAnees530/Event-Guest-ReID-Engine/actions/workflows/ci.yml/badge.svg)](https://github.com/MalikAnees530/Event-Guest-ReID-Engine/actions/workflows/ci.yml)
[![License Profile](https://img.shields.io/badge/License-MIT-gold.svg)](LICENSE)
[![Ownership Profile](https://img.shields.io/badge/Ownership-Sole%20Independent%20Project-purple.svg)](#-author--creator)
[![Language Backbone](https://img.shields.io/badge/Backbone-Python%203.10%2B-darkgreen.svg)](requirements.txt)
[![Privacy Shield](https://img.shields.io/badge/Privacy-Local%20Inference-red.svg)](ARCHITECTURE.md)

Event ReID Engine operates as a zero-shot standalone AI microservice, so no model retraining or cloud processing is needed. A guest uploads one selfie and gets back the event photos they appear in, with each event kept separate by an `event_id` filter.

---

## 💎 Key Structural Features

* 🔒 **Local Inference:** All model inference runs on the host machine (GPU when available, otherwise CPU). After the model weights are downloaded on first run, no network access is needed and no biometric data leaves the host.
* 👔 **Sartorial Collapse Prevention (SCP):** Uses shoulder and hip keypoints (COCO 5, 6, 11, 12) from YOLO11n-pose to crop the upper torso. This isolates body morphology, forcing the transformer to evaluate frame structural metrics rather than clothing textures or color values—crucial for tracking identical uniform attire (e.g., traditional Saudi Arabian wedding Thobes).
* 🧬 **Dual-Vector Rank Fusion (RRF):** Blends high-fidelity 512-dimensional facial coordinate layouts (ArcFace) with dense 768-dimensional body structure maps (ViT) using a weighted rank fusion algorithm. Features a 2.5x prioritization weight on facial traits with automated fallback routing to body vectors if a profile is heavily turned or obscured.
* ⚡ **Vector Search with Qdrant:** Face and body vectors are stored in an embedded local Qdrant collection (cosine distance) and searched directly, so search never re-reads image files. No latency benchmark has been published yet.

---

## 🛠️ Technology Stack Architecture

* **Language Environment:** Python 3.10+ (Monolithic ASGI Pipeline)
* **API Framework:** FastAPI with Concurrent Async CORS Workers
* **Vector Engine:** Qdrant DB Engine (Local Multi-Tenant Storage Configuration)
* **Object Discovery:** YOLO11n-pose (Skeletal Landmark Positioning)
* **Biometric Mapping:** InsightFace Buffalo_L (512-d Facial Feature Extraction)
* **Morphology Transformer:** Meta DINOv2 vitb14 (768-d Torso Feature Extraction)

---

## 👤 Author & Creator

* 👨‍💻 **Malik Anees Ahmed** — *Sole Creator & Lead AI Engineer*
  * **Core Focus:** End-to-end mathematical modeling, deep learning pipelines optimization, multi-modal feature vector fusion engineering, and localized database graph orchestration.
  * **Project Type:** Independent project.

---

## 📄 License Governance
Released under the [MIT License](LICENSE).
