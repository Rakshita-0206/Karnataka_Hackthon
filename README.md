# Smart Junction: Traffic Violation Detection and Women Safety (Prototype)

An interactive, browser-based prototype of a smart city junction. It shows how AI cameras,
smart traffic signals and a women-safety SOS system could work together.

**Live demo:** https://ranjitabiradar06-dev.github.io/Traffic-violation-detection-/

No installation needed: open the link, or download `index.html` and open it in any browser.

## What you can try

### 1. Violation detection
A simulated overhead traffic camera.
- Vehicles are tracked with IDs, and number plates are read several times; the most common reading wins.
- Catches **riders without helmets**, **wrong-side driving** and **red-light jumping**.
- Issues e-challans with an evidence photo. Click a challan to see the notice sent to the owner and the one sent to the police.
- Unreadable plates go to a **manual review queue** instead of being dropped.
- Buttons send in specific violators on demand.

### 2. Smart traffic signals
Two junctions get exactly the same traffic: a fixed 30-second timer versus a smart controller.
- The smart controller serves the longest queue and ends green when the queue clears.
- **Ambulance green corridor**, **pedestrian crossing button**, **accident (blocked lane)**.
- **Play a full day:** 24 hours with morning and evening rush, with an hour-by-hour chart.
- **Fuel, CO₂ and time saved** estimates.
- **Green wave:** four signals along one road timed so cars meet green at each one.

### 3. Women safety SOS
- Hold-to-send **SOS** that dispatches the nearest patrol unit on a schematic zone map.
- **Silent SOS**, **loud siren**, and a **safety PIN** to cancel (demo PIN: 1234).
- **Safest-route planner** using zone safety scores (day and night).
- **Trip guard:** asks "Are you OK?" if you stop unexpectedly or leave the route, and sends SOS if you don't answer.
- **Fake call**, **trusted contacts**, **report an unsafe spot**, **nearby safe places**.
- Helplines: **112** (emergency), **1091** (women helpline, police), **181** (women helpline).

The whole page also has a **Hindi / English** switch.

## Important

This is a **simulation for demonstration**. Vehicles, owners, plates, contacts and safety scores are
sample data, and no email, SMS, call or alert is really sent. In a real emergency, call **112**.

## Full project

The full code (YOLOv8 + EasyOCR detection, database, officer dashboard with human approval,
real-GPS SOS page, police control room, streetlight and pothole reporting) is here:
https://github.com/pawankushwahh/Traffic-management-and-women-safety

## Team Tech Vanguard

Pawan Kushwah · Rakshita K Biradar · Neeraj Parmar · Ravi Rajpoot · Nirmal Mewada
