<p align="right">
  <img src="assets/readme/lang-en-on.png" alt="English" height="34">&nbsp;
  <a href="README.fr.md"><img src="assets/readme/lang-fr-off.png" alt="Français" height="34"></a>
</p>

<p align="center">
  <a href="media/EyesOfGod_overview.mp4"><img src="assets/readme/hero.png" alt="EyesOfGod, Radio Sensing Toolkit: locate people under rubble, through walls and smoke, using radio instead of cameras" width="100%"></a>
</p>

# EyesOfGod · Radio Sensing Toolkit

EyesOfGod is an open-source utility toolkit that turns ordinary Wi-Fi radio signals into a measurement of **presence, breathing, heartbeat and motion**, through walls, smoke and rubble, without cameras.

Its primary purpose is **saving lives: locating survivors trapped under debris** after earthquakes, building collapses and other disasters, where optical and thermal sensors cannot see. The same measurements support **medical monitoring, detection and security** applications, and a compact **embedded variant is designed for deep-space probes**.

<p align="center">
  <a href="media/EyesOfGod_overview.mp4"><img src="assets/readme/btn-overview.png" alt="Watch the overview" height="44"></a>&nbsp;
  <a href="releases/VTLO_EyesOfGod-android-arm64.apk"><img src="assets/readme/btn-apk.png" alt="Android app" height="44"></a>&nbsp;
  <a href="https://vtlo.github.io/VTLO_Eyes0fGod/"><img src="assets/readme/btn-web.png" alt="Open the web app" height="44"></a>
</p>

<table align="center">
  <tr>
    <td align="center" width="25%"><b>72 h</b><br><sub>critical window for<br>rescue after an earthquake</sub></td>
    <td align="center" width="25%"><b>about $9</b><br><sub>per ESP32-S3<br>sensing node</sub></td>
    <td align="center" width="25%"><b>0 cameras</b><br><sub>no images are captured<br>or stored</sub></td>
    <td align="center" width="25%"><b>MIT</b><br><sub>open source,<br>free to audit and adapt</sub></td>
  </tr>
</table>

---

## Applications

### Search and rescue

<a href="media/EyesOfGod_overview.mp4"><img src="assets/readme/rescue.png" alt="Search and rescue" width="100%"></a>

After an earthquake or a building collapse, the first seventy-two hours decide who survives. People trapped under slabs cannot be seen, and often cannot be heard. A chest rising by a few millimetres still disturbs the radio field around it.

Low-cost sensor nodes placed around the collapsed structure listen passively. The processing chain isolates the slow periodic signature of breathing from the noise, estimates where it comes from, and plots survivors on a map so that rescuers know **where to dig, and where not to**. The disaster-response module follows START-style triage.

<table align="center">
  <tr>
    <td align="center" width="33%"><img src="assets/readme/icons/rubble.png" width="84"><br><b>Listening through rubble</b><br><sub>Detects breathing under slabs, behind walls and inside voids</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/depth.png" width="84"><br><b>Location and depth estimates</b><br><sub>Survivor markers on a top-view map with confidence levels</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/mesh.png" width="84"><br><b>Deployable sensor mesh</b><br><sub>Dozens of low-cost nodes can be placed around a site quickly</sub></td>
  </tr>
</table>

**Other disasters.** The same principle applies to tornado debris fields, avalanche burials, collapsed tunnels and mine galleries, flood-damaged buildings, and structures filled with smoke or dust, where thermal cameras report no target.

**Limits to plan for.** Reinforced concrete attenuates the 2.4 GHz signal by roughly ten to twenty decibels per twenty centimetres. The system compensates with lower frequencies, more nodes and longer integration (each doubling of the listening time gains about 3 dB of contrast), but depth and accuracy depend on the site. EyesOfGod complements search dogs, acoustic and thermal tools; it does not replace professional rescue procedures.

### Medical monitoring

<img src="assets/readme/medical.png" alt="Medical monitoring" width="100%">

Without any contact, the system estimates **breathing rate and heart rate** from the motion of the chest, and flags falls and bed exits in care environments.

