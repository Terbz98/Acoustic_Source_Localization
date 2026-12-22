<p align="center">
  <img src="assets/readme/hero.svg" width="100%" alt="Acoustic Source Localization: two microphone arrays 1 m apart each measure the direction of a sound; their bearings cross 36.9° apart at a source 1.5 m away, which gives the distance">
</p>

# Acoustic Source Localization

Two spherical microphone arrays each measure **which direction** a sound comes from. Where their two bearings cross gives **how far away** it is. A live Python program does this about ten times a second and turns an Insta360 X4's 360° view to face the sound, while an offline MATLAB pipeline reproduces and audits every result.

**Project documents** (NTHU EE undergraduate project, group B712): [report](docs/report_B712.pdf) · [abstract](docs/abstract_B712.pdf) · [poster](docs/poster_B712.pdf)

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/demo.gif" width="100%" alt="Live tracker in a sound-proof room: the X4 view turns to the person talking, with the top-view radar, the 360° strip and the list of sounds">
      <p><b>Indoors.</b> The view turns to whoever is talking; top right, the two arrays' bearings cross at the voice.</p>
    </td>
    <td width="33%" valign="top">
      <img src="docs/bus.gif" width="100%" alt="Live tracker outdoors: the camera view follows a minibus as it drives past, with the top-view radar (mics 1.6 m apart), the glowing 360° strip and the list of sounds">
      <p><b>Road.</b> The view follows a minibus driving past; the 360° strip glows where the sound is.</p>
    </td>
    <td width="33%" valign="top">
      <img src="docs/elevation.gif" width="100%" alt="Live tracker outdoors: claps from a second-floor stairway landing read about 42° up against about 44° true, and the view tilts up to the landing">
      <p><b>Elevation.</b> Claps from a second-floor landing read 41–43° up, against about 44°. Bystanders blurred.</p>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/readme/results.svg" width="100%" alt="Measured results: direction error under 3° and distance error 2–4% on tape-measured takes at 1.5 m (arrays 1 m apart); median direction error 2–12° for passing cars outdoors; elevation within 1° for claps 22° and 44° up an outdoor stairway">
</p>

## Why two arrays

A single microphone array can tell you direction, but not distance. At 1.5 m, the only range cue it has is the curvature of the arriving wavefront, about **1 mm** of extra path across an 11 cm sphere. Nine methods built on that cue all failed the same way: they returned the edge of their search grid on every take (3.00 m, and 10.0 m once the grid was widened to 10 m).

A second array at a known distance turns range into geometry. With the arrays 1 m apart, a source 1.5 m away is seen **36.9° differently** by each one, and that disagreement *is* the distance. It also explains the project's biggest source of error: any unmeasured twist between the two arrays eats directly into those 36.9° (see [Key findings](#key-findings)).

## How it works

<p align="center">
  <img src="assets/readme/pipeline.svg" width="100%" alt="How it works: capture with the Zylia's 19 capsules and the Zoom's 4 ambisonic channels; compute a map of sound power from every direction; multiply both maps over a grid of room positions; steer the 360° view and log each sound">
</p>

1. **Direction, per array.** For every 21 ms frame (a new one every ~10 ms), a *steered-response power* (SRP) map is computed over all directions: how much sound arrives from each one. The Zylia ZM-1 uses the exact rigid-sphere model of its 19 capsules; the Zoom H3-VR uses 1st-order spherical harmonics. Quiet, clipped and reverberant frames are gated out or down-weighted.
2. **Distance, from two viewpoints.** Each array's whole azimuth map, not just its peak, is laid over a grid of candidate positions in the room, and the two are multiplied. The peak of the product is the source. A slightly-off frame widens the ridge instead of moving the answer.
3. **Camera.** The X4 can't turn, and doesn't need to: it already sees 360°. The program cuts a normal perspective view out of the panorama, centred on the sound, like Insta360's "reframe" but live. Every sound is also logged (azimuth, elevation, distance) on screen, in the terminal and in a CSV file, with a picture from the camera.

The Python live tracker is a validated port of the MATLAB pipeline: on the same recordings it reproduces the MATLAB results (table below).

