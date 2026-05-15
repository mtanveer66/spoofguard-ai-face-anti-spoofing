# SpoofGuard — Use Cases

Where face anti-spoofing belongs in a production stack, and where SpoofGuard fits.

## 1. Liveness Check for Face Login

Face-based login is fast and frictionless — but on its own, a webcam can't tell a real user apart from someone holding up the user's photo or replaying a clip from their phone. SpoofGuard sits in front of the face-matching step as a **liveness gate**:

1. Camera opens.
2. SpoofGuard scores each frame for spoof probability.
3. Only frames flagged as genuine pass through to the face-matcher.
4. If the spoof score crosses the threshold, the login attempt is blocked.

This adds a real defence against trivial presentation attacks without any extra hardware sensor.

## 2. KYC and Identity Verification

KYC selfie-capture flows are a high-value target for fraud: synthetic identity attacks, account takeovers, mule-account onboarding. Spoofers commonly use:

- Printed photos of stolen ID documents and selfies.
- Replayed video selfies sourced from social media.
- Screen-pumped video of a real session.

SpoofGuard plugs into the selfie step of the IDV flow and flags presentation attacks in real time, before the verification result is committed.

## 3. Secure Physical Access

Face-recognition turnstiles, door locks, time-attendance terminals, and visitor-management kiosks are increasingly common — and increasingly attacked with printed badges and phone-replayed faces. Pair SpoofGuard with the face matcher to reject spoof attempts at the hardware edge.

## 4. Remote Proctoring and Verified Sessions

Online exams, remote interviews, and notarisation sessions need confidence that the person in front of the camera is real and live — not a deepfake replay or a photo propped in front of the lens. SpoofGuard's per-frame, sub-100 ms verdicts make a good streaming gate for these flows.

## 5. Biometric Research and Education

Color-space anti-spoofing is a foundational PAD baseline. SpoofGuard's pipeline — Haar face detection → YCrCb + LUV histograms → Extra Trees classifier — is a clean, transparent reference for students and researchers comparing classical and deep approaches.

## 6. Internal Tooling and Demos

The demo mode (`?demo=1`) lets product, sales, and stakeholder demos run without a webcam. The same dashboard, the same UI, animated synthetic state — ideal for screen-shared walkthroughs.

---

If your use case isn't listed here, reach out via the **Contact & Demo** section in the [main README](../README.md). We've shipped variations across identity verification, secure access, and edge deployments.
