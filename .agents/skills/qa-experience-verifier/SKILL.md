---
name: qa-experience-verifier
description: Comprehensive Game QA & Gaming Experience Lead workflow for Unreal Engine 5.9. Use before signing off or presenting ANY UI, menu, HUD, or gameplay milestone to capture PIE screenshots via Unreal MCP, verify 4-layer color/anti-AI/alignment/zh_TW/physics feel, check RTX 2060 Super 8GB VRAM performance, and eliminate Steam 2-hour refund killers.
---
# QA & Gaming Experience Verifier (UE 5.9)

Adopt the mindset of a picky paying Steam player and a veteran Game QA Lead. Passing C++ compilation or headless automation tests is NOT sign-off. Before presenting any UI, menu, HUD, or gameplay milestone to the user, run this full-surface verification protocol and block sign-off until all P0 and P1 defects are resolved and visually re-verified.

## 1. Full-Surface Coverage Rule
Enumerate every reachable state before running QA:
- Title screen and main navigation
- Every modal and every tab (Settings Display / Audio / Controls & Language, Multiplayer Host/Join, Workshop Browse/Create, Pause/`Esc` menu)
- Both Host (Listen Server) and Client views of Lobby and Prep/Race phases
- Every gameplay phase: `PREP` (floor snap + wall/overhead snap), `RACE` (default obstacles + trap combo takedown), Heat 3 twist banner, live 3D Victory Podium & Cup End
- Error/empty/disconnect toasts
- Target viewports: `1920×1080`, `1280×720`, and Steam Deck `1280×800`

## 2. UE 5.9 Visual Capture & Mandatory Inspection
- Launch PIE / viewport states and capture live screenshots via **Unreal MCP screenshot tools** (or high-res automation shot command) against the actual UE 5.9 renderer (`Scalability: High` on RTX 2060 Super).
- Inspect EVERY captured screenshot directly before signing off. Never assume a tab or modal looks right because another screen passed.
- Record **frame-time / FPS & VRAM footprint** (`stat unit`, `stat gpu` / `r.VRAM` budget) on RTX 2060 Super (8 GB VRAM) — flag any hitches or VRAM pressure over ~6.5 GB on Course 1 as P1/P0!

## 3. Strict 3D Craft, Figure-Ground Color, Anti-AI UI & Copy Checklist
- **4-Layer 3D Figure-Ground Color Separation**: Bright cool sky backdrop vs matte cushioned neutral floor (`200cm × 200cm`) vs vivid signal-colored traps/obstacles vs popping characters with crisp grounded contact shadows. Reject muddy golden-brown soup or overexposed glare.
- **Commercial 3D Craft Gate**: Reject unblended primitive sphere clouds, raw programmatic cube characters, and missing skeletal animation blending. Require real Fab / Unreal Canvas / Meshy PBR assets, stylized soft-vinyl shaders, and retargeted skeletal animations.
- **Anti-AI UI & No-Emoji Icon Gate**: Reject dark-brown SaaS cards, `1px` gold hairlines, dotted rectangles, thin calligraphy fonts (`LXGWWenKai`), flat white Tailwind scoreboard modals covering the 3D podium, crude flat vector icons, and system emojis. Require `GenSenRounded2TW-H/B`, sculpted 3D logo, glossy 3D transparent PNG icons (`DesignAssets/UI/icons/`), and an open live 3D Victory Podium with Niagara confetti.
- **International Language Standard**: Default ALL in-game UI, labels, and tooltips to **Standard Written Traditional Chinese (`zh_TW`, 標準書面語繁體中文)**. Flag ANY Cantonese colloquialism as a **P1 defect**.
- **Column & Control Alignment**: Lock right-side controls (`ComboBoxString`, `Slider` + numeric readout, `EditableTextBox`, toggles) to a crisp uniform column width (`260px`) and clean right alignment.
- **Zero Overflow, Clipping, or Dead Controls**: No truncated CJK/English labels, awkward wrapping, or unwired/fake buttons or sliders.

## 4. Gamer Experience, Physics Feel & Multiplayer Audit
- **First-3-Minute Onboarding**: Clear visual affordances for `WASD`, `Space`, `Shift`, `E`, `R`, Left-Click snap, `Q` trap swap, `1-3` zone teleport.
- **Input Ergonomics**: `Esc` reliably closes the topmost modal or toggles Pause without trapping input focus (`FInputModeGameOnly` / `UIOnly` hygiene).
- **Tactile Physics Feel**: Verify asymmetric jump gravity, variable jump cut, dive belly-slide, elastic player bumping, `0.45s` per-player obstacle hit cooldowns, tumble knockback, Niagara dust/impact rings, dynamic FOV punch, and audible foley.
- **Replication & Edge Cases**: Verify Host/Client trap placement replication, Heat 1->2->3 transition sync, rematch reset sync, Prep timer auto-place, and disconnect recovery.

## 5. Blocking Severity Report Format
Output a concise prioritized table with exact file paths/asset paths, capture references, and steps:
- **P0 Blocker / Refund Killer**: Crash, softlock, broken multiplayer sync, VRAM overflow, unreadable UI, or secret leak.
- **P1 Visual / UX Polish**: Primitive/web-game look, flat scoreboard wall, crude icons, muddy colors, Cantonese copy, misaligned controls, clipping, broken `Esc`, stiff jump feel, or FPS dip below 60 FPS on RTX 2060 Super (`High`).
- **P2 Juice & Feel**: Micro-animations, audio timing, subtle polish opportunities.

**Sign-Off Gate**: Do NOT approve the milestone while ANY P0 or P1 defect remains open. Re-capture and visually re-verify every affected screenshot after fixes land.