<table align="center">
  <tr>
    <td align="center" width="33%"><img src="assets/readme/icons/lungs.png" width="84"><br><b>Contactless breathing</b><br><sub>6 to 30 breaths per minute</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/heart.png" width="84"><br><b>Pulse and rhythm</b><br><sub>48 to 120 beats per minute, compared against a reference ECG</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/fall.png" width="84"><br><b>Falls and bed exits</b><br><sub>Event alerts for care settings</sub></td>
  </tr>
</table>

Radio sensing recovers the **mechanical motion** of the heart, not its electrical waveform: the rhythm is preserved, the fine ECG shape is not. Accuracy depends on distance, movement and environment. This is a research tool, **not a certified medical device**.

### Detection

<img src="assets/readme/detection.png" alt="Detection" width="100%">

Radio passes through walls, furniture and many obstacles that block light. The toolkit detects presence and motion behind walls, counts people per room, estimates 17-keypoint body pose, and highlights unusual radio events.

<table align="center">
  <tr>
    <td align="center" width="33%"><img src="assets/readme/icons/wall.png" width="84"><br><b>Through-wall presence</b><br><sub>Lower-frequency penetration for walls and debris</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/people.png" width="84"><br><b>People counting</b><br><sub>Multi-person tracking, about 3 to 5 per access point</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/pose.png" width="84"><br><b>Body pose</b><br><sub>17 keypoints from radio signals</sub></td>
  </tr>
</table>

### Security

<img src="assets/readme/security.png" alt="Security" width="100%">

A mesh of nodes covers a building as a perimeter, detects motion in restricted zones, counts occupants and raises alerts in real time. **No image is captured and nothing identifiable is recorded**, and processing can stay entirely local.

<table align="center">
  <tr>
    <td align="center" width="33%"><img src="assets/readme/icons/alert.png" width="84"><br><b>Intrusion alerts</b><br><sub>Zone-based events with timestamps</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/nocam.png" width="84"><br><b>No cameras, no images</b><br><sub>Privacy by design</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/shield.png" width="84"><br><b>Local and auditable</b><br><sub>Open source, runs on your own network</sub></td>
  </tr>
</table>

### Space probe embedded version

<img src="assets/readme/space.png" alt="Space probe embedded version" width="100%">

At Mars a command takes between three and twenty-two minutes to arrive; at Voyager 1, more than twenty-two hours. In X-band (8.4 GHz) a signal loses more than 270 dB over one astronomical unit, so a ground team cannot steer a listening session in real time. The analysis has to run **on board**.

The embedded variant is a design concept targeting about **2 MB of code and under 1 W**. The same phase and amplitude mathematics that reads a breath on Earth can read an atmosphere or an ice crust through **radio occultation**, and only anomalies are sent back to Earth.

<table align="center">
  <tr>
    <td align="center" width="33%"><img src="assets/readme/icons/chip.png" width="84"><br><b>Onboard analysis</b><br><sub>Slow-signal detection without ground control</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/orbit.png" width="84"><br><b>Radio occultation</b><br><sub>Signal phase through atmospheres and ice</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/signal.png" width="84"><br><b>Anomaly-only downlink</b><br><sub>Minimal telemetry volume</sub></td>
  </tr>
</table>

---

## How it works

<p align="center"><img src="assets/vtlo-rf-lab-band.gif" alt="Live CSI spectrum, waterfall, subcarrier map, vital-sign traces and link budget (illustrative signal)" width="100%"></p>

1. **Radio environment.** Every Wi-Fi packet carries Channel State Information (CSI): the amplitude and phase of each subcarrier.
2. **Capture.** An ESP32-S3 node streams CSI to a sensing server.
3. **Signal cleaning.** Phase correction, outlier rejection, subcarrier selection, Fresnel-zone modelling.
4. **Feature extraction.** A chest moving by 5 mm at 2.4 GHz shifts the phase by about 0.5 rad (Δφ = 4π·Δd / λ, with λ ≈ 12.3 cm), enough to extract breathing and pulse.
5. **Inference and outputs.** Presence, vital signs, pose and occupancy, delivered by REST and WebSocket to the Android and web client.

## Technical specifications

