# IIUCSIMU

**A drone flight simulator for learning to fly and to map.** Fly a DJI-style drone over mountains with real flight physics, wind and a transmitter, and learn the ideas behind good mapping flights: height, overlap and ground resolution (GSD).

Developed by **RACDOX** for **IIUC students**.

![The welcome screen](screenshots/welcome.jpg)

## Download

Get the newest version from the **[Releases page](../../releases/latest)**:

| Your computer | File |
|---|---|
| Mac with Apple silicon (M1 or newer) | `IIUCSIMU-x.y.z-Mac-AppleSilicon.dmg` |
| Windows 64-bit | `IIUCSIMU-Setup-x.y.z.exe` (installer), or `IIUCSIMU-Windows-x.y.z.zip` (no install) |

**First time on a Mac:** open the DMG, drag the app to Applications, then right-click the app, choose **Open**, and click **Open** again. (The app is not signed with an Apple certificate, so a normal double-click is blocked once.)
**First time on Windows:** if Windows shows a blue warning, click **More info**, then **Run anyway**.

You need a keyboard, or a USB radio transmitter (tested with the Flysky FS-i6X). A computer with a graphics card gives the smoothest picture. The app works offline.

## What it does

### Learn to fly, with real flight behaviour
Choose how much help you get: **Loiter** (let go of the sticks and the drone holds its place and height), **Altitude Hold**, **FPV / Stabilize** (no help) or **Return to home**. The drone leans, brakes and overshoots like a real one, and a crash is a real tumble: three crashes and it resets.

![Flying the drone](screenshots/flight.jpg)

A cinematic fly-in takes you from the welcome screen down to the launch pad when you press **Begin Training**.

![Begin Training](screenshots/begin-training.jpg)

### Feel the wind
Switch the wind from **Light** to **Breezy** to **Strong**. Gusts roll in and fade, the drone leans into the breeze and gets pushed around, and you can see and hear the air: streamlines bend around the drone, and soft clouds drift with the gusts.

![Flying in strong wind](screenshots/wind.jpg)

### Watch what the drone's camera sees
The small window shows the drone's own camera. Press the swap button (or **X**) to fill the screen with it, like a real viewfinder, and see the ground you are mapping. The panel shows the camera footprint and the GSD as you climb.

![The drone's camera view](screenshots/drone-camera.jpg)

### Return to home, filmed like a movie
Flip to Return to home and the drone climbs, flies back and lands by itself, while the camera cuts to a new angle every 5 seconds: side view, chase, low angle, orbit, head-on, overhead and wing view.

![Return to home, side view](screenshots/return-home-side.jpg)
![Return to home, low angle](screenshots/return-home-low-angle.jpg)

### Set up your transmitter in a minute
A guided setup with a picture of the transmitter shows exactly which stick or switch to move, and what it does in the simulator.

![Controller setup](screenshots/controller-setup.jpg)

### And more
- Three drones to fly: **DJI Mavic 3 Pro**, **F450 with gimbal** and **F450 plain**, or load your own `.glb` model.
- Lessons: free flight, ring course, mapping mission and return to home.
- Quality presets and automatic resolution to keep the picture smooth on any computer.

## Updates
The app checks for updates when it starts (it works offline if it cannot reach the internet). A newer version shows a small notice. If a version has a serious problem it is withdrawn, and the app asks you to download the newest one here.

---
© RACDOX. All rights reserved. The software is provided for IIUC students; copying, reselling or reverse engineering it is not allowed.
