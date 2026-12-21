# 🚦 Smart Junction

### Evidence-first traffic for Bengaluru: violation review, no-plate checks and signal timing, in one interactive prototype

**Team Tech Vanguard · Karnataka Hackathon**

[**▶ Open the live demo**](https://rakshita-0206.github.io/Karnataka_Hackthon/) · No install, no login, works on phone and laptop

---

## The problem

Indian junctions lose time, fuel and lives to three connected problems:

| Problem | What happens today |
|---|---|
| **Traffic violations** | Helmet, wrong-side and red-light violations are caught only when a police officer is present. |
| **Fixed-timer signals** | A 30-second green is given to an empty road while a long queue waits. Ambulances get stuck. |
| **Vehicles with no number plate** | A fine cannot be sent, and the vehicle may be stolen or cloned. |

## Our idea

**Evidence-first traffic:** one low-cost platform on the CCTV a city already has, built for Tier-2 and Tier-3 cities. One camera does three jobs: **violation detection with officer review**, **no-plate checks with a chassis-number lookup**, and **signal timing recommendations (in simulation)**. The model only suggests: **a human approves every action, every decision is logged, and accuracy is published per condition**. The demo is set at the **Silk Board junction in Bengaluru** (Karnataka KA-01 to KA-05 plates) and works in **English and Kannada**. The women-safety SOS module is parked for now; it is listed under Roadmap in the app and its code is kept in `index.html` behind a flag.

We do not claim that it stops vehicle theft, that it controls live signals, or any accuracy we have not measured on our own test set.

## Try it in 2 minutes

Open the demo, then open **How it works → The 2-minute demo** and press **Go** on each step. The tabs:

### 1. Violation detection (module A)
A simulated overhead camera watching a junction.
- Every vehicle gets a tracking ID. The number plate is read several times and the **most common reading wins**, so one blurry frame does not cause a wrong fine.
- Catches **no helmet**, **triple riding**, **wrong-side driving** and **red-light jumping**, and classifies every rear plate as **readable / missing / obscured / non-standard**.
- Switch the **condition** between day, night, rain and dense traffic. The detector makes more mistakes at night and in rain, on purpose.
- Every event gets a **confidence score**: high goes to an officer, middle is marked uncertain, low is dropped, and the split is shown.
- Each case is an **evidence package**: snapshot (everything except the flagged vehicle blurred), time, place, confidence and model version. **Nothing is sent until an officer approves it.**

### 2. Officer review (module A)
- **Approve** sends the notice; **reject** (with a reason) closes the case and keeps the snapshot as a retraining example.
- **15-day notice timer** on every case; press "Let 5 days pass" to see cases lapse.
- **Appeals:** the owner appeals and a **different officer** must hear it.
- **Audit log** of who, what, when and model version, with CSV download. **Role-based access:** switch between Officer 1, Officer 2, Supervisor and City planner at the top.

### 3. No-plate & chassis check (module B)
- A missing plate raises an alert. **Only after an officer confirms it** is the next checkpoint asked to "check this vehicle" (never "intercept"; no chase).
- The alert **expires** if the vehicle never arrives.
- At the checkpoint: chassis-number photo, **OCR with officer correction**, lookup in a **mock registry** with four results: **match / stolen / mismatch / no record**, plus "cannot verify" when the registry is down.
- **Plate cloning check:** compares a read plate with the make, type and colour seen on camera.

### 4. Smart traffic signals (module C, simulation only)
Two identical junctions get exactly the same traffic: one on a **fixed 30-second timer**, one on our **adaptive controller** (max-pressure style). Watch the waiting queues and compare.
- Demand patterns: morning rush, balanced, stadium event, **off-peak** and **incident**.
- **Timing recommendation dashboard** for a traffic engineer. It never sends a command to a real signal.
- **Counts from the enforcement camera** feed the signal module, so no extra sensor is needed.
- **Ambulance green corridor**, **pedestrian button**, **accident (blocked lane)** buttons.
- **Play a full day:** morning and evening rush with an hour-by-hour chart.
- Shows **fuel, CO₂ and time saved**.
- **Green wave:** four signals on one road timed so cars meet green at each one.

### 5. Accuracy & hotspots (module D)
- **Run benchmark** plays 30 simulated minutes per condition and reports **precision, recall, share sent to an officer and alerts per hour** for day, night, rain and dense traffic, plus plate-state and OCR accuracy and the **weak spots**.
- A **confidence threshold** slider shows the trade-off between officer workload and missed violations.
- These numbers are measured against the simulator's own ground truth. They are **not real-world accuracy**; real figures will come from our own labelled footage.
- **Hotspots** by junction and hour (sample data), with a suggested action per junction: enforce, or fix timing first.

The whole page works in **English and Kannada** (ಕನ್ನಡ), switch at the top. Kannada translations should be checked by a native speaker before the submission.

**Fine amounts** shown in the demo (helmet ₹500, triple riding ₹1000, signal jump ₹1500, wrong side ₹1000) are **sample figures**, labelled "sample fine" everywhere and kept in one config object (`FINE_CFG` in `index.html`). They are not the notified Karnataka fines and will be replaced once confirmed.

## How the real system works

```
 Camera ──► YOLOv8 detects vehicles ──► ByteTrack follows each one
                                              │
                    EasyOCR reads plate (voting over many frames)
                                              │
              helmet / direction / stop-line check ──► violation
                                              │
                          Officer reviews and approves
                                              │
                  Owner gets email / SMS with a pay link
```

The signal controller reads queue lengths from the same cameras.

## Built-in safeguards

- **No automatic fines:** no notice is sent until an officer approves it. The counter at the top of the page stays at 0.
- **Traceability:** audit log and model version on every event; appeals heard by a second officer.
- **Privacy:** bystanders are blurred in evidence, only flagged clips are kept, and old data is deleted after 90 days. Role-based access to the audit log.
- **Safe wording:** no-plate alerts say "check this vehicle", never "intercept".
- **Legal modesty:** designed to support electronic-enforcement rules; no claim of legal compliance. The 15-day notice rule (Rule 167A, CMVR) is as reported; we have not read the official text.
- **Honest numbers:** every accuracy table is labelled "simulated scene", and fine amounts are labelled "sample fine".

## About this repository

This repository holds the **prototype**: a single self-contained file.

| File | Purpose |
|---|---|
| `index.html` | The whole prototype (HTML, CSS and JavaScript, no libraries) |
| `.nojekyll` | Lets GitHub Pages serve the file as-is |

**Run it locally:** download `index.html` and double-click it.

**Publish it:** *Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.*

## Important

This is a **simulation for demonstration**. Vehicles, owners, plates, registry records, fine amounts and hotspot figures are sample data, and no email, SMS or alert is really sent.

## Full project

The complete code (YOLOv8 + EasyOCR detection, database, officer dashboard with human approval, real-GPS SOS page, police control room, streetlight and pothole reporting, Docker deployment) is here:
https://github.com/pawankushwahh/Traffic-management-and-women-safety

## Team Tech Vanguard

Pawan Kushwah · Rakshita K Biradar · Neeraj Parmar · Ravi Rajpoot · Nirmal Mewada
