# VOID CREW — Multiplayer Space Deduction

A browser-based social deduction game for **3–10 players** aboard the **SS Horizon**, featuring special crew and impostor roles, lockable blast doors, proximity voice chat, smart deduction bots, and zero-backend P2P networking.

**Live Play:** [https://amongus-3kp.pages.dev](https://amongus-3kp.pages.dev)

---

## Features

- **Serverless P2P Multiplayer & Invites**: Host or join rooms using a 5-character room code or shareable `?room=CODE` invite URL via PeerJS (WebRTC data channels), with customizable callsigns and 10 suit colors.
- **Walkable Dropship Lobby**: Move around the pre-game Dropship cabin and interact with the **Laptop (`E`)** to view the crew manifest, switch suit colors, add/remove AI bots, and configure match rules (1–2 impostors, kill cooldown, move speed, vote timer, emergency calls, anonymous votes, confirm ejects, and role toggles).
- **14-Room Ship Deck (`SS Horizon`)**: Pre-rendered 2.5D tile map (`3200×2240`) spanning Cafeteria, Upper Engine, Lower Engine, Reactor, MedBay, Security, Electrical, Storage, Admin, O2, Weapons, Navigation, Shields, and Communications—complete with raycast line-of-sight visibility shadows and a toggleable Deck Schematic minimap (`M`).
- **Special Roles**:
  - **Crewmate**: Complete 5 assigned tasks, monitor the 4-feed Security Cameras or live room-occupancy Admin Map Table, report bodies (`R`), and call emergency meetings (`E`).
  - **Impostor**: Eliminate crewmates (`Q`), travel across 4 linked vent networks (`V`), trigger 4 sabotages (Cut Lights, Reactor Meltdown 40s, dual-keypad O2 Depletion 35s, Scramble Comms), and lock blast doors for 10s across 6 sectors.
  - **Shapeshifter (Impostor)**: Disguise as any living player's name and suit color for 15s (`F`, 25s cooldown).
  - **Engineer (Crew)**: Use vent networks (`V`, 15s cooldown on exit).
  - **Scientist (Crew)**: Check living/dead/disconnected Crew Vitals anywhere (`F`) using a rechargeable battery (+35% per completed task; offline during Comms sabotage).
  - **Sheriff (Crew)**: Eliminate a suspected Impostor (`Q`)—misfiring on a Crewmate eliminates the Sheriff instead.
- **8 Task & Sabotage Mini-Games**: Keypad entry, color wire matching, 1–9 manifold sequencing, 5-switch breaker/capacitor/comms toggles, Clear Asteroids radar, Clean O2 Filter, speed-checked ID Card swipe, and hold-to-complete scanners/fueling.
- **Proximity Voice Chat & Synthesized Web Audio**: WebRTC peer audio routed through Web Audio `GainNode`s with distance falloff and wall/locked-door attenuation in-game, separate Ghost/Living channels during meetings, and synthesized Web Audio spatial SFX (footsteps, engine ambience, alarms, kills, vents, doors, chat).
- **Smart Deduction Bots**: Host-simulated AI crewmates and impostors that navigate waypoints, complete tasks, repair sabotages, perform isolated kills, track line-of-sight hallway sightings, report bodies, share observations in meeting chat, and vote.
- **Meetings, Ghost Chat & Cutscenes**: Countdown discussion and voting screen with vote chips, separate Ghost Channel for eliminated players, private victim kill cutscenes, and ejection animations.

---

## Controls

| Action | Desktop | Mobile / Touch |
| --- | --- | --- |
| Move | `W` `A` `S` `D` or Arrow Keys | Virtual thumb joystick |
| Use / Laptop / Exit Vent | `E` | `USE` button |
| Report Body | `R` | `REPORT` button |
| Kill (Impostor / Sheriff) | `Q` | `KILL` button |
| Vent / Hop Vent (Impostor / Engineer) | `V` | `VENT` button |
| Role Skill (Shapeshift / Vitals) | `F` | `SKILL` button |
| Sabotage & Blast Doors (Impostor) | Click HUD `SABO` | `SABO` button |
| Ship Minimap / Close Modals | `M` / `Esc` | `MAP` button |

---

## Mobile & Phone Compatibility

- **Responsive Phone Layouts**: Tuned media queries for phones and compact screens (`≤760px`, `≤390px`, and coarse-pointer landscape `≤500px` height) with a non-overlapping 2-tier in-game HUD, safe-area inset padding (`env(safe-area-inset-*)`), touch-sized buttons (`42px`+ controls), and enlarged mini-game touch targets.
- **Virtual-Keyboard & Viewport Stability**: Uses `interactive-widget=overlays-content` in the viewport meta tag, width-locked `--stable-vh` / `100svh` height management that prevents canvas and modal resizing when the soft keyboard opens, `16px` input/select font sizing on coarse-pointer / mobile screens to prevent iOS auto-zoom, and scroll-restoration guards on `focusin`/`focusout` so the viewport does not jump when typing in lobby inputs or meeting chat.

---

## Tech Stack

- **Frontend**: Static HTML5 Canvas, CSS3, and vanilla JavaScript ([index.html](index.html), [style.css](style.css), [world.js](world.js), [game.js](game.js))
- **Networking & Voice**: [PeerJS](https://peerjs.com/) (`1.5.4`) WebRTC data & media streams + Web Audio API
- **Hosting**: Cloudflare Pages ([https://amongus-3kp.pages.dev](https://amongus-3kp.pages.dev))

---

## Run Locally

No build step is required. Serve the directory with any static HTTP server (needed for `https://` or `localhost` microphone access for proximity voice):

```bash
# Python 3
python -m http.server 8080

# or Node.js
npx serve .
```

Then open `http://localhost:8080` in your browser (or open `index.html` directly to play without mic permissions).