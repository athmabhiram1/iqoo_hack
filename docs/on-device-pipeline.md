# On-device pipeline, latency budget and fallbacks

Everything in this document runs on the phone. No stage requires a network call, and none is allowed to become one later "for quality" without this table being rewritten.

## Stages

| # | Stage | Input | Output | Runtime | Published budget | Fallback if it does not hold |
|---|---|---|---|---|---|---|
| 1 | Detect + segment defect | camera frame | mask + class + confidence | YOLOv8-seg, w8a16, Hexagon NPU via QNN delegate | det 1.2–1.8 ms, seg 10–16 ms | MediaPipe Interactive Segmenter (Apache-2.0) on GPU |
| 2 | Fingertip anchor | camera frame | fingertip coordinates | MediaPipe Hands, 21 landmarks, GPU delegate | ~30 fps | tap-to-point with the same downstream path |
| 3 | Point → mask | point prompt + frame | snapped mask | EdgeTAM-class promptable segmentation | real-time class | YOLO-seg candidate whose mask contains the fingertip |
| 4 | Voice → structured card | spoken note + mask + class | what / where / severity | Gemma 3n E2B, int4, LiteRT + QNN delegate | sub-second per card | templated card from class + severity heuristic |
| 5 | Speech to text | microphone | transcript | on-device STT, Hindi / Hinglish / English | streaming | keyword spotting for the 40 common defect nouns |
| 6 | Pin to record | mask + room context | `room → spot → frame` | deterministic, on CPU | <10 ms | manual room tag per card |
| 7 | Re-walk alignment | old frame + live frame | alignment + change mask | feature match + EdgeTAM temporal masks | real-time class | side-by-side compare, human verdict |
| 8 | Hash + sign | final record | dual-signed artifact | local manifest hashing, device key | <100 ms | manifest hash only, signature at sync |

Every stage runs on the phone. Nothing here needs a laptop, a screen recorder or a second device to demonstrate or to measure — the walk and its numbers are captured by the same phone, in the same sixty seconds.

## The 2-second claim, and how it will be measured

Point to record under two seconds, offline. A target until this protocol replaces it with a measured number.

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
| Gemma 3n E2B, int4 (`.task`) | ~4.4 GB | The E2B variant is built around a smaller active parameter set at runtime; measured RSS wins over any assumption here. |
| YOLOv8-seg, w8a16 | tens of MB | Quantised, NPU-ready |
| MediaPipe Hands | tens of MB | Ships in the app bundle |
| EdgeTAM-class | tens of MB | Kept optional so it can be dropped if the Android port stalls |

12–16 GB LPDDR5X gives headroom, but headroom is not a plan: the language model is loaded on demand and released after the card is written, so a long walk does not accumulate resident memory.

## Thermal and battery plan

A walk is 30–60 seconds, which is short enough to stay inside a burst budget, but "short task, sustained NPU" is exactly the profile that heats a phone. Three commitments:

- segmentation runs at the frame rate the display needs, not the frame rate the NPU can hit
- the language model runs per card, not per frame
- every capability has a reduced mode that stays inside budget, chosen by measured temperature, not by feel

These are the numbers the phone is judged on, so they are designed in rather than tuned at the end.

## Licensing

Ultralytics YOLOv8 is **AGPL-3.0**. That is fine for a hackathon demo and a problem for a commercial product that ships a binary. Decided now, not at the end:

- prototype with YOLOv8-seg for speed of iteration
- keep the segmentation call behind one interface so the model behind it can be swapped
- production candidate: MediaPipe Interactive Segmenter (Apache-2.0), SegFormer (Apache-2.0) or MobileSAM (Apache-2.0)

Nothing else in the pipeline is copyleft.

## Attribution

| Dependency | Licence | Use |
|---|---|---|
| MediaPipe (Hands, Interactive Segmenter) | Apache-2.0 | landmarks, segmentation fallback |
| LiteRT / LiteRT-LM | Apache-2.0 | on-device model runtime |
| Gemma 3n E2B | Gemma Terms of Use | voice → structured card |
| YOLOv8-seg (Ultralytics) | AGPL-3.0 | prototype segmentation only |
| EdgeTAM | per upstream repository | promptable / temporal masks |
| CameraX | Apache-2.0 | capture |

No third-party code is vendored into this repository.
