# On-device pipeline, latency budget and fallbacks

Everything in this document runs on the phone. No stage requires a network call, and none is allowed to become one later "for quality" without this table being rewritten.

**Target device: the iQOO 16 issued for the event.** Every budget here comes from a published mobile benchmark, and every one is re-measured on that phone during the build window. Until a stage has a measured number on that device, the figure in this table is a budget, not a result.

## Stages

| # | Stage | Input | Output | Runtime | Published budget | Fallback if it does not hold |
|---|---|---|---|---|---|---|
| 1 | Fingertip anchor | camera frame | fingertip coordinates | MediaPipe Hand Landmarker, 21 landmarks, GPU delegate | 12–17 ms per frame (published reference hardware) | tap-to-point with the same downstream path |
| 2 | Point → mask | point prompt + frame | snapped mask | MediaPipe Interactive Segmenter, MagicTouch int8, 768×768, CPU | ~208 ms (published reference hardware) | tap-to-box, hand-drawn rectangle |
| 3 | Speech to text | microphone | transcript with per-word times | sherpa-onnx, Zipformer / IndicConformer int8, CPU | streaming, under 400 ms behind | keyword spotting for the 40 common defect nouns |
| 4 | Voice → structured card | spoken note + mask | what / where / severity | Gemma 3n E2B, int4, LiteRT-LM, `ResponseFormat.json(schema)`, GPU then CPU | ~16 tok/s decode; a card of ~80 tokens in a few seconds | templated card from class + severity heuristic |
| 5 | Pin to record | mask + room context | `room → spot → frame` | deterministic, on CPU | <10 ms | manual room tag per card |
| 6 | Re-walk alignment | old frame + live frame | alignment + change mask | OpenCV `findTransformECC` translation-first, ghost overlay; ORB + homography if drift | under 2 s per item | side-by-side compare, human verdict |
| 7 | Hash + sign | final record | dual-signed artifact | local manifest hashing, AndroidKeyStore key | <100 ms | manifest hash only, signature at the counter |

Every stage runs on the phone. Nothing here needs a laptop, a screen recorder or a second device to demonstrate or to measure — the walk and its numbers are captured by the same phone, in the same sixty seconds.

## The latency claims, and how they are measured

Two numbers, because they are two different things and conflating them is how demos get caught:

- **the outline lands in roughly 0.2 s** — this is the segmenter's published model-card latency, not a target
- **the card follows within a few seconds** — this is decode speed at ~16 tokens/s on published reference hardware, to be replaced by the iQOO 16 number

Measurement protocol, fixed now so it cannot be chosen after the fact:

- 30 consecutive point-to-record trials per capability, on a physical device, airplane mode on
- report p50 and p95, not a best case
- per-stage milliseconds logged for every trial, so a regression names its stage
- cold start and warm start measured separately, because the first walk of the day is the one that matters
- thermal state recorded at trial 1 and trial 30 — a number that only holds while the device is cool is not a number
- the trial itself is filmed on the phone, so the number and the footage come from the same run

## Memory and model footprint

| Component | Approximate on-disk | Note |
|---|---|---|
| Gemma 3n E2B, int4 (`.litertlm`) | ~3.7 GB (3,655,827,456 B) | Quantised checkpoint, 8 GB device-memory floor; bundled at build time, never a first-run download |
| MediaPipe tasks (landmarks + segmenter) | tens of MB | Ships in the app bundle |
| sherpa-onnx recogniser + Hindi model | ~190 MB int8 | Ships in the app bundle |
| MobileSAM | tens of MB | Optional automatic-mask fallback; not the primary path |

12–16 GB LPDDR5X gives headroom, but headroom is not a plan: the language model is loaded on demand and released after the card is written, so a long walk does not accumulate resident memory.

## Thermal and battery plan

A walk is 30–60 seconds, which is short enough to stay inside a burst budget, but "short task, sustained inference" is exactly the profile that heats a phone. Three commitments:

- segmentation runs once per point, not at the frame rate; the hand landmarker runs per frame because it is 12–17 ms
- the language model runs per card, not per frame
- every capability has a reduced mode that stays inside budget, chosen by measured temperature, not by feel

These are the numbers the phone is judged on, so they are designed in rather than tuned at the end.

## Licensing

The rule for this build: **nothing copyleft, and nothing non-commercial, inside the APK.** Handing an APK to a judge is conveying a binary, and that is the moment licences become real.

- MediaPipe tasks — Apache-2.0. Shipped.
- LiteRT / LiteRT-LM — Apache-2.0. Shipped.
- Gemma 3n E2B weights — Gemma Terms of Use, not Apache-2.0. Bundled and attributed under those terms; the weights are not redistributed further.
- sherpa-onnx and the recogniser models — Apache-2.0 / MIT. Shipped.
- OpenCV for Android 4.12 — Apache-2.0 from 4.5.0 onward. Shipped.
- ZXing, AndroidX, CameraX — Apache-2.0. Shipped.

Considered and rejected:

- Ultralytics YOLOv8 / YOLO11-seg — AGPL-3.0 for code, weights and trained derivatives; not shippable as a closed binary
- FastSAM — Apache file, but its runtime depends on Ultralytics, so the obligation travels with it
- SegFormer (NVlabs) — NVIDIA Source Code License, non-commercial
- iText — AGPL-3.0 or a paid licence; the framework's own `PdfDocument` covers what we need
- MobileSAM — Apache-2.0 and the only permissive automatic-mask fallback, so it stays as the backstop behind the same interface

## Attribution

| Dependency | Licence | Use |
|---|---|---|
| MediaPipe (Hand Landmarker, Interactive Segmenter) | Apache-2.0 | landmarks, tap-to-mask |
| LiteRT / LiteRT-LM | Apache-2.0 | on-device model runtime |
| Gemma 3n E2B | Gemma Terms of Use | voice → structured card |
| sherpa-onnx | Apache-2.0 | speech to text with word times |
| OpenCV for Android | Apache-2.0 | re-walk alignment |
| ZXing | Apache-2.0 | QR countersign |
| CameraX | Apache-2.0 | capture |

No third-party code is vendored into this repository. Every dependency above is a published artefact pulled by name and version, recorded with its licence and primary URL in `THIRD_PARTY.md` once the build starts.
