# Provenance

**One walk is the proof.** Sixty seconds of walking through a rented room produces a signed, timestamped, itemised record of its condition — so a deposit dispute is settled by looking at a photo instead of arguing about a memory.

*Provenance* is the documented history of an object: where it came from, what happened to it, and what proves it. Every painting, every antique, every second-hand car has one. No rented room in India ever has.

| | |
|---|---|
| Event | iQOO Builders Cup — India Edition, Round 1 |
| Track | Open Innovation |
| Team | Baton — Athmabhiram S J |
| Stage | Idea submission. Prototype build: Dec 16–20, 2026; Grand Finale Dec 26–27, Bengaluru. |

---

## The problem

India's rental market runs on deposits of two to ten months' rent, and the handover is verbal.

A tenant moves into a PG in Koramangala, sees the cracked tile and the damp patch on day one, and says nothing — because the landlord's answer to everything is "that was already there," and the tenant's counter-evidence is a ten-minute phone video that nobody, including the tenant, will ever scrub through. Ten months later the deductions arrive as a single number: painting, cleaning, "damages." No item, no photo, no date. The tenant cannot contest a claim that was never itemised; the landlord cannot defend a claim that was never recorded. Both sides lose to the same missing artifact.

One level up, the same gap: a homeowner handing a flat to an interior contractor has a plan on paper and a site in reality, and no cheap way to prove where the two diverge before the final bill.

Apps exist that make you fill a room-by-room checklist and photograph every item. That is what still goes wrong: nobody completes a checklist at 11 pm on moving day, and a report you didn't finish is worth nothing in a dispute. A product that needs discipline on the worst day of the month does not get used.

---

## What it does

One engine — **detect → outline → pin → card → verify** — exposed as five capabilities. All of it runs on the phone.

### 1. Walk-and-file

A 30–60 second walkthrough. Every imperfection is detected and segmented on-device, outlined in the viewfinder, and pinned to `room → spot → frame` as the tenant walks. There is nothing left to scrub, because the indexing happens during the walk rather than after it.

Speak the fault out loud — Hindi, Hinglish or English — and it becomes a structured card: what, where, severity, photo, timestamp.

### 2. Point-and-prove

Point the phone at anything. The segmentation mask snaps to the object in about a fifth of a second, in airplane mode, and the card is written on the spot.

This is the demo, and it is the thing a cloud pipeline physically cannot do: a PG basement in Bellandur has no signal, and the tenant is standing in it.

### 3. Plan-versus-built

Upload the plan, the checklist, or the contractor's scope. Walk the site. The phone marks what exists, what is missing, and what does not match the drawing — the same evidence engine, pointed at a different document.

### 4. The re-walk

Months later, hold the phone over the original record. It aligns to the old frame, segments the difference, and asks one question per item:

| Verdict | Meaning |
|---|---|
| **Fixed** | The original defect is gone, and the frame confirms it |
| **Still visible** | The defect is where it was — including the case where someone *said* it was fixed |
| **Can't tell** | Not enough evidence to judge. A first-class answer, never a default |

Hash and timestamp on both sides. A QR carries the record to the other phone, so both parties sign at the door in twenty seconds.

### 5. The deduction audit

The dispute was never about the photographs. It is about the money, and the money arrives as a single line.

Enter the deductions the way a landlord actually states them — *"₹18,000 painting, ₹5,000 cleaning."* Every rupee is then matched against the recorded items.

| Deduction | Recorded evidence | Result |
|---|---|---|
| ₹18,000 painting | two walls with recorded marks | supported, with frames |
| ₹5,000 cleaning | no recorded item, no move-out frame | **unsupported** |

Unsupported is a finding, not an accusation: it means nobody produced evidence for that line, and the page says so by name. The output is one page where every rupee sits against a photograph and both parties have countersigned. That is the difference between a report and a settlement.

An inspection tool describes a defect. Provenance settles the deposit.

---

## How it works, end to end

Three diagrams, in the order a dispute happens.

1. **One walk becomes one signed record** — what the phone does in the first sixty seconds.
2. **What a sealed record is used for** — the three things that can happen months later.
3. **The demo, actor by actor** — what a judge sees if they watch two people do this in a room.

Nothing in any of them leaves the phone, except the twenty seconds where the second phone signs.

### 1. One walk becomes one signed record

