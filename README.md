# Dynamic-Programing-Temporal-Retrieval-System
---
## 📦 System Overview — Frontend + Backend for AIC / Video Search Challenge

This is a unified system built for the AI Challenge 2025 (AIC25) / video search & retrieval tasks (inspired by Video Browser Showdown — VBS / KIS-style search), combining a powerful backend processing pipeline with a user-friendly frontend interface.

* The **backend** (in the “Backend-AI-Challenge” repo) handles video/keyframe data processing, feature extraction, indexing, and search logic — enabling retrieval by textual description, object detection, OCR/ASR, embeddings, object metadata, and temporal re-ranking. ([GitHub][1])
* The **frontend** (in the “AIChallenge2025_Frontend” repo) provides a rich interactive UI so users can submit queries (textual or via chatbot), browse ranked candidate videos/frames, filter by objects, inspect keyframes, play video segments, and manage submissions — offering a streamlined workflow for evaluation sessions. ([GitHub][2])

Together, these two components form a complete end-to-end system: from raw video + metadata + detection/prediction pipelines on the backend → to interactive search, review and submission on the frontend.

---

## 🔧 Purpose & Use Case

The system is designed to support **“known-item search” (KIS) tasks**: given a query (text description or visual hint) about an event or scene, the system helps users efficiently find matching video segments from a large dataset (e.g. news footage). This matches the challenge format used in the AI Challenge / VBS competitions. ([AI Challenge][3])

With this architecture, teams can:

* Run heavy video-processing, detection, embedding extraction, OCR/ASR, object detection, and more on the backend.
* Provide a responsive frontend for human-in-the-loop browsing, filtering, verification, and submission.
* Scale to large datasets with indexing, re-ranking, and efficient retrieval.
* Support both “manual search” (textual queries, object filters) and “chatbot / conversational search” modes.

---

## 🧠 What the Backend Does

Some of the core backend capabilities:

* Uses embedding models (e.g. via OpenCLIP / BEiT3) for matching textual descriptions to keyframe embeddings. ([GitHub][1])
* Extracts metadata from video and keyframes: object detection (common objects, via object-detection models), OCR (on-screen text), ASR (spoken words), scene understanding, etc. ([GitHub][1])
* Performs a “fusion + re-ranking” step: combining scores from multiple modalities (embedding similarity, object detection confidence, OCR/ASR matches, temporal continuity) to produce a unified ranked list of candidate keyframes / video segments. ([GitHub][1])
* Supports temporal re-ranking / smoothing (so that results make sense in video context — not just isolated keyframes). ([GitHub][1])
* Provides a RESTful API service (in `api/`) that the frontend can call to submit queries and get search results. ([GitHub][1])

In short: the backend abstracts away all heavy ML / video / data-processing — offering an efficient, unified search API over a large video collection.

---

## 🎯 What the Frontend Does (User Interface & UX)

On top of the backend search API, the frontend offers:

* A user-friendly UI built with React + TypeScript + Vite. ([GitHub][2])
* Multiple search modes: manual (text input + object filters), and “chatbot / conversational” mode for natural-language queries. ([GitHub][2])
* Model selection & auto-translate toggle (to accommodate different retrieval/vision models). ([GitHub][2])
* Ranked result display, with options to sort by confidence or group by video. Pagination and efficient rendering for large result sets. ([GitHub][2])
* Object-based filtering: users can filter results by detected objects (e.g. “people”, “car”, “phone”) to narrow down relevant scenes. ([GitHub][2])
* Keyframe / Video detail view: inspect frames, view the video segment, play video, inspect metadata. ([GitHub][2])
* Submission panel / workflow integration: after selecting a candidate, user can submit via the challenge’s evaluation backend (e.g. DRES), track status and feedback. ([GitHub][2])
* Support for “live broadcast feed”: if videos/queries are coming live (e.g. during evaluation), UI shows incoming results, allows quick interaction/submission — useful for real-time search tasks. ([GitHub][2])

Overall: the frontend emphasizes usability, fast interaction, and flexibility — enabling human judges or searchers to quickly scan, verify, and submit candidate video segments.

---

## 🧩 Why Combine Both — What This System Gives You

By combining a robust, feature-rich backend with a responsive, user-centered frontend, this system becomes a powerful toolkit for video retrieval challenges. Benefits:

* **Separation of concerns**: backend handles heavy computation, indexing, feature extraction; frontend handles UX.
* **Scalable search over large video corpora**: embedding-based retrieval + multi-modal fusion + indexing make retrieval efficient and accurate.
* **Flexible querying**: support for both text-based and natural-language / conversational queries, object-based filtering, multimodal inputs (via backend).
* **Human-in-the-loop validation**: users can manually inspect, filter, and verify — essential for known-item search tasks where exactness matters.
* **Real-world readiness**: suitable for competitions (like AIC / VBS), research, or internal video archives search tools.

---

[1]: https://github.com/ntmkimm/Backend-AI-Challenge "GitHub - ntmkimm/Backend-AI-Challenge: Backend for AIC25"
[2]: https://github.com/Hungquan5/AIChallenge2025_Frontend/tree/main "GitHub - Hungquan5/AIChallenge2025_Frontend"
