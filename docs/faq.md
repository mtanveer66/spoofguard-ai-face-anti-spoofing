# SpoofGuard — Frequently Asked Questions

## What attacks does SpoofGuard detect?

Two of the most common face presentation attacks:

- **Print attacks** — a paper photo of the target user held up to the camera.
- **Replay attacks** — a phone or monitor playing a video of the target user.

The bundled models target both scenarios. Two checkpoints are included — one tuned for replay-attack patterns, one for print-attack patterns.

## Why YCrCb and LUV color spaces?

Real human skin and "skin" reproduced on paper or a screen often have near-identical RGB values but separate cleanly in **chroma-luminance** color spaces like YCrCb and **perceptually-uniform** spaces like LUV. Combining both gives the classifier two complementary views of the same face crop. The combined feature vector is more separable than RGB-only would be.

## Why an Extra Trees Classifier instead of a deep network?

Extra Trees on color-histogram features:

- Runs in **sub-millisecond** time per face on CPU.
- Calibrates well to probability scores out of the box.
- Is **interpretable** — feature importances tell you which histogram bins matter.
- Has no GPU dependency, no large weight files, no framework lock-in.

It's a strong baseline for single-frame PAD. The same WebSocket API and dashboard can drop in deeper models behind the same `predict_frame()` contract when needed.

## What's the end-to-end latency?

Typically **under 100 milliseconds** on a modern laptop, from frame capture in the browser to verdict drawn back on the frame. The send-rate slider lets the operator cap the FPS lower if needed.

## Does it need a GPU?

No. SpoofGuard is **CPU-only by design**. The whole pipeline — Haar face detection, color-space conversion, histogramming, Extra Trees scoring — runs comfortably on CPU.

## Does it need internet?

No. Everything runs locally:

- The model files are bundled.
- The cascade XML is bundled.
- The dashboard is served from the local FastAPI process.
- No cloud calls, no telemetry, no analytics SDKs.

Frames never leave the device.

## Can I tune the decision threshold?

Yes, **live**, while the camera is running. The threshold slider sets the cutoff between genuine and spoof; the chart's threshold line moves with the slider.

## Can I retrain on my own data?

Yes. The project includes a `training_script.py` that:

1. Accepts a CSV of pre-extracted color-histogram features.
2. Trains a fresh Extra Trees classifier.
3. Saves the model as a `.pkl` that drops into the existing dashboard.

To extract features from your own dataset, run the same YCrCb + LUV histogram pipeline used by the live detector.

## How accurate is it?

Accuracy depends on the dataset and the threshold. On the classic public benchmarks the YCrCb + LUV + Extra Trees pipeline achieves competitive single-frame results — strong enough for a real liveness gate, especially when paired with multi-frame voting or a second detector for high-stakes flows.

## Is this a deepfake detector?

**No.** Deepfake detection looks at temporal and frequency-domain artefacts of generative models in video. SpoofGuard solves a different problem: **presentation attack detection** — is the face in front of the camera a real, live person, or a photo or replayed clip held up to the lens? The two are complementary; many production stacks run both.

## What's "Demo mode"?

Append `?demo=1` to the URL and the dashboard animates synthetic detection state — faces appear in the preview, the gauge moves, the chart fills, the log updates — all without granting camera permission. Useful for previewing the UI, demos to stakeholders, and taking documentation screenshots.

## Is the source code public?

This **showcase repository** (documentation, screenshots, architectural notes) is open source under the MIT License. The SpoofGuard application code itself lives in a private repository. Reach out via the [main README](../README.md)'s **Contact & Demo** section if you need access, a deployment, or a custom integration.