```mermaid
flowchart TD
    A["TENANT WALKS THE ROOM<br/>30-60 seconds, one take, no checklist"] --> B["CameraX captures 1080p30<br/>90-frame ring buffer written to disk"]
    B --> C{"What arrives at this frame?"}
    C -->|"a finger on the glass"| D["Hand Landmarker<br/>fingertip = the point, 12-17 ms"]
    C -->|"a voice note"| E["sherpa-onnx speech<br/>Hindi / Hinglish / English, per-word start and end"]
    C -->|"nothing - a passive pass"| F["Automatic detection<br/>no user action at all"]
    D --> G["Interactive Segmenter<br/>mask at the point, ~200 ms on CPU"]
    F --> G
    G --> H{"Does the mask agree with<br/>the spoken words and the frame?"}
    E --> H
    H -->|"no evidence fit"| I["filed as needs_check<br/>with the reason attached"]
    H -->|"agrees"| J["CARD<br/>what, where, severity, photo, timestamp<br/>every number tagged measured or estimated"]
    I --> K["Pinned to room to spot to frame"]
    J --> K
    K --> L{"Walk finished?"}
    L -->|"no"| A
    L -->|"yes"| M["SEAL<br/>SHA-256 per item, one record root, UTC timestamp"]
    M --> N["QR pairs the second phone<br/>both parties sign on-device in about 20 s"]
    N --> O(["SIGNED BASELINE RECORD<br/>identical on both phones, verifiable offline"])
```

**What to notice.** There is one decision in the whole pipeline that matters: the diamond at *does the mask agree*. A defect spoken aloud but never indicated, or pointed at but never named, does not get filed as fact — it is filed as `needs_check`, with the reason kept. That is the difference between a record and a photo album: **no item is created until the evidence agrees with itself.**

The second thing to notice is that the walk repeats on its own. The tenant does not stop walking, does not open a form, does not fill anything in.

### 2. What a sealed record is used for

```mermaid
flowchart LR
    O(["SIGNED BASELINE"]) --> P["4 · The re-walk<br/>months later"]
    O --> Q["3 · Plan versus built<br/>during the job"]
    O --> R["5 · The deduction audit<br/>at the final bill"]
    P --> P1["Hold the phone over the old frame<br/>ghost overlay + ECC alignment, under 2 s"]
    P1 --> P2["One verdict per item"]
    P2 --> P2a["repaired<br/>before/after pair plus a human tap"]
    P2 --> P2b["still_there<br/>including a claimed fix that is plainly visible"]
    P2 --> P2c["inconclusive<br/>requires a reason: lighting, angle, object gone"]
    Q --> Q1["Upload plan, checklist or contractor scope"]
    Q1 --> Q2["Walk the site"]
    Q2 --> Q3["exists / missing / does not match the drawing"]
    R --> R1["Deductions entered as stated<br/>18,000 painting, 5,000 cleaning"]
    R1 --> R2["Every rupee matched to a recorded item"]
    R2 --> R3["supported, or unsupported by name<br/>a finding, not an accusation"]
    P2a --> S["SETTLEMENT PAGE<br/>every line against a photograph"]
    P2b --> S
    P2c --> S
    Q3 --> S
    R3 --> S
    S --> T(["Both parties countersign<br/>one page, one hash, at the door"])
```

**What to notice.** All three loops end in the same place. The re-walk can say *can't tell* and still be useful, because in a deposit dispute an honest "I cannot judge this" costs one line of money, while a confident wrong verdict costs the whole record's credibility. The system is never allowed to infer `repaired` from the absence of a mask — a cracked tile that the camera missed is not a fixed tile.

### 3. The demo, actor by actor

```mermaid
sequenceDiagram
    autonumber
    actor T as Tenant phone
    participant V as On-device pipeline
    actor L as Landlord phone
    T->>V: walks past a damp patch, points, says "yeh, window ke left"
    V->>V: fingertip landmark, then mask at the point (~0.2 s)
    V->>T: outline drawn in the viewfinder, card written in a few seconds
    T->>V: airplane mode ON
    V-->>T: every step above still runs - the path makes no network call
    T->>V: Seal the walk
    V->>V: SHA-256 per item, one record root, UTC timestamp
    T->>L: QR on screen
    L->>T: scans it, joins the phone's local link - no account, no install, no internet
    L->>T: countersigns at the door (~20 s)
    Note over T,L: both phones now hold one identical, verifiable record
```

**What to notice.** The airplane-mode line is the product argument in one row. And the last two actors are two phones with no server between them: the dispute is between two people who both need the same document, so the document is made and signed on the devices they already own.

---

## Why it has to be on the phone

The phone is not a thin client for a server. It is the system.

| Stage | Model / library | Runtime | Budget |
|---|---|---|---|
| Tap → mask at the point | MediaPipe Interactive Segmenter (MagicTouch, int8) | CPU | ~200 ms on published reference hardware |
| Fingertip anchor for a point | MediaPipe Hand Landmarker, 21 landmarks | GPU delegate | 12–17 ms per frame |
| Re-walk alignment | OpenCV ECC + ghost overlay; ORB / homography if drift | CPU | under 2 s per item |
| Card writing | Gemma 3n E2B, int4 via LiteRT-LM, JSON-schema constrained | GPU, CPU fallback | ~16 tok/s decode; a card in a few seconds |
| Voice capture, Hindi/Hinglish/English | sherpa-onnx (Zipformer / IndicConformer) | CPU | per-word start and end, under 400 ms behind |

