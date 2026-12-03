# Validation — December 4, 2026

12 Node engine tests passed, including 59 generated layout cases. The tests cover money precision, invalid dates, ambiguity, duplicate payments, explicit fee tolerances, no-overlap sheet placement, rotation, exact fits, outward mask rounding, opacity, blank OCR columns, subtitle timing and overlap rejection.

## Browser and real inference checks

- LedgerLens: demo with zero fee yields 1 match; fee 0.50 yields 2 matches, 3 orders for review, 3 unassigned payments, and 1 duplicate warning. Both 80.00 orders remain unassigned to the one ambiguous receipt. CSV downloaded and inspected. Export includes fee explanation.
- QuietCaption: actual Vosk inference on Piper/sherpa synthetic speech produced all 19 reference words in about 2.5–3.1 seconds; three editable cues at 42-character setting. Segment playback worked, text editing persisted in downloaded SRT. This single clean synthetic clip is not a real-world accuracy evaluation. No punctuation is supplied by the recognizer, so sentence breaks require editing.
- ShareSafe: a 710×170 mask at (60,168) on the fictional chat exported a PNG. Independent browser decode confirmed every selected pixel is opaque black. Saved image was inspected. Missed regions remain an explicit limitation.
- GridRecover: actual Tesseract LSTM inference took about 0.24–0.31 seconds and yielded 21 word boxes; recovered five rows and four columns, 18 populated cells and two empty TOTAL-row middle cells. Exported CSV matched the fixture. Selecting a cell highlighted its source box. Failure test: incorrect boundaries 400,650,850 merged `Desk lamp 3` into one cell and shifted numbers; restoring 330,580,780 corrected it. High OCR confidence does not catch wrong table geometry.
- Offcut: the final fixture uses offcuts 620×450 and 600×300 mm, new sheets 1000×600 mm, 3-mm kerf, and eight requested parts. All parts fit using two offcuts and one new sheet. Same heuristic without offcuts needs two new sheets. Utilization over used material is 64.4%; this is not a global optimum or measured carbon reduction. SVG was downloaded and geometry validated by engine tests.

Screenshots are actual rendered DOM captures of the working apps using html2canvas 1.4.1 (MIT) as a temporary development tool. Cover cards are labeled workflow illustrations. Samples are fictional. No production user study has been run.

## Deployment

Public entry: https://123.207.221.202/fieldworks/

Trusted Let's Encrypt short-lived IP certificate; renewal uses isolated Certbot 5.10 and a six-hour systemd timer. Backend inference is serialized. Service MemoryHigh=448MiB, MemoryMax=640MiB, CPUQuota=100%, TasksMax=64. Measured cgroup peak after actual inference about 242MiB; idle process about 10MiB (cgroup cache can retain more). Host still had roughly 2.3GiB available memory. Project/dependencies occupied under 0.3GiB before removal of temporary model ZIPs, below the user's 10GB allowance. OpenClaw Gateway, wxbot and wxbot-monitor were active after deployment.

Uploads are ephemeral; no request body logging; cross-origin browser POSTs are refused. This remains a public prototype with no account authentication, production availability guarantee or privacy certification. Use synthetic/non-sensitive examples.
