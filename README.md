# Hyperframes Editor â€” Student Edition

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


A workbench for building motion-graphics video pipelines in **plain HTML + GSAP**, powered by [Hyperframes](https://hyperframes.heygen.com). Twelve finished video projects you can clone, scrub through, rip apart, and rebuild as your own.

> This is **not** a Remotion / React / Next.js video stack. Every composition in this repo is a regular HTML file with a paused GSAP timeline attached to `window.__timelines`. The Hyperframes CLI handles lint, preview, and render.

---

## Who this is for

Students who want to learn how professional short-form and promo video gets built end-to-end â€” storyboard, brand system, motion graphics, audio sync, render pipeline â€” by reverse-engineering real projects. Every project here shipped (or almost shipped). Scrub the compositions, read the HANDOFF/STORYBOARD docs, play the `final.mp4`, then change things and see what breaks.

## Prerequisites

- **Node 20+** â€” run `node --version` to check
- **FFmpeg** on your `PATH` â€” needed for audio extraction and re-encoding
- **Chrome (latest)** â€” Hyperframes renders through a headless Chromium
- **~5 GB free disk** â€” node_modules is chunky; renders are bigger
- **16 GB RAM recommended** for smooth Studio preview with multiple shader blocks

Run `npx hyperframes doctor` after `npm install` â€” it reports what's missing.

## Quickstart

```bash
git clone <your-fork-url> hyperframes-editor
cd hyperframes-editor
npm install

# Optional â€” only if you want to use the ClickUp / OpenAI integrations
cp .env.example .env
# ...then edit .env with your own keys

# Open Studio on one of the included projects
cd video-projects/may-shorts-19
npx hyperframes preview    # http://localhost:3002
```

Studio hot-reloads on file save. Scrub the timeline, inspect scenes, change colors, watch it re-render live.

## Repo layout

```
hyperframes-editor/
â”œâ”€â”€ README.md                    â† you are here
â”œâ”€â”€ LICENSE                      â† MIT (see note on brand assets)
â”œâ”€â”€ .env.example                 â† copy to .env, fill in your own keys
â”œâ”€â”€ CLAUDE.md                    â† full workspace guide for Claude Code users
â”œâ”€â”€ AGENTS.md                    â† agent-delegation notes
â”œâ”€â”€ MOTION_PHILOSOPHY.md         â† the motion aesthetic this repo aspires to
â”œâ”€â”€ DESIGN.ais-example.md        â† the AIS brand spec â€” your worked example
â”œâ”€â”€ assets/                      â† shared brand examples (AIS logo + tokens)
â”‚   â”œâ”€â”€ AIS Logo PNG.png
â”‚   â”œâ”€â”€ AIS Background.png
â”‚   â”œâ”€â”€ AIS Brand Guideline Small.jpg
â”‚   â””â”€â”€ brand-tokens.css         â† CSS custom props every comp can import
â”œâ”€â”€ docs/                        â† longer-form specs + plans
â”œâ”€â”€ scripts/                     â† workspace-level preflight scripts
â”œâ”€â”€ .claude/                     â† Claude Code skills (drop-in slash commands)
â”‚   â”œâ”€â”€ launch.json
â”‚   â””â”€â”€ skills/                  â† /hyperframes, /gsap, /make-a-video, etc.
â”œâ”€â”€ package.json
â””â”€â”€ video-projects/              â† the 13 projects
    â””â”€â”€ <project>/
        â”œâ”€â”€ index.html           â† root composition entry
        â”œâ”€â”€ compositions/        â† sub-comps loaded via data-composition-src
        â”œâ”€â”€ assets/              â† video, audio, images, transcripts
        â”œâ”€â”€ final.mp4            â† the target output â€” watch this first
        â”œâ”€â”€ renders/             â† your local render scratch (gitignored)
        â”œâ”€â”€ hyperframes.json     â† CLI config (paths relative to this folder)
        â”œâ”€â”€ meta.json            â† id / name / dimensions / fps
        â””â”€â”€ (STORYBOARD.md, HANDOFF.md, NOTES.md as applicable)
```

## The 12 projects, at a glance

Start by opening each `final.mp4` to see the target, then open `index.html` to see how it's built.

### Short-form vertical (9:16, 1080ê—1920)
| Project | What it is |
|---|---|
| `may-shorts-19` | TikTok-style talking-head + motion graphics + karaoke captions. This one has the most polish â€” the `/short-form-video` skill was written around it. |
| `may-shorts-18` | Earlier short in the same series. Compare v2 vs may-shorts-19 to see what got refined. |

### Short-form landscape (16:9)
| Project | What it is |
|---|---|
| `may-shorts-6` | Landscape cut of a talking-head short, same production pattern as the vertical series. |

### Product promos
| Project | What it is |
|---|---|
| `clickup-demo` | 60s SaaS product demo â€” heavy registry-block use (x-post, ui-3d-reveal). Five render versions show the iteration curve. |
| `linear-promo-30s` | 30s Linear-style promo in the Infinite Payments aesthetic. Ships as a draft â€” finishing it is a good student exercise. See `NOTES.md`. |
| `hyperframes-sizzle` | Hyperframes ê— Claude Code sizzle reel. Uses the `/website-to-hyperframes` flow. |
| `first-agent-promo` | 32s "Your First AI Agent" launch film. Uses a React-via-Babel approach instead of the standard HTML pattern â€” a useful counter-example. |

### Educational lessons
| Project | What it is |
|---|---|
| `aisoc-lesson-5-1` | Full lesson video (face-cam + motion graphics). See CLAUDE.md for the new-lesson pipeline (transcribe â†’ word-synced MG â†’ sections). |
| `golden-ratio-demo` | AIS lesson on proportion in layout. Ships as a polished draft â€” see `NOTES.md` for what was left open. |
| `claude-edit-intro` | Promo-style intro to an editing workflow; minimal brand hardcoding â€” easy starting template. |

### Brand hype / launch
| Project | What it is |
|---|---|
| `aisoc-hype` | 30s AI Automation Society brand hype film â€” the scaffold many other AIS projects reference. |
| `aisoc-app-release` | 30s AIS mobile app release promo. Read `HANDOFF.md` â€” Nate documented every footgun. |

## âš ï¸ Customizing for your brand

**This is the most important section.** The repo ships with AI Automation Society (AIS) branding baked in as a worked example. Before you use any of this for your own work, swap these out:

### The global swap list

| File | What it is | What to do |
|---|---|---|
| `assets/brand-tokens.css` | Defines `--ais-bg`, `--ais-accent`, `--ais-warn`, font variables | Replace hex values + font families with your own. Consider renaming the custom-prop prefix to your brand (`--acme-bg`, etc.) â€” but then you'll need to grep every composition for the old names. |
| `assets/AIS Logo PNG.png` | Logo used by AIS projects | Drop your own logo in; either keep the filename so existing references work, or rename and grep-replace. |
| `assets/AIS Background.png` | Background image occasionally used in AIS scenes | Same pattern as logo. |
| `assets/AIS Brand Guideline Small.jpg` | Reference image for the AIS brand | Delete; replace with your own guideline image if you have one. |
| `DESIGN.ais-example.md` | Full AIS brand spec | **Don't edit.** Use it as your template: copy it to your new project folder as `DESIGN.md` and rewrite colors, fonts, motion rules, and "What NOT to Do" for your brand. |

### Per-project AIS coupling

| Project | AIS coupling | Treat as |
|---|---|---|
| `aisoc-hype`, `aisoc-app-release`, `aisoc-lesson-5-1`, `golden-ratio-demo` | **Heavy** â€” hex values hardcoded in compositions, `@aiautomationsociety` handle, AIS logo glow recipe, Nate's on-camera identity in some scenes | Reference only. Rebuild from scratch for your brand. |
| `clickup-demo`, `first-agent-promo`, `hyperframes-sizzle`, `linear-promo-30s`, `may-shorts-*`, `context-session`, `claude-edit-intro` | **Minimal** | Good starting templates â€” swap the brand tokens and you're mostly there. |

### Find-and-fix sweep

After you've swapped the global assets, run this grep to find any AIS references still living in compositions:

```bash
# Finds hardcoded hex values and AIS strings anywhere in video-projects/
grep -rEn "(#37bdf8|#f09025|#07121c|#195066|aisoc|AIS Logo|@aiautomationsociety)" video-projects/
```

Replace each hit either with the matching CSS custom prop from your new `brand-tokens.css`, or with your own hex/handle.

## Creating your own new video project

1. Pick a kebab-case name: `mkdir video-projects/my-brand-promo`
2. Scaffold with the CLI or copy a sibling:
   ```bash
   cd video-projects/my-brand-promo
   npx hyperframes init
   ```
   Or, faster: copy the `hyperframes.json` + `meta.json` from a sibling project you like, edit `meta.json` for your new id/name/dimensions, and start on `index.html` from scratch.
3. Install the shared brand assets into your project:
   ```bash
   cp ../../assets/brand-tokens.css assets/
   cp ../../assets/YourLogo.png assets/
   ```
4. Write your `DESIGN.md` (copy the shape of `DESIGN.ais-example.md` from the root).
5. Build. Preview. Lint. Render.

## The authoring loop

```
edit â†’ lint â†’ preview (Studio, live) â†’ draft render â†’ verify frames â†’ final render
```

| Step | Command | What to check |
|---|---|---|
| Lint | `npx hyperframes lint` | Zero errors before you preview. Warnings are survivable. |
| Preview | `npx hyperframes preview` | Scrub the timeline, fix anything weird live. Hot reload works. |
| Draft render | `npx hyperframes render --quality draft --output renders/draft.mp4` | ~1â€“3 minutes. CRF 28 â€” pixelated but fast. |
| Verify frames | `ffmpeg -ss <t> -i renders/draft.mp4 -frames:v 1 out.png` | Pull one frame per scene at its hero moment. Look for cropped faces, misaligned text, blank frames. |
| Final render | `npx hyperframes render --quality standard --output renders/final.mp4` | Visually lossless 1080p. Ship this. |

> **`MOTION_PHILOSOPHY.md` is your aesthetic gym.** Before you build anything, read section 0 (the 10 Laws) and section 4 (pre-flight checklist). This doc is the difference between "it rendered" and "it's good."

## Recommended reading order

1. **This README** (you're here)
2. **`CLAUDE.md`** â€” full workspace guide, conventions, skills, render contract. Useful even if you're not using Claude Code â€” the 11 Render Contract rules apply to anyone editing a composition.
3. **`MOTION_PHILOSOPHY.md`** â€” aesthetic rules. Read before brainstorming your first scene.
4. **`DESIGN.ais-example.md`** â€” worked example of a brand spec.
5. **Pick one generic project** (`claude-edit-intro` is a good start). Open `index.html`, `final.mp4` side by side, and the `compositions/` folder. Read, scrub, modify, re-render.
6. **Then open an AIS project** â€” you'll have the vocabulary to see how far they push the framework.

## Using Claude Code with this repo

The `.claude/skills/` folder ships a set of slash commands that encode framework-specific patterns (`window.__timelines` registration, `data-*` attribute semantics, shader-compatible CSS). If you use [Claude Code](https://claude.com/claude-code), these unlock automatically:

- `/hyperframes` â€” authoring/editing compositions, captions, TTS, audio-reactive animation
- `/hyperframes-cli` â€” CLI reference (init, add, lint, preview, render, transcribe, tts)
- `/gsap` â€” GSAP animation: timelines, easing, stagger, plugins
- `/hyperframes-registry` â€” install catalog blocks/components
- `/website-to-hyperframes` â€” turn a URL into a composition (7-step capture-to-video)
- `/make-a-video` â€” end-to-end beginner flow
- `/short-form-video` â€” 9:16 talking-head + motion graphics playbook

Not a Claude Code user? The skills are just markdown â€” open them up and read as documentation.

## Troubleshooting

| Symptom | First thing to try |
|---|---|
| `npx hyperframes` â€” command not found | `npm install` in the repo root first |
| Render fails mid-way | `npx hyperframes doctor` â€” verifies Node, FFmpeg, Chrome |
| Studio preview stuck at 0s | Hard-refresh the browser (Ctrl+Shift+R). If that fails, try a specific sub-composition URL: `http://localhost:3002/?comp=<sub-comp-id>` |
| Lint errors about overlapping clips | Two clips on the same `data-track-index` overlap in time â€” assign different track indices or adjust `data-start` / `data-duration` |
| Lint errors about `missing_gsap_script` | Every sub-composition HTML needs its own `<script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>` before its IIFE â€” GSAP doesn't inherit from the parent |
| Video frozen in a render, audio continues | A `<video>` element was animated directly (don't animate `width`/`height`/`top`/`left` on a `<video>`). Wrap it in a `<div>` and animate the wrapper. |

More: `npx hyperframes docs <topic>` (topics: `data-attributes`, `gsap`, `rendering`, `examples`, `troubleshooting`, `compositions`).

## Credits and license

- **Code and compositions** â€” MIT, see `LICENSE`.
- **AIS brand assets** (logo, background, brand guideline image, AIS tokens) â€” remain the property of AI Automation Society. Included as a worked example; not licensed for reuse. Replace them with your own before shipping.
- **Hyperframes** â€” framework Â© HeyGen, docs at https://hyperframes.heygen.com.

Built by [Nate Herk](https://aiautomationsociety.ai). Have fun ripping it apart.

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>