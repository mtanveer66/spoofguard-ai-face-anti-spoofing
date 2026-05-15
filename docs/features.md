# SpoofGuard — Features

A detailed look at what SpoofGuard does.

## Real-Time Face Anti-Spoofing

Every webcam frame is analysed end-to-end in under 100 milliseconds. SpoofGuard detects every face in the frame, scores each one independently for the probability that it is a presentation attack, and returns a per-face **GENUINE** or **SPOOF** verdict with a calibrated confidence.

## Two-Color-Space Feature Pipeline

A spoofing attack — a printed photo or a screen-replayed face — often looks indistinguishable from a real face in plain RGB. SpoofGuard solves that by re-rendering every detected face crop in two complementary color spaces:

- **YCrCb** — separates luminance from red/blue chrominance.
- **LUV** — a perceptually-uniform space where small differences in color match small differences in human perception.

Per-channel 256-bin histograms are computed in both spaces and concatenated into a 1,536-dimensional feature vector. Real skin and reproduced "skin" (paper, phone screen, monitor) separate cleanly along these axes.

## Extra Trees Classifier

The 1,536-D feature vector is scored by a pre-trained **Extra Trees Classifier** — a fast, well-calibrated ensemble of randomized decision trees. It outputs a **probability** rather than a binary label, so integrating systems can tune the decision threshold per use case.

Two checkpoints ship out of the box:
- `replay-attack` — trained against faces shown on phones and monitors.
- `print-attack` — trained against faces printed on paper.

## Modern Glassmorphic Dashboard

A single-page web UI with no build step:

- **Live capture panel** — webcam feed with per-frame face bounding boxes (green for genuine, red for spoof) and probability-percentage labels.
- **Animated probability gauge** — circular SVG gauge with a gradient stroke (green → amber → red) that animates smoothly to the current spoof probability.
- **60-sample probability timeline** — Canvas-based area chart that shows the last 60 spoof scores with a horizontal threshold line that moves with the slider.
- **Detection log** — deduplicated history of verdict flips with timestamps.
- **Metric grid** — live face count, end-to-end latency, total frames processed.

## Real-Time Tuning

Every operator-facing control updates the pipeline live, no restart required:

- **Model selector** — switch between `replay-attack` and `print-attack` while the camera is running.
- **Decision threshold slider** — drag from 0.05 to 0.95; the chart's threshold line moves with it.
- **Send-rate slider** — 2 to 30 frames per second to the backend.
- **Mirror toggle** — flip the preview horizontally (front-camera style).

## WebSocket Streaming

Frames travel over a persistent WebSocket from `getUserMedia()` in the browser to the FastAPI server. No per-request HTTP setup, no polling, no SSE half-duplex limits — just bidirectional JPEG frames and JSON verdicts at full pipeline speed.

## CLI Detector

The original OpenCV `cv2.imshow` workflow is still bundled — useful for headless servers, embedded deployments, or anywhere a browser isn't available. The CLI uses the exact same model files.

## Demo Mode

Append `?demo=1` to the URL to animate synthetic detection state in the dashboard. Useful for previewing the UI without granting camera permission, for demos to stakeholders, and for taking screenshots for documentation.

## Snapshot Export

Click the snapshot icon to save the current annotated frame as a PNG — bounding boxes and labels included.

## Local-First

Everything runs on the local machine. No cloud calls, no telemetry, no third-party SDKs. Frames never leave the device.
