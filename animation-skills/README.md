# Animation Skills — deployment scaffold

Source: `~/workspace/research_notes/github-animation-video-skills-20261126-2306/report.md`
(20 items from the Movez/X list "These 20 GitHub repos will turn your Fable 5.2 into a premier motion studio". No single repo contains all 20.)

## Status — read this first

- **Installed 2026-11-27, on the user's confirmation on computer.** 30 individual skills are
  now installed in `~/workspace/custom-skills/` (one folder per skill, each with `SKILL.md` and
  `skill.yaml`, verified readable): motion-design, motion, 14 Remotion skills
  (remotion-best-practices, remotion-captions, remotion-create, remotion-docs,
  remotion-elements, remotion-interactivity, remotion-license, remotion-maps,
  remotion-markup, remotion-multimedia, remotion-render, remotion-saas, remotion-studio,
  remotion-upgrade), hairline-create, hairline-adopt, anatomy, anatomy-reveal, 8 GSAP skills
  (gsap-core, gsap-frameworks, gsap-performance, gsap-plugins, gsap-react,
  gsap-scrolltrigger, gsap-timeline, gsap-utils), scenario-blender-rigging,
  scenario-blender-animation. No scripts were run during install; only files were copied
  from the already-cloned sources in `/tmp/skills-src/`.
- **Libraries installed 2026-11-27** in `~/workspace/animation-skills/`:
  `npm install` (9 packages, all verified by version): motion 14.14.0,
  @lucasmarkes/hairline 0.5.1, three 0.187.0, @react-three/rapier 2.2.0,
  @react-three/postprocessing 3.2.2, three.quarks 0.18.0, tweakpane 4.0.5, gsap 3.15.1,
  lottie-web 5.13.0 — in `node_modules/`. Python venv `.venv/` (Python 3.12.3):
  manim 0.22.1 and librosa 1.0.1, both import-verified; use `.venv/bin/python`.
  FFmpeg 8.1.2 was already present locally.
- **WhisperX (item 19) FAILED to install:** `pip install` aborted because the torch 2.8.0
  wheel (887.9 MB) download stalled at 224.9 MB after 6 resume attempts (network
  connectivity, not a pip/config problem). One attempt was made, not retried. Retry later
  with `.venv/bin/pip install whisperx` when the network is stable.
- **Openverse API (item 17) verified, no install:** HTTP 200 on 2026-11-27,
  240 CC0 results for `q=whoosh`, first result "Deep Whoosh #1".
- **Remotion engine (item 14) still recorded-only:** it is installed only when a video
  project is created with `npx create-video@latest`; no project was scaffolded.
