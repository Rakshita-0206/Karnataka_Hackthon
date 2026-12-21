# 🚦 Smart Junction

### AI traffic violation detection, smart signals and women-safety SOS: one interactive prototype

**Team Tech Vanguard · Karnataka Hackathon**

[**▶ Open the live demo**](https://rakshita-0206.github.io/Karnataka_Hackthon/) · No install, no login, works on phone and laptop

---

## The problem

Indian junctions lose time, fuel and lives to three connected problems:

| Problem | What happens today |
|---|---|
| **Traffic violations** | Helmet, wrong-side and red-light violations are caught only when a police officer is present. |
| **Fixed-timer signals** | A 30-second green is given to an empty road while a long queue waits. Ambulances get stuck. |
| **Women's safety** | Help is slow, and sending an SOS can be hard or dangerous in the moment. |

## Our idea

One camera-and-signal system at every junction that **detects violations, adapts signals to real traffic, and gives women a one-tap way to call for help**, with a human officer approving every fine.

## Try it in 2 minutes

Open the demo and use the three tabs at the top.

### 1. Violation detection
A simulated overhead camera watching a junction.
- Every vehicle gets a tracking ID. The number plate is read several times and the **most common reading wins**, so one blurry frame does not cause a wrong fine.
- Catches **no helmet**, **wrong-side driving** and **red-light jumping**.
- Creates an **e-challan with an evidence photo**. Click one to see the notice sent to the owner and to the police.
- Plates that cannot be read go to a **manual review queue**. Nobody is fined by guesswork.

### 2. Smart traffic signals
Two identical junctions get exactly the same traffic: one on a **fixed 30-second timer**, one on our **smart controller**. Watch the waiting queues and compare.
- Serves the longest queue first and ends green as soon as the queue clears.
- **Ambulance green corridor**, **pedestrian button**, **accident (blocked lane)** buttons.
- **Play a full day:** morning and evening rush with an hour-by-hour chart.
- Shows **fuel, CO₂ and time saved**.
- **Green wave:** four signals on one road timed so cars meet green at each one.

### 3. Women safety SOS
- **Hold-to-send SOS** dispatches the nearest patrol unit on a zone map.
- **Silent SOS**, **loud siren**, and a **safety PIN** to cancel (demo PIN: `1234`).
- **Safest-route planner** using zone safety scores, for day and night.
- **Trip guard:** asks "Are you OK?" if you stop unexpectedly or leave the route, and sends SOS if you do not answer.
- **Fake call**, **trusted contacts**, **report an unsafe spot**, **nearby safe places**.
- Real helplines: **112** emergency · **1091** women helpline (police) · **181** women helpline.

The whole page works in **English and Hindi** (switch at the top).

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

The signal controller reads queue lengths from the same cameras. The SOS page uses the phone's GPS and alerts a police control-room dashboard.

## Built-in safeguards

- **Human approval:** no fine is sent until an officer approves it.
- **Privacy:** faces are blurred in evidence, and old data is deleted after 90 days.
- **Abuse protection:** the SOS endpoint is rate-limited per visitor.

## About this repository

This repository holds the **prototype**: a single self-contained file.

| File | Purpose |
|---|---|
| `index.html` | The whole prototype (HTML, CSS and JavaScript, no libraries) |
| `.nojekyll` | Lets GitHub Pages serve the file as-is |

**Run it locally:** download `index.html` and double-click it.

**Publish it:** *Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.*

## Important

This is a **simulation for demonstration**. Vehicles, owners, plates, contacts and safety scores are sample data, and no email, SMS, call or alert is really sent. **In a real emergency, call 112.**

## Full project

The complete code (YOLOv8 + EasyOCR detection, database, officer dashboard with human approval, real-GPS SOS page, police control room, streetlight and pothole reporting, Docker deployment) is here:
https://github.com/pawankushwahh/Traffic-management-and-women-safety

## Team Tech Vanguard

Pawan Kushwah · Rakshita K Biradar · Neeraj Parmar · Ravi Rajpoot · Nirmal Mewada