## Quick start

> Full guide, settings and troubleshooting: [`INSTA360/README.md`](INSTA360/README.md). The live tracker runs on macOS.

**1. Set up once**

```bash
git clone https://github.com/Terbz98/Acoustic_Source_Localization.git
cd Acoustic_Source_Localization/INSTA360
python3 -m venv .venv && .venv/bin/python -m pip install -r requirements.txt
```

**2. Connect the hardware**

| Device | Setting |
|---|---|
| Zylia ZM-1 | Plug in. On macOS, approve the driver: *System Settings → General → Login Items & Extensions → Driver Extensions → ZYLIA ZM-1 Driver* |
| Zoom H3-VR | *Menu → USB → Audio I/F → 4ch Ambisonics*, then *Ambisonic Mode → AmbiX* |
| Insta360 X4 | Plug in USB-C and choose **Webcam** on the camera's screen. Set *Auto Power Off → Never* |

**3. Run** (double-click `START_TRACKER.command`, or):

```bash
.venv/bin/python live_tracker.py
```

Clap or talk near the mics. The view turns toward you, and each sound gets its own line. Azimuth runs 0–360°, turning left from straight ahead (90 = left, 180 = behind, 270 = right):

```
[22:30:52] SOUND #2   az 339.7   el  +0.7   dist 1.44 m   (1.50 s)
[22:30:54] SOUND #3   az 341.9   el  +0.9   dist 1.45 m   (1.16 s)
```

| Key | Action |
|---|---|
| `Q` | quit |
| `R` | start / stop recording both arrays, the camera's mic and the window |
| `B` | look out of the other side of the X4 |
| `U` | upside-down (X4 mounted upside down) |
| `-` `=` | zoom out / in |
| `C` | clear the maps |

Rig measurements (baseline, mic yaw, camera position) go in [`INSTA360/rig_config.py`](INSTA360/rig_config.py).

## Results

### Recorded takes, tape-measured

Source about 1.5 m away. "Live" means the recording was replayed through the real-time Python tracker; the value is the median of its ~10 Hz updates.

| Take | Truth (az, dist) | MATLAB az error | MATLAB dist | Live az error | Live dist |
|---|---|---|---|---|---|
| back clap | 180°, 1.50 m | +0.7° | **1.56 m** (+4%) | +0.9° | **1.58 m** |
| in front of Zylia | −18.4°, 1.58 m | −0.7° | **1.52 m** (−4%) | +0.9° | **1.52 m** |
| in front of Zoom | +18.4°, 1.58 m | −2.7° | **1.62 m** (+3%) | −2.8° | **1.66 m** |
| centre, raised ~17° | 0°, 1.70 m | −0.7° | **1.66 m** (−2%) | −0.9° | **1.76 m** |

- **Azimuth is inside 6.2° on every take**, including the ones where distance failed.
- **Elevation** reads +15.6° against about +16–17° measured three independent ways (Zylia only; see limitations).
- Takes with an **unmeasured rig rotation** give +60 to +109% distance error with the same method. That's why the recording protocol below exists.

<details>
<summary><b>Live, in a sound-proof room: view typically 1° from the mouth, voice distance typically 0.15 m off</b></summary>

28 September 2026: 3 min 15 s of talking, clapping, walking behind the rig and a phone playing bird song, with the mics 1 m apart and the X4 in the middle. The truth comes from the X4 pictures the tracker saves for every sound: where the mouth or phone is in the picture (direction), and the person's height and feet in the 360° frame (distance). No tape measure, so read these as good estimates.

| Check | Result |
|---|---|
| Talking: view centre vs. the mouth | typically 1°, all within 4° |
| Phone held still | typically 5°, mostly within 6° (one 18° miss) |
| Phone swept around | typically 9° (the view trails a moving source) |
| Distance of a voice 1.3–1.8 m away | typically 0.15 m off (from 0.3 m short to 0.6 m far) |
| Stomps and steps on the floor | direction right, distance 0.2–1 m too far |

</details>

<details>
<summary><b>Live elevation test outdoors: within 1° for claps 22° and 44° up</b></summary>

