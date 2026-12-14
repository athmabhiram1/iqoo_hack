# Prior art: PunchWalk, and what GharProof does differently

PunchWalk won first place in Meta's global AI developer hackathon (~5,400 projects, Nov 2026). It is MIT-licensed and public: [lucianobogo/punchwalk](https://github.com/lucianobogo/punchwalk). This document states exactly what we take from it, what we deliberately do not, and why the result is a different product rather than a port.

## What PunchWalk does

An inspector walks a site with Ray-Ban glasses (or a phone) and narrates defects out loud, with an optional ~2-second finger point to pin the location. The pipeline is a cloud batch job:

1. `ffmpeg` ingest of the recorded video
2. Hosted speech transcription with per-turn timestamps
3. Video hand-tracking at ~10 fps to find the pointing gesture
4. Language model sorts the narration into line items
5. Voice and point are fused into location evidence
6. Evidence frame picker, 8 candidate frames per item
7. Language model drafts the item: summary, action, trade, room, severity
8. Language model locates the item on a grid
9. Image segmentation with concept prompts, multi-object
10. Mask scoring and rejection rules (area, IoU, fingertip proximity, shape, plain-surface, hand)
11. Zoom check to reject too-small masks, then mask smoothing to SVG
12. Language model verification of item against photo and quote
13. Delivery to Slack, email, share link, PDF

Reported results: 1.0 recall and precision on 12 + 2 labelled items, 0.92 closure on re-walks, about $0.54 per 105-second inspection, about 4.8 minutes of wall-clock per inspection on a laptop.

## What we take: the ideas

Four of them, all conceptual:

- **Voice says what, finger says where.** Free-form narration plus a pointing gesture as a location signal is a better interface than drawing boxes on glass.
- **Evidence gating.** Do not publish an item until the photo and the words agree. A rejected item is better than a confident wrong one.
- **A verdict taxonomy for the second visit.** Re-inspection is not "is this a defect" but "is this defect still there."
- **Itemised output.** Room, spot, severity, photo, timestamp — a record a dispute can be settled against, not a folder of images.

These are the shape of the problem. They are not the implementation.

## What we deliberately do not take

| PunchWalk | GharProof | Why |
|---|---|---|
| Cloud batch, hosted inference | On-device, LiteRT + MediaPipe | The tenant is in a PG basement with no signal. A cloud pipeline cannot run there, at any price. |
| ~4.8 minutes per inspection | Target under 2 seconds, point to record | Latency is the product. A five-minute wait turns evidence capture into a chore people skip. |
| ~$0.54 per inspection | No marginal cost per walk | A ₹0.45-per-walk product does not survive a student tenant. |
| Glasses plus laptop | Phone only | Nothing extra to buy, charge, or forget. The phone is already in the hand that is pointing. |
| US construction vocabulary (punch list, trade, change order) | Indian rental reality (deposit, PG, kirana, painting charges) | The dispute being adjudicated is a deposit return, not a subcontractor's punch list. |
| Vector-smoothed mask art for reports | Per-frame mask pinned to `room → spot → frame` | We need an index the re-walk can align to, not a document illustration. |
| Slack / email routing to a project manager | Two signatures on one hashed record | In India the counterparty is a landlord, not a Jira user. |

## What we add that PunchWalk does not have

**The re-walk as a product surface, with adjudication.** PunchWalk treats a second inspection as QA on its own output. GharProof treats it as the reason the product exists: hold the phone over the original record, align, segment the change, and return one of three verdicts per item — *fixed*, *still visible*, *can't tell* — with both parties signing the same hashed document. That is the deposit conversation, not an inspection report.

**Plan-versus-built.** The same evidence engine pointed at the other side of the handover: the plan, the contractor's scope, the checklist.

**Offline-first as a hard requirement.** Airplane mode is the demo, not a degraded mode.

## Clean-room commitments

- No code, model weights, prompts, pipeline configuration or datasets from PunchWalk are copied, vendored or adapted.
- The design was derived from the public repository README and its described pipeline; the implementation is original.
- Where behaviour is comparable, it is compared in the open — this table — rather than implied.
- PunchWalk is MIT-licensed; if any snippet ever is borrowed, it will be attributed here with its licence header intact. The current intent is that none is.

## Why this is a defensible product and not a fork

PunchWalk sells inspections to construction firms that already have a project manager, a Slack workspace and a budget per site. GharProof sells the settlement of a deposit to people who have none of those things: a tenant, a PG operator, a landlord. Different user, different device, different latency class, different legal artifact, different payer. The shared inheritance is an interface idea — narrate and point — which is not proprietary to anyone.