| Area | Specification |
|---|---|
| **Sensing nodes** | ESP32-S3 (8 MB, about $9) · ESP32-S3 SuperMini (4 MB, about $6) · ESP32-C6 with 60 GHz FMCW radar module (about $15) · HLK-LD2410, 24 GHz FMCW (about $3). The original ESP32 and ESP32-C3 are not supported. |
| **Radio layer** | IEEE 802.11n, HT20 · 56 subcarriers (52 data + 4 pilots) · 2.4 GHz, channels 1, 6 and 11 · CSI streaming at 20 Hz by default |
| **Signal processing** | SpotFi phase correction · Hampel outlier rejection · Fresnel-zone modelling · STFT spectrograms · subcarrier selection |
| **Multistatic mesh** | 4 to 6 nodes, N×(N−1) links · channel hopping widens effective bandwidth from 20 to 60 MHz · about 3 to 5 people per access point |
| **Software** | Rust workspace with Python v1 · Axum server (REST and WebSocket) · ONNX, PyTorch and Candle inference · Android and web client |
| **Outputs** | Presence and motion level · breathing 6 to 30 per minute · heart rate 48 to 120 bpm · 17-keypoint pose · occupancy count |
| **Rescue module** | Survivor detection, START-style triage, localisation through debris |
| **Licence** | MIT |

## What it detects

| Capability | Output | Typical use |
|---|---|---|
| Presence | Binary state with confidence | Security, rescue |
| Breathing | 6 to 30 breaths per minute | Rescue, medical |
| Heart rate | 48 to 120 beats per minute | Medical |
| Motion and activity | Activity levels | Detection, security |
| Falls | Event alerts | Medical, care |
| Body pose | 17 keypoints | Detection |
| Occupancy | People per room | Security, detection |
| Through-wall sensing | Presence behind walls and debris | Rescue, detection |
| Survivor search | Map markers with depth and confidence | Rescue |
| Multi-room tracking | Mesh-wide localisation | Security |

## This repository

This repository contains the **EyesOfGod client** and its visualisations. The sensing firmware, server and signal-processing stack come from the open-source RuView / WiFi-DensePose project (MIT; see `NOTICE`).

| Path | Content |
|---|---|
| `app/` | Universal Expo / React Native client for Android and the web: Live view, Observatory, Vault, Convergence, Vitals, Zones, MAT |
| `chambers/` | Observatory, Vault and Convergence visualisations and their single-file bundler |
| `releases/` | Android APK and web build, with SHA-256 checksums |
| `docs/` | Static web build served by GitHub Pages |
| `media/` | Overview video; `media/Classified/` holds the archive of earlier fictional films |

### Downloads

| File | Size | Notes |
|---|---|---|
| [`VTLO_EyesOfGod-android-arm64.apk`](releases/VTLO_EyesOfGod-android-arm64.apk) | 49 MB | Android 8 or later, sideload |
| [`VTLO_EyesOfGod-web.zip`](releases/VTLO_EyesOfGod-web.zip) | 3.6 MB | Unzip and serve from any static host |
| [Web app](https://vtlo.github.io/VTLO_Eyes0fGod/) | n/a | Runs in the browser, no installation |
| [`SHA256SUMS`](releases/SHA256SUMS) | n/a | Checksums for the files above |

### Build from source

```bash
cd chambers && npm install && npm run build      # bundle the visualisations into single offline files
cd ../app && npm install
npm run build:web                                  # output: app/dist/web
npx expo prebuild --platform android && cd android && ./gradlew assembleRelease
```

To use live data, bind your own ESP32-S3 node in **Settings** (or use *Bind a Sensor* in the Vault).

## Responsible use

EyesOfGod analyses radio signals, including those of nearby routers and devices. It works with signals that are already in the air and does not decrypt or alter any traffic, but it can reveal the presence and activity of people through walls.

**Use it only on networks and devices you own, or are explicitly authorised to survey, and comply with local law and privacy regulations.** Do not use it to monitor people without their knowledge and consent. Results are probabilistic, and the toolkit is a research tool: it is not a certified medical device and not certified rescue equipment.

## Media

- [Overview video](media/EyesOfGod_overview.mp4) · [version française](media/EyesOfGod_overview_fr.mp4): technical specifications, detection capabilities and the rescue, medical, detection, security and space-probe applications.
- [Classified archive](media/Classified/): earlier fictional films, including the documentary and INCIDENT 7-ECHO.

## Licence

MIT. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).

<p align="center"><sub>EyesOfGod · by VTLO · <a href="https://github.com/VTLO/VTLO_Eyes0fGod">github.com/VTLO/VTLO_Eyes0fGod</a></sub></p>
