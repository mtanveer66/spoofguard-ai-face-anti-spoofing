# SpoofGuard — AI Face Anti-Spoofing Detection

<!-- recruiter-snapshot:start -->
## Recruiter Snapshot

**What this shows:** Real-time face anti-spoofing and liveness-detection dashboard for presentation attack detection workflows.

**My role / team role:** Prepared the real-time detection UX, WebSocket/dashboard story, thresholding workflow, and computer-vision case study.

**Public proof:** Screenshots show idle state, live detection, full operator dashboard, and responsive mobile view.

**Tech and implementation areas:**
- Python/FastAPI-style service
- OpenCV/computer vision
- WebSocket streaming
- Real-time dashboard
- Liveness detection

**Relevant roles this project supports:**
- Computer Vision Developer
- AI Security Developer
- KYC/Liveness Engineer
- Full-Stack AI Engineer

## Source Code Access

This is a public case-study repository. The production source code is private because it may contain proprietary business logic, client workflows, credentials, deployment details, or reusable internal implementation patterns. The public repo is intentionally focused on the product, screenshots, workflow, architecture, and evaluation material.

For technical review, we can provide a live demo walkthrough, private repository access under NDA, a code screen-share, architecture review, or redacted implementation samples.
<!-- recruiter-snapshot:end -->


> **Tell a real face apart from a printed photo or replayed video — in real time, from a single webcam frame.**

SpoofGuard is a real-time **face presentation attack detection (PAD)** system. It defends face-based logins, identity verification flows, and access-control systems from spoof attacks where an attacker holds up a printed photo or replays a video of the target user. The detector runs locally, classifies each face per frame, and ships with a modern glassmorphic web UI that streams results from a FastAPI inference backend over WebSockets.