26 October 2026: claps from the first- and second-floor landings of an outdoor stairway, roughly straight ahead of the rig (mics 1.6 m apart). The truth is where the clapper's chest is in the X4's 360° picture saved with each sound (one pixel row = one elevation).

| Where | Truth (360° picture) | Zylia elevation, median | Spread |
|---|---|---|---|
| First-floor landing | ≈ 22° | **22.1°** (+0.1°) | mostly within 7.5°; 2 low (1°, 13°) |
| Second-floor landing (first claps) | ≈ 44° | **43.4°** (−0.6°) | 41–44° |

Distance wasn't tested here: both landings were too far for a 1.6 m gap to range reliably (beyond about 3× the gap).

</details>

<details>
<summary><b>Live azimuth test outdoors, passing cars: median error 2° to 12°</b></summary>

6 October 2026: cars and a minibus passing in two lanes in front of the rig (mics 1.6 m apart), 4.5 m and 7.25 m from the camera. The truth is each car's position in the X4 video together with its measured lane distance, compared with the Zylia's azimuth at the same moment.

| Car position | 4.5 m lane | 7.25 m lane |
|---|---|---|
| 25–65° to the left | **8°** | **12°** |
| Straight ahead (±12°) | **5°** | **2°** |
| 25–65° to the right | **9°** | **2°** |

Median azimuth error. Passes were left out when something louder covered the car: a car in the closer lane, a loud car hidden behind trees, or people talking by the rig. The audio and video clocks drifted by up to 2.4 s within these recordings, so each pass was lined up in time on its own. Distance wasn't usable for traffic: both lanes were beyond 3× the gap.

</details>

## Poster

<p align="center">
  <a href="docs/poster_B712.pdf"><img src="docs/poster_B712.png" width="600" alt="Exhibition poster, group B712: Real-Time 3D Sound Source Localization Using Two Spherical Microphone Arrays and a 360° Camera, with the method, the three test environments and their results"></a>
</p>

## Hardware

| | Array | Channels | Used for |
|---|---|---|---|
| **Zylia ZM-1** | 3rd-order spherical, 19 capsules on a 5.6 cm rigid sphere | 19 raw (live) / 16 ACN-SN3D (converted) | azimuth, elevation, one ray of the triangulation |
| **Zoom H3-VR** | 1st-order ambisonic | 4 AmbiX | azimuth, the second ray of the triangulation |
| **Insta360 X4** | 360° camera, USB webcam mode | 2880 × 1440 panorama @ 30 fps | the view that follows the sound |

The two arrays stand side by side, facing the same way: 1 m apart for the lab takes, 1.6 m for the outdoor tests. Tape-measure the gap and enter it as `BASELINE_M`. The camera can go anywhere; you enter its position in the config.

## Repository layout

```
Acoustic_Source_Localization/
├── INSTA360/          live tracker (Python)             → INSTA360/README.md
│   ├── START_TRACKER.command    double-click to run
│   ├── live_tracker.py          main program
│   ├── rig_config.py            your rig's measurements
│   ├── analyze_recording.py     MATLAB-style figures for any recording
│   └── ...                      doa_core.py, fusion.py, camera_view.py, sound_map.py
│
├── matlab/            offline analysis (MATLAB)         → matlab/README.md
│   ├── main_2mic.m              start here: two recordings → az, el, distance
│   ├── test_all_takes.m         regression scoreboard over every take
│   ├── run_doa.m, triangulate.m, ...   the building blocks
│   └── investigations/          one-off studies behind the method
│
├── assets/readme/     README graphics (SVG)
├── docs/              demo GIFs; project report, abstract and poster (PDF, poster also PNG)
├── tools/             usb-speed-check.ps1 (Windows: check the Zylia's USB link)
└── data/              your recordings go here (not in git)
```

