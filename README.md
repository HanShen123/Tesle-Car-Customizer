# Tesle-Car-Customizer
# TESLE Studio — 3D Electric Vehicle Customizer

An interactive, single-page **3D Electric Vehicle Customizer & Showroom Mini-Game** built with **Three.js (r164)**, **Tailwind CSS**, and **Tone.js**. Customize four photorealistic Tesle `.glb` vehicle families plus a **secret VIP unlockable Porsche 911 GT3 RS** (nine 3D `.glb` models total) in real time across desktop, tablet, and mobile browsers — complete with procedural wraps, interior styling, ground-locked air suspension, neon underglow, exterior LED matrix lighting, a `0–100 km/h` launch simulator, and high-resolution studio photo export.

> **Live Demo:** [https://HanShen123.github.io/Tesle-Car-Customizer/](https://HanShen123.github.io/Tesle-Car-Customizer/)

---

## Features

### Photorealistic 3D Vehicle Lineup (9 `.glb` Models Auto-Loaded)
- **Tesle Model S** (`Dual Motor AWD` → `Tesla_Model_S_2020.glb` / `Plaid Tri-Motor` → `2023 Model S.glb`)
- **Tesle Model 3** (`Dual Motor AWD` → `2024_tesla_model_3.glb` / `Performance AWD` → `Tesla_Model_3_Performance_2024.glb`)
- **Tesle Model Y** (`Dual Motor AWD` → `2025_tesla_model_y.glb` / `Model Y L (6-Seat LWB)` → `Tesla_Model_Y_L.glb` / `Performance Dual Motor` → `Tesla_Model_Y_Performance_2025.glb`)
- **Tesle Cybertruck** (`Dual Motor AWD` / `Cyberbeast Tri-Motor`)
- **🏆 VIP Unlock: Porsche 911 GT3 RS (992.1)** (`2023_porsche_911_gt3_rs_2.7_carrera_tribute_992.glb`) — **Earn `$250,000` in Client Challenge mode** to unlock this track-focused collector supercar!
- Built-in **drag-and-drop `.glb` / `.gltf` loader** with automatic scaling, orientation, IndexedDB persistence, and an in-app **Assign Parts** Material Mapper.

### Exterior Paint, Finishes & 17 Procedural Wraps
- **20 Base Paints**: 10 Classic & Metallic shades + 10 **Pastel & Glam** shades (*Barbie Hot Pink*, *Sakura Blush Pink*, *Rose Quartz Metallic*, *Lavender Dream*, *Orchid Berry Glam*, *Baby Sky Blue*, *Mint Matcha Pastel*, *Peach Champagne*, *Buttercup Cream*, *Pearl Unicorn Opal*).
- **3 Clearcoat Finishes**: Gloss Clearcoat, Satin Silk PPF, and Stealth Matte.
- **17 Procedural Wraps** (dual-UV projected while preserving baked ambient occlusion shadows):
  - **Glam & Pastel**: *Hello Kitty Pink*, *Pink & Black Ombré*, *Cotton Candy Ombré*, *Sakura Blossom*, *Diamond Pink Glitter*, *Aurora Unicorn Pearl*, *Rose Gold Marble*, *Starry Lavender Galaxy*, *Sunset Peach Sorbet*, *Pink Racing Stripes*, *Liquid Rose Gold*.
  - **Sport & Tactical**: *Dual Racing Stripes*, *Forged Carbon Fiber*, *Chameleon Neo-Shift*, *Holographic Prism*, *Tactical Desert Sand*.

### Real-Time Interior Customizer
- **6 Seat Upholsteries**: All Black Vegan Leather, Black & White Ultra, Cream Oak Luxury, Crimson Sport Leather, Blush Rose Leather, and Lilac Pearl Leather.
- **4 Dashboard Trims**: Open-Pore Walnut, Matte Carbon Decor, Brushed Titanium, and Suede Alcantara.
- **Steering & Cabin LEDs**: Round Sport or Futuristic Yoke steering + 9 Cabin Ambient LED colors + live TESLE infotainment display + 3 Window Tint levels.

### Stance, Wheels, Lighting & Performance
- **Ground-Locked Air Suspension**: *Adaptive Standard*, *Track Lowered (-30 mm)*, and *Off-Road Lift (+50 mm)* raise/lower only the car body & cabin while keeping all 4 wheels, brakes, and shadows planted firmly on the floor.
- **Wheels, Wheel Colors & Calipers**: Universal **Wheel Color** selector (**Stock**, **White**, **Silver**, **Gold**, **Black**) across all 9 `.glb` models, 4 Tesle wheel packages (*19" Photon Aero*, *20" Nova Silver Sport*, *21" Überturbine Dark*, *20" Cyber Armored*), and 5 brake caliper colors (including *Barbie Pink*).
- **Dedicated Porsche 911 GT3 RS (992.1) Motorsport Configurator**: When unlocked and selected, every tab switches to authentic Porsche factory options — 15 **Standard, Special & Paint to Sample (PTS)** colors, 7 **Porsche Motorsport Liveries** (*Weissach Carbon Hood & Roof*, *GT3 RS Side Script* in Black/Pyro Red/Python Green, *Martini Racing*, *Gulf Heritage*, *Pink Pig 917/20*), live 3D **Clubsport Roll Cage** recoloring, **Full Carbon / 3D Bodyform Buckets**, **20"/21" Forged Aluminum & Magnesium Center-Lock Wheels**, **PCCB Carbon Ceramic Brakes**, **PASM Track Chassis**, **Peak Downforce (kg)** telemetry, and a multi-gear **9,000 RPM Flat-6** launch exhaust synthesizer.
- **Showroom Lighting & Underglow**:
  - 4 Atmospheres: *White Studio*, *Dark Studio*, *Neon Cyber*, and *Bright Gallery* with HDR `RoomEnvironment` reflections.
  - **Feathered Neon Underglow Kit**: Smooth radial floor glow + physical glowing underbody LED tubes + under-chassis colored lights.
  - **Exterior LED Matrix Lighting**: Illuminated headlight/taillight housings, lens glow halos, projected floor headlight beams, and rear crimson spill.

### Interactive Mini-Game, Launch Simulator & Photo Studio
- **`0–100 km/h` Launch Control**: Live metric speedometer (`km/h` & `km` range), spinning wheels, speed lines, and procedural Tone.js electric motor acceleration audio.
- **Studio Photo Export (`Photo` / `P`)**: Snap a crisp PNG render of your build with a toggleable **TESLE Studio Spec Watermark** badge and instant one-click download.
- **VIP Client Challenge Mode**: 5 timed client build orders with live requirement checklists, cash rewards, and reputation tracking.
- **Multi-Device Responsive UI**: Optimized for desktop, tablets, and mobile phones (touch orbit, pinch-to-zoom, expandable 3D viewport).

---

## Controls & Shortcuts

| Input / Key | Action |
|---|---|
| **Drag / Touch** | Orbit 360° around the vehicle |
| **Scroll / Pinch** | Smooth zoom in & out |
| **`1` – `6`** | Switch camera presets (`Hero`, `Side`, `Rear`, `Wheel`, `Top`, `Cabin`) |
| **`R`** | Toggle turntable auto-spin |
| **`L`** | Run `0–100 km/h` Launch Test |
| **`K`** | Toggle Exterior Headlights & Taillights ON / OFF |
| **`H`** | Hide / show Customizer panel (Fullscreen car view) |
| **`P`** | Open Studio Photo Export |
| **`Esc`** | Close active modal / restore Customizer panel |

---

## Run Locally

Because browsers block loading local `.glb` files over `file://`, run a lightweight local web server:

### Windows (One-Click)
Double-click **`start-studio.bat`** — it starts a local Python HTTP server on port `8080`, waits until the server is ready, and opens `http://localhost:8080` automatically.

### Any OS (Terminal)
```bash
python -m http.server 8080
```
Then open `http://localhost:8080` in your browser.

---

## Project Structure

```text
Tesle-Car-Customizer/
├── index.html                                  # Complete single-page 3D customizer app
├── start-studio.bat                            # One-click Windows local server launcher
├── README.md                                   # Project documentation
└── models/
    ├── README.md                               # .GLB setup & customization guide
    └── source/
        ├── Tesla_Model_S_2020.glb
        ├── 2023 Model S.glb
        ├── 2024_tesla_model_3.glb
        ├── Tesla_Model_3_Performance_2024.glb
        ├── 2025_tesla_model_y.glb
        ├── Tesla_Model_Y_L.glb
        ├── Tesla_Model_Y_Performance_2025.glb
        ├── Tesla_Cybertruck.glb
        └── 2023_porsche_911_gt3_rs_2.7_carrera_tribute_992.glb
```

---

## Tech Stack

- **3D Engine**: [Three.js r164](https://threejs.org/) (`GLTFLoader`, `DRACOLoader`, `MeshoptDecoder`, `RoomEnvironment`)
- **UI Styling**: [Tailwind CSS](https://tailwindcss.com/) + Google Fonts (*Inter* & *Orbitron*)
- **Audio Synthesis**: [Tone.js](https://tonejs.github.io/) (procedural EV motor whine, UI clicks, camera shutter, challenge feedback)
- **Procedural Textures & Export**: HTML5 2D Canvas API & Browser IndexedDB

---

## 3D Model Credits

The `.glb` vehicle models in `models/source/` are community 3D models sourced from [Sketchfab](https://sketchfab.com/) under Creative Commons Attribution (`CC BY 4.0`). Please credit each original model author below if publishing publicly:

- **2020 Model S (Dual Motor)** (`Tesla_Model_S_2020.glb`) — *Sketchfab Creator (`CC BY 4.0`)*
- **2023 Model S (Plaid)** (`2023 Model S.glb`) — *Sketchfab Creator (`CC BY 4.0`)*
- **2024 Model 3 (Dual Motor)** (`2024_tesla_model_3.glb`) — *Sketchfab Creator (`CC BY 4.0`)*
- **2024 Model 3 Performance** (`Tesla_Model_3_Performance_2024.glb`) — *Sketchfab Creator (`CC BY 4.0`)*
- **2025 Model Y** (`2025_tesla_model_y.glb`) — *Sketchfab Creator (`CC BY 4.0`)*
- **2025 Model Y L (Long Wheelbase)** (`Tesla_Model_Y_L.glb`) — *Sketchfab Creator (`CC BY 4.0`)*
- **2025 Model Y Performance** (`Tesla_Model_Y_Performance_2025.glb`) — *Sketchfab Creator (`CC BY 4.0`)*
- **Cybertruck** (`Tesla_Cybertruck.glb`) — *Sketchfab Creator (`CC BY 4.0`)*
- **2023 Porsche 911 GT3 RS (992.1)** (`2023_porsche_911_gt3_rs_2.7_carrera_tribute_992.glb`) — *Sketchfab Creator (`CC BY 4.0`)*

*This project is an independent fan/educational 3D web customizer ("TESLE Studio") and is not affiliated with or endorsed by Tesla, Inc.*