[![Status](https://img.shields.io/badge/status-active-success)]()
[![Type](https://img.shields.io/badge/type-anti--spoofing-blue)]()
[![Realtime](https://img.shields.io/badge/latency-%3C100ms-orange)]()
[![License](https://img.shields.io/badge/license-MIT-blue)]()

---

## Live Demo & Interface

### Live capture dashboard
[![SpoofGuard face anti-spoofing dashboard — live webcam capture with animated probability gauge, settings panel, and detection log](screenshots/02-detection.png)](screenshots/02-detection.png)
*Real-time face detection with a color-coded bounding box, animated spoof-probability gauge, and a live "GENUINE / SPOOF" verdict.*

### Full operator view
[![SpoofGuard full dashboard view — probability timeline, threshold-tunable settings, decision log with timestamps](screenshots/03-full-dashboard.png)](screenshots/03-full-dashboard.png)
*Operators get a 60-sample probability timeline, a tunable decision threshold, model selection, and a deduplicated detection log.*

### Empty / idle state
[![SpoofGuard idle state — clean glassmorphic UI with empty gauge and a Press Start prompt](screenshots/01-hero.png)](screenshots/01-hero.png)
*Idle state. Press Start, grant camera permission, and the dashboard begins streaming verdicts at up to 30 frames per second.*

### Mobile responsive
<p align="center">
  <a href="screenshots/04-mobile.png"><img src="screenshots/04-mobile.png" alt="SpoofGuard responsive mobile layout — stacked cards on a narrow viewport" width="320" /></a>
</p>
<p align="center"><em>Fully responsive — runs on a phone with the same WebSocket streaming pipeline.</em></p>

---

## What is SpoofGuard?

**SpoofGuard is an AI-powered face anti-spoofing system.** It plugs into any face-based authentication or identity-verification flow as a **liveness check**: before the system trusts the face it sees, SpoofGuard verifies the face is a *real, live person* in front of the camera — not a static photo or a video being replayed at the lens.

It is designed for **identity verification platforms, face-login providers, KYC pipelines, secure-access systems, and biometric security teams** who need a low-friction, single-frame defence against presentation attacks.

---

## Key Features

- **Real-time per-frame detection** — face bounding boxes, spoof probability, and a verdict appear at up to **30 FPS** with **sub-100 ms** end-to-end latency.
- **Color-space anti-spoofing** — every face is converted into **YCrCb** and **LUV** color spaces and reduced to histograms; real skin and printed/screen "skin" separate cleanly in these spaces even when they look identical in RGB.
- **Extra Trees classifier** — a fast, well-calibrated ensemble that returns a **spoof probability**, not just a binary flag, so the integrating system can tune sensitivity per use case.
- **Two trained models** — bundled checkpoints for **replay-attack** (faces shown on a screen) and **print-attack** (faces printed on paper) scenarios.
- **Modern web dashboard** — glassmorphic dark UI with an animated probability gauge, a 60-sample timeline chart with a live threshold line, a deduplicated detection log, and per-frame face overlays.
- **Tunable in real time** — switch models, drag the decision threshold, change the send rate, and toggle mirroring while the camera is running.
- **WebSocket streaming** — frames flow from `getUserMedia()` to FastAPI over a persistent WebSocket — no per-request HTTP overhead.
- **Demo mode** — preview the UI without granting camera permission via `?demo=1`.
- **CLI fallback** — the original `cv2.imshow` workflow still works for headless and edge deployments.
- **Snapshot export** — save the current annotated frame as PNG with one click.
- **Local-first** — no cloud calls, no telemetry, no frames leave the machine.

---

## How It Works

1. **Frame capture** — the browser captures the webcam at the user's chosen FPS via `getUserMedia()` and pushes JPEGs over a WebSocket.
2. **Face detection** — OpenCV's Haar cascade locates each face rectangle on the backend.
3. **Color-space conversion** — every detected face crop is re-rendered in **YCrCb** and **LUV**.
4. **Histogramming** — per-channel 256-bin histograms are computed for both color spaces, then concatenated into a 1,536-dimensional feature vector.
5. **Classification** — an **Extra Trees Classifier** scores the vector and returns a spoof probability between 0 and 1.
6. **Verdict** — anything at or above the operator-configured threshold is flagged as a spoof; the browser draws a color-coded bounding box and updates the gauge, chart, and log.

---

## Who It's For

| Audience | Why SpoofGuard helps |
|----------|---------------------|
| **Face-login & IDV providers** | Plug-in liveness check that defends against printed-photo and video-replay attacks without an extra hardware sensor. |
| **KYC / onboarding platforms** | Stop synthetic-document and replayed-selfie fraud at the verification step. |
| **Secure access control** | Pair with face recognition on doors, kiosks, and time-attendance systems to reject spoof attempts. |
| **Biometric security teams** | A transparent, well-documented PAD reference architecture they can tune, audit, and extend. |
| **Researchers & students** | A clear, classical-vision PAD baseline (color histograms + ensemble classifier) before reaching for deep models. |
| **Developers** | A deployable real-time service with a clean WebSocket API and a modern dashboard. |

---

## Technology

SpoofGuard is built on a focused, production-friendly stack:

- **Computer vision:** OpenCV (Haar cascade face detection, YCrCb + LUV color-space conversion)
- **Machine learning:** scikit-learn — Extra Trees Classifier on concatenated color histograms
- **Model persistence:** joblib
- **Backend:** Python 3, FastAPI, Uvicorn, native WebSockets
- **Frontend:** vanilla JavaScript, modern CSS (glassmorphism, gradients, animated SVG gauge), HTML5 Canvas for overlays — **zero build step**
- **Streaming:** binary-efficient JPEG-over-WebSocket frames, throttled to operator-chosen FPS
- **CLI fallback:** the standalone `main.py` runs the same pipeline against a webcam or video file via `cv2.imshow`

> This repository is a **public showcase** with documentation, screenshots, and architectural notes. The SpoofGuard application code is maintained in a private repository.

---

## Frequently Asked Questions

**What attack types does SpoofGuard detect?**
Two of the most common presentation attacks: **printed-photo attacks** (a paper photo of the target user held up to the camera) and **video-replay attacks** (a phone or monitor playing a video of the user). The bundled models target both scenarios.

**Why YCrCb + LUV color spaces, not RGB?**
Real human skin and "skin" reproduced on paper or a screen have very similar RGB values but separate cleanly in chroma-luminance color spaces like YCrCb and perceptually-uniform spaces like LUV. Combining both gives the classifier two complementary views of the same face crop.

**Why Extra Trees instead of a deep network?**
Extra Trees on color-histogram features is fast (sub-millisecond inference per face), interpretable, calibrates well to probability scores, and runs on CPU without any GPU dependency. It's an excellent baseline for single-frame PAD; deeper models can be drop-in replacements behind the same WebSocket API.

**Can it run without a GPU?**
Yes — SpoofGuard is **CPU-only by design**.

**What's the latency?**
End-to-end (browser → server → verdict drawn back on the frame) is typically **under 100 milliseconds** on a modern laptop.

**Does it need internet?**
No. Everything — model loading, inference, the UI — runs locally. No frames are uploaded anywhere.

**Can I tune the threshold for my use case?**
Yes, live, while the camera is running. Drag the decision-threshold slider; the threshold line on the probability chart moves with it.

**Can I retrain it on my own data?**
Yes — the project includes a `training_script.py` that accepts a CSV of color-histogram features and saves a fresh classifier. Use the bundled feature-extraction pipeline to generate features for your dataset.

**Why is there a "Demo mode" badge in some screenshots?**
The web UI supports `?demo=1`, which animates synthetic detection state so visitors can preview the dashboard without granting camera permission. The screenshots in this README use that mode.

**Is this open source?**
This showcase repository (documentation and screenshots) is open source under the **MIT License**. The SpoofGuard application code itself is currently maintained in a private repository — contact us if you need access or a deployment.

---

## Why SpoofGuard

- ⚡ **Fast** — sub-100 ms end-to-end on CPU, no GPU required.
- 🎨 **Modern UI** — glassmorphic dark dashboard, animated gauge, live chart, detection log.
- 🧠 **Transparent** — classical-vision pipeline (color histograms + ensemble classifier), no black-box deep model.
- 🔒 **Local-first** — every frame stays on the machine; nothing leaves the device.
- 🔌 **Drop-in** — clean WebSocket API; plug into any face-login or KYC flow.
- 🧪 **Tunable** — model selection and decision threshold are operator-controlled in real time.

---

## Contact & Demo

Interested in deploying SpoofGuard, integrating face liveness into your IDV / KYC flow, or a custom build? Get in touch.

| Developer | Email | WhatsApp |
|-----------|-------|----------|
| **Muhammad Maaz** | [mazwaseem098@gmail.com](mailto:mazwaseem098@gmail.com) | [+92 323 7609712](https://wa.me/923237609712) |
| **Muhammad Tanveer** | [mtanveertahir66@gmail.com](mailto:mtanveertahir66@gmail.com) | [+92 320 6688665](https://wa.me/923206688665) |

- **Company:** [Advenno](https://advenno.com)
- **GitHub:** [@maaz-gobi](https://github.com/maaz-gobi)

We build AI products and custom software — reach out to discuss your use case, a demo, or an integration.

---

## License

This **showcase repository** (documentation and screenshots) is licensed under the **MIT License** — see [LICENSE](LICENSE).

---

<sub>**Keywords:** face anti-spoofing, face presentation attack detection, PAD, face liveness detection, anti-spoofing AI, face spoof detection, real-time face liveness, replay attack detection, print attack detection, YCrCb LUV color-space PAD, Extra Trees classifier face liveness, OpenCV face anti-spoofing, FastAPI face liveness, WebSocket face detection, KYC liveness check, face-login security, biometric anti-spoofing, SpoofGuard, Advenno.</sub>
