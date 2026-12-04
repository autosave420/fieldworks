# Fieldworks

[Live demos](https://123.207.221.202/fieldworks/) · Full source is in **fieldworks-source.zip** (download and extract it, including all five app folders, backend and tests).

Five separate working hackathon prototypes built December 4, 2026 with AI coding assistance. They share a small UI shell and host, not a single recycled submission. No production adoption or user research is claimed.

| Tool | Purpose | Contest | Runtime |
|---|---|---|---|
| LedgerLens | Explainable order/payment CSV reconciliation | LaunchPad | Browser only |
| QuietCaption | Editable word-timed SRT/VTT captions | SLAY | Vosk speech AI + browser |
| ShareSafe | Raster redaction with exported-pixel verification | SafeSpace | Browser only |
| GridRecover | Table OCR with editable geometric columns | AI OpenBuild | Tesseract LSTM + browser |
| Offcut | Guillotine plans using existing scraps | Green Shift | Browser only |

## Run

`npm start` serves static apps at http://127.0.0.1:4330 (OCR/ASR need the Python server). No npm dependencies.

Linux full deployment:

```sh
sudo apt install python3-venv ffmpeg tesseract-ocr tesseract-ocr-eng tesseract-ocr-chi-sim
python3 -m venv .venv
.venv/bin/pip install -r backend/requirements.txt
mkdir -p models
# Download official small English model; extract inside models/
curl -fL https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip -o models/model.zip
unzip models/model.zip -d models
.venv/bin/python backend/server.py
```

Server binds 127.0.0.1:8765; reverse proxy `/fieldworks/` with trailing slash to this port. Keep a single inference process; set systemd MemoryHigh=448M, MemoryMax=640M, CPUQuota=100%, TasksMax=64. Nginx body limit 15 MB and read timeout 90 seconds. The public demo uses a trusted HTTPS IP certificate, with a six-hour renewal check. Use synthetic/non-sensitive examples. Temporary inference files are deleted after each request; no body logging. No authentication or commercial service is claimed.

`npm test` runs meaningful engine tests for ambiguity, cents, date validation, no-overlap layouts, rotation, redaction rounding/opacity, empty OCR cells, and subtitle timestamps. Browser and actual inference checks are recorded in VALIDATION.md. Walkthrough pages include test inputs and known failures.

## Reuse and licenses

New application code: MIT (LICENSE). Shared shell common/ui.js and common/style.css across five apps. No third-party JavaScript dependencies.

External runtime: Vosk API and vosk-model-small-en-us-0.15 (Apache-2.0); Tesseract and tessdata (Apache-2.0); Pillow (HPND); FFmpeg installed by the server's Ubuntu package manager (license depends on packaged build). Models are downloaded from the official source and are not committed. All sample images and audio script are fictional and created for these demos; audio is local synthetic speech, not a person's voice recording.

Do not treat matching suggestions as accounting actions, manual redaction as guaranteed anonymity, OCR/ASR confidence as accuracy, or packing as a global optimum. See each project's walkthrough for limits. SafeSpace's website has conflicting creation dates; actual work date is disclosed without backdating.

## Optional video asset

QuietCaption includes an 80-second screenshot walkthrough at caption/demo.mp4. It uses actual app screenshots, the synthetic sample audio and actual fixture subtitle output, and is not a continuous screen recording. The dedicated HTTPS Nginx route serves it with byte-range support. To use the supplied Nginx configuration, copy caption/demo.mp4 to /var/www/fieldworks-media/quietcaption-demo.mp4 (readable by Nginx). This media route is optional for OCR/ASR operation.