Both vision models are Apache-2.0 and used exactly as published, so nothing in the shipped APK carries a copyleft obligation, and a stronger segmenter can be swapped in behind the same interface without touching the rest of the pipeline.

**Every number in that table is a budget taken from a published mobile benchmark, and every one is re-measured on the iQOO 16 during the build window.** The target device is the phone the competition issues, not a dev phone: the build is done on that device, the measurements are taken on that device, and until a figure has been measured there it stays a budget rather than a result. If the iQOO 16 number differs — better or worse — the number in this file changes, not the wording.

The consequence is the product: no signal, no laptop, no cloud bill, no four-minute batch job. The outline lands in about a fifth of a second and the card follows within a few seconds, measured on the device with milliseconds-per-stage instrumented so the numbers are facts rather than claims. The demonstration is recorded on the phone itself, in the same walk that produces the numbers — a phone hackathon should not need a laptop to show what the phone can do.

Two deliberate constraints:

- **No leaked TOPS figures.** We quote published per-model latencies for this SoC class, not marketing numbers. See [docs/on-device-pipeline.md](docs/on-device-pipeline.md) for sources and fallbacks.
- **Evidence-gated output.** The system never infers "fixed" from the absence of a mask. Refusing to judge is a supported outcome, because a wrong verdict in a deposit dispute is worse than no verdict.

---

## Built from scratch, inside the window

Provenance is written from nothing between Dec 16 and Dec 20, on the device. No existing product, codebase, pipeline configuration, prompt set or dataset is carried into it, and none is vendored into this repository.

The two gestures it fuses — naming a fault out loud, and indicating it by pointing — are ordinary interaction patterns, not anyone's property. What is specific to Provenance is what they produce together: an item that cannot be filed until the evidence agrees with it, and a verdict that a deposit dispute can actually be settled against.

That distinction matters more than novelty for its own sake. Most capture tools stop at "here is a photo of a crack." The crack was never the problem; the argument about who put it there is.

---

## Feasibility — 2–3 people, five days

One engine, four surfaces, one shared data model: `room → spot → frame → card → verdict`.

| Day | Focus | Ships with |
|---|---|---|
| 1 | Camera pipeline, viewfinder overlay, segmentation | Static-image fallback |
| 2 | Walk-and-file: detections pinned to room/frame, cards | Manual pin fallback |
| 3 | Point-and-prove under 2 s, offline | Image-prompt segmentation fallback |
| 4 | Voice → structured card, re-walk alignment | Text-entry fallback |
| 5 | Plan-versus-built, demo run, measured numbers | Cut to three capabilities |

Every stage carries a fallback chosen in advance, so a stalled model port degrades the demo instead of killing it. Stack: Kotlin, CameraX, MediaPipe, LiteRT — native, on a physical device from day one, no emulator.

---

## Impact, and who pays

Deposits are the single largest uninsured cash transfer most Indian renters make. A signed, itemised condition record turns the negotiation from accusation into comparison, without asking either party to trust a platform, a landlord or a startup — only a hash and a photo.

The payer is whoever owns the property and the paperwork:

- **PG operators and property managers** recording room condition between tenants
- **Contractors** issuing handover proof as a differentiator on a final bill
- **Landlords** who would rather settle a deposit in a minute than argue about it for a month

Tenants use it free — they are the distribution, and the record is worthless unless both sides hold it. No marketplace to bootstrap, no inventory, no two-sided cold start: one walk produces the artifact on first use.

The wedge is the move-out dispute. The product is condition-of-property evidence.

---

## Status

Round 1 is the idea: the problem, the design, the on-device budget, and the reasoning behind each constraint. The app is built on-device, in the open, Dec 16–20, 2026.

No third-party code is vendored. Where an upstream model or library is used, it is pulled as a dependency and attributed in [docs/on-device-pipeline.md](docs/on-device-pipeline.md).

---

## Sources for the numbers in this document

Every figure below is a published benchmark quoted so that the budget has a citable source. None of them was measured on the iQOO 16: that measurement is part of the build, and when it exists it replaces the budget in this file.

- MediaPipe Interactive Segmenter (MagicTouch, int8), 768×768, 208 ms CPU / 581 ms GPU on the reference handset — Google AI Edge model card
- MediaPipe Hand Landmarker, 21 landmarks, 17.12 ms CPU / 12.27 ms GPU on the reference handset — Google AI Edge model card
- Gemma 3n E2B int4 via LiteRT-LM, ~3.7 GB, 111 prefill / 16 decode tok/s CPU and 816 / 16 GPU on a flagship reference handset; constrained JSON output via `ResponseFormat.json(schema)` — Google AI Edge documentation and Gemma Terms of Use
- sherpa-onnx, Apache-2.0, per-word start and end timestamps from the bundled offline recogniser — k2-fsa documentation
- OpenCV for Android 4.12 (Apache-2.0 since 4.5.0), `findTransformECC` and `findHomography` — opencv.org

Anything not on this list is our design target, and is labelled as such.