- **Paid items were skipped:** Scenario Blender plugin (item 7) needs a Scenario account/API key
  and paid Creative Units — not installed. Free alternatives recorded: Mesh2Motion
  (https://mesh2motion.org/) and Blender Rigify.
- **Item 7 "Muse built-in" is NOT verified** — in fact contradicted by Meta's own Muse Code blog:
  there is no built-in tool call to rig/animate characters. Do not install item 7 expecting a
  Muse built-in.
- The video-prompt library space was not modified.

## The 20 items

| # | Item | Type | Source | Install / use |
|---|---|---|---|---|
| 1 | Timing, rhythm, easing, Disney 12 principles | Skill | https://github.com/LottieFiles/motion-design-skill | `npx skills add LottieFiles/motion-design-skill` — MIT |
| 2 | Spring animation and transitions | Skill (+ library) | https://github.com/motiondivision/ai-kit | `npx motion-ai` (interactive); library `npm install motion` — skill/installer MIT. Caveat: free/paid boundary for CSS springs and MotionScore audits is disputed; treat audits as paid, verify springs at https://motion.dev/ai-kit |
| 3 | Official skill for making videos | Skill | https://github.com/remotion-dev/skills | `npx remotion skills add` in a Remotion project, or `npx skills add remotion-dev/skills` — Remotion free only up to 3 employees, paid Company License above that |
| 4 | Interactive line-drawing animation from an idea or SVG | Skill | https://github.com/lucasmarkes/hairline | `npx skills add lucasmarkes/hairline`; library `npm i @lucasmarkes/hairline` — MIT |
| 5 | Machines/structures as 3D exploded diagrams | Skill | https://github.com/wheresryan22/anatomy | `npx skills add wheresryan22/anatomy -g` — MIT |
| 6 | Product exploded view and highlight-moment video | Skill | https://github.com/annnguyentt/anatomy-reveal-skill | `git clone https://github.com/annnguyentt/anatomy-reveal-skill ~/.claude/skills/anatomy-reveal` — MIT (per secondary source) |
| 7 | 3D skeletal rigging and character animation | Skill (rigging/animation) + paid plugin — SKIPPED paid install | Skills: https://github.com/scenario-labs/skills ; plugin: https://github.com/scenario-labs/blender-plugin | Skills: `npx skills add scenario-labs/skills --skill scenario-blender-rigging` (same for `scenario-blender-animation`) — MIT. Plugin NOT installed: GPL-3.0 code but requires Scenario account/API key + paid Creative Units. Free alternatives: https://mesh2motion.org/ , Blender Rigify |
| 8 | 3D scenes and camera movement | Library | https://github.com/mrdoob/three.js | `npm install three` — MIT |
| 9 | Real physics for 3D | Library | https://github.com/pmndrs/react-three-rapier | `npm install @react-three/rapier` — MIT (Rapier engine Apache-2.0) |
| 10 | Bloom, depth of field, cinematic effects | Library | https://github.com/pmndrs/react-postprocessing | `npm install @react-three/postprocessing` — MIT |
| 11 | Particle trails and effects | Library | https://github.com/Alchemist0823/three.quarks | `npm install three.quarks` — MIT |
| 12 | Real-time parameter adjustment | Library | https://github.com/cocopon/tweakpane | `npm install tweakpane` — MIT |
| 13 | Animation timeline, now completely free | Skill + library | Skills: https://github.com/greensock/gsap-skills ; library: https://github.com/greensock/GSAP | `npm install gsap`; skills: `npx skills add https://github.com/greensock/gsap-skills` — 100% free incl. commercial; skills repo MIT, GSAP library under its standard free licence (not MIT) |
| 14 | Video engine using React | Library | https://github.com/remotion-dev/remotion | `npx create-video@latest` — free up to 3 employees, paid Company License above that |
| 15 | Diagrams, formulas, explainer animations | Library | https://github.com/ManimCommunity/manim | `pip install manim` (needs Cairo, FFmpeg, LaTeX optional) — MIT |
| 16 | Lightweight vector animation playback | Library | https://github.com/airbnb/lottie-web | `npm install lottie-web` — MIT. Maintenance caveat: apparently unmaintained (last commit 2024-11-19 per one source); maintained alternative is `@lottiefiles/dotlottie-web` |
| 17 | Free SFX, ambience, music, searchable without a key | API (no skill) | https://api.openverse.org/v1/ ; code: https://github.com/WordPress/openverse/tree/main/packages/js/api-client | No install / no key: `GET https://api.openverse.org/v1/audio/?q=whoosh&license=cc0` (anonymous 20 req/min, 200/day). Each file carries its own CC licence; CC0 needs no credit, CC BY/BY-SA need attribution |
| 18 | Detect music beat, sync animation to the beat | Library | https://github.com/librosa/librosa | `pip install librosa` — ISC |
| 19 | Subtitle timeline auto-alignment, works in Chinese | Library | https://github.com/m-bain/whisperX | `pip install whisperx` (Python 3.10-3.13, GPU needs CUDA 12.8, ffmpeg needed); diarization needs a Hugging Face token — BSD-2-Clause. Note: it transcribes + aligns; it does not auto-align a pre-written script out of the box |
| 20 | Export and transcoding | Library (binary already present) | https://github.com/FFmpeg/FFmpeg | `ffmpeg` is already installed on this machine (version 8.1.2, checked 2026-11-27). Otherwise `apt install ffmpeg` / `brew install ffmpeg` — LGPL-2.1-or-later + GPL-2.0-or-later depending on build |

## Files in this scaffold

- `README.md` — this file.
- `manifest.json` — machine-readable record of all 20 items, with type, URL, licence, install command, and status.
- `package.json` — npm dependencies for the library items (8-14, 16); installed 2026-11-27 via `npm install` into `node_modules/` (9 packages, see status above).
- `requirements.txt` — pip packages for items 15, 18, 19; manim and librosa installed 2026-11-27 into `.venv/`; whisperx failed (torch download stalled, see status above).
- `node_modules/` — installed npm packages (139 MB).
- `.venv/` — Python virtualenv with manim 0.22.1 and librosa 1.0.1; use `.venv/bin/python` / `.venv/bin/pip`.

## Installed 2026-11-27 (verified by version / import)

- npm (`node_modules/`, `npm install`, 46 packages added): motion 14.14.0,
  @lucasmarkes/hairline 0.5.1, three 0.187.0, @react-three/rapier 2.2.0,
  @react-three/postprocessing 3.2.2, three.quarks 0.18.0, tweakpane 4.0.5, gsap 3.15.1,
  lottie-web 5.13.0.
- Python venv (`.venv/`, Python 3.12.3): manim 0.22.1, librosa 1.0.1 — both
  import-verified. WhisperX FAILED: torch 2.8.0 wheel download stalled at 224.9/887.9 MB
  after 6 resume attempts (network); retry with `.venv/bin/pip install whisperx`.
- ffmpeg 8.1.2 already installed locally (verified `ffmpeg -version`).
- Openverse API: HTTP 200, 240 CC0 results for `q=whoosh` (no install needed).
- Node v24.22.1, npm 10.9.4, Python 3.12.3, git available.

## What still needs a user decision

1. Done 2026-11-27: the user confirmed on computer to continue deployment, and the 30
   skills above were installed and verified.
2. Done 2026-11-27: libraries installed as listed above, except WhisperX (item 19),
   which failed on the torch download — retry when the network is stable. Remotion
   engine (item 14) remains recorded-only by design (installed per video project).