| I want to… | Go to |
|---|---|
| track sounds live with the mics and the 360° camera | [`INSTA360/README.md`](INSTA360/README.md) |
| analyse recordings, reproduce the results | [`matlab/README.md`](matlab/README.md) |
| understand why the method is built this way | [Key findings](#key-findings) below |

## Data

The recordings (~4.6 GB of WAV) aren't in the repository. Put your own in **`data/`**. Both the MATLAB scripts and the Python validation look there, and in the repo root.

- **Zylia ZM-1:** convert with *ZYLIA Ambisonics Converter* to `…_(ACN-SN3D-3).wav` (16-ch ACN/SN3D, 3rd order) for MATLAB. The live tracker and `--record` use the raw 19-channel file.
- **Zoom H3-VR:** its own 4-ch AmbiX WAV, as recorded.

## Offline analysis in MATLAB

> Full guide: [`matlab/README.md`](matlab/README.md)

1. Put the recordings in `data/`.
2. Open **`matlab/main_2mic.m`**, choose a take in section 1, press **Run**.
3. It prints az / el / distance with a trust verdict, and draws the per-frame estimates, the polar power maps and the fused position map.

After changing any code, run `matlab/test_all_takes.m`: it re-runs every take and prints one scoreboard. Needs base MATLAB plus the Signal Processing Toolbox.

## Recording protocol

Every rule exists because something went wrong without it.

1. **Tape-measure the baseline.** Distance scales linearly with it.
2. **Aim both mics the same way, and measure the leftover rotation** (`live_tracker.py --calibrate 1.5 0`, or `check_mic_yaw.m` on a front + back take). It's the dominant error term.
3. **Never rebuild the rig mid-session without re-measuring.** The rotation doesn't survive a teardown.
4. **Keep the source in front of the pair**, with range under about 3× the baseline. Grow the baseline for longer range.
5. **Watch the H3-VR's input gain.** It clipped on every clap.
6. **Mark which mic is where** on the floor. Swapped layouts can't be told apart afterwards.

## Key findings

<details>
<summary><b>The relative rotation between the arrays is the dominant error.</b></summary>

<br>

The distance information *is* the angle the two arrays disagree by: 36.9° at 1.5 m on a 1 m baseline. An unmeasured twist eats straight into it. A source at 1.50 m reads 1.75 m through a 5° twist, 2.09 m through 10°, and 2.57 m through 15°. Takes where the rotation was measured: −4, +3, −2, +4%. Where it wasn't: +60, +85, +109%. The Zoom also carries a standing offset of about +4.75° that no aiming removes.
</details>

<details>
<summary><b>Frequency-dependent order fixed the 3rd-order direction estimates.</b></summary>

<br>

A spherical array only carries usable order-*n* information above `f_n = n·c/(2πa)`. The original 800–4000 Hz band sat below the order-2 and order-3 cut-ons, which left 11 of 16 channels as pure noise. Each frequency bin now uses only the orders it can physically support.
</details>

<details>
<summary><b>The Zylia's effective radius is 5.6 cm, not 4.9 cm.</b></summary>

<br>

GCC-PHAT arrival delays across all 19 capsules match the rigid-sphere model at **r = 0.056 m with 0.99 correlation**. The 0.049 m in the SAF preset predicts delays 13–15% short. The correction improved azimuth RMSE on every take.
</details>

<details>
<summary><b>The floor reflection can't replace the second array</b> (at normal mic heights).</summary>

<br>

The floor echo is strong (bare hardwood, ~96% pressure), but the **ceiling** echo arrives only 0.25 ms after it. The two blur together into a blend with no fixed direction. Dropping the mic to 0.35 m separates them by 4 ms.
</details>

## Limitations

- **Blind axis:** a source on the line through both mics gives both the same bearing at every range, so distance isn't available there. The tracker then falls back to direction only and says so.
- **Range:** trustworthy up to about 3× the baseline (≈ 3 m with the mics 1 m apart, ≈ 4.8 m at 1.6 m).
- **Elevation comes from the Zylia only.** The H3-VR's 1st-order vertical beam is too broad to beat the room.
- **An unmeasured twist between the arrays is invisible** to every check. The results look self-consistent and are wrong. Measure it.
- The live tracker is **macOS-only** for now (CoreAudio devices + AVFoundation camera capture).

---

<p align="center"><sub>Undergraduate research project · spherical microphone arrays · MATLAB + Python</sub></p>
