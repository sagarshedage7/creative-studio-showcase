# Creative Studio: From a Sentence to Exact CAD, Renders and Videos

<!-- add image: ![Creative Studio hero infographic](images/hero-infographic.png) -->
<!-- IMAGE: hero-infographic.png — CHALLENGE / SOLUTION / IMPACT poster for Creative Studio (prompt in infographic-prompts.md). -->

*Type "a toy space rocket on its launch pad" or "I want to start a business making axle shafts on an 80 x 40 m plot". A few minutes later you have exact STEP geometry, a studio render, a turntable video and a page you can share. That is the idea behind Creative Studio.*

---

## The problem

Getting a concept across usually takes three separate skills and three separate tools. Someone models the part in CAD, someone else sets up lights and cameras in a render package, and a third person cuts the video and adds captions. A quick "what would this look like?" question can tie up a day.

AI image generators feel like a shortcut, but they produce pictures, not geometry. You can't measure them, export them to a CAD system or explode them into parts. Asking a language model to write modelling scripts goes wrong in a different way: the code it writes runs unchecked on your machine and fails in ways that are hard to trace.

I wanted something in between. It should start from plain language like a chatbot, and it should produce real geometry and repeatable results like a CAD pipeline.

## What Creative Studio does

Creative Studio is a Windows desktop app that turns an idea into an exact parametric model and then into presentation media. Everything runs locally. You can start from:

- a **text prompt** ("base plate 300x200x12 with 4 M10 bolts"),
- a **parameter form** for a known component,
- a **dropped model** (STEP, GLB or OBJ),
- or a **photo of a hand sketch**.

It then produces:

- **STEP** files with exact geometry, plus **GLB** for web and AR
- **PNG renders** in several lighting presets
- **MP4 videos**: turntables, exploded views, working mechanisms, factory walkthroughs, mold openings and narrated "how it works" explainers
- **Showcase exports** sized for LinkedIn (1080x1350) or 16:9, with a title card and watermark
- **Offline 3D pages**: a single HTML file where anyone can turn, zoom and explode the model
- **Game-ready GLB/OBJ** in metres, for engines such as Unity and Roblox

![Workspace: prompt, plan, live 3D preview and job timeline](images/app-workspace-prompt.png)
<!-- IMAGE: Real app screenshot. The Workspace screen: a prompt is turned into a step-by-step plan, the 3D preview shows the result and the job timeline shows each step as done. -->

## Key features

| Screen | What it does |
|---|---|
| **Workspace** | Prompt, form or dropped model → exact CAD, a live job timeline and a 3D preview |
| **Render Bay** | Lighting presets, camera views and aspect ratios → stills, turntables, exploded views, A/B compare |
| **Motion** | Gears, planetary sets, crank-sliders, four-bars, cams, racks and cylinders, with kinematics solved exactly and rendered as video |
| **Layout** | Factory floor plan with aisles, material flow and a forklift loop → 3D hall and walkthrough video |
| **Sketch** | Photo of a hand sketch → outline and holes detected → scaled plate as STEP + GLB, with a match report |
| **Mold** | Per-face draft check, undercuts, parting line and clamp force → core/cavity solids and a mold-opening video |
| **Explain** | Narrated explainers with callouts and captions, using an offline neural voice → MP4 + SRT |
| **Showcase** | Any render or video → a social-ready export; any model → a shareable 3D page |

Other features: a personal **My Library** of saved models you can reuse by name, a **realistic look** mode with studio or outdoor lighting, and a **"workshop from a business idea"** mode. That mode turns a production target and a plot size into a takt time, machines per operation, a U-shaped line inside a steel hall, a plan drawing and a route sheet.

![Sketch to part: a hand-drawn outline becomes an exact plate](images/app-sketch-to-part.png)
<!-- IMAGE: Real app screenshot. The Sketch screen: the photo of a hand sketch with the detected outline and holes, what was read (size, holes, match %), and the resulting 3D part and studio still. -->

## How it works

The design rule is simple: **the AI plans, but it never writes code that runs.**

1. **Director.** Every request first goes to a planner. If an AI provider is set up, the prompt goes there first. That can be a local model through Ollama, or Claude through a copy-and-paste "Ask Claude" flow from your own Claude app, so no API key is needed. If no AI is available, or the AI's answer is not usable, built-in rules plan the request.
2. **Validated plan.** The result is always a structured plan, a list of steps drawn from a fixed whitelist of operations. Each step has its own parameter ranges and may only depend on earlier steps. Invalid plans are rejected and retried with error feedback.
3. **Build kit for unknown objects.** For something the studio has never seen, the AI describes it as data: boxes, cylinders, cones, turned and extruded profiles, tubes along a path, cuts and arrays. The studio checks each primitive against a schema before building it.
4. **Job queue.** A local job queue runs the plan one step at a time and streams live progress to the UI. CAD steps produce exact geometry in millimetres. Blender steps stage, light, animate and render. ffmpeg handles encoding, sound and captions.
5. **Outputs** go into a per-project folder on your own disk.

```mermaid
flowchart LR
    A[Prompt / Form / Dropped model / Sketch photo] --> B{Director}
    B -->|AI available| C[Local LLM or Ask Claude]
    B -->|No AI or invalid answer| D[Built-in rules]
    C --> E[Structured plan]
    D --> E
    E --> F{Schema + whitelist validation}
    F -->|fail, retry with feedback| C
    F -->|pass| G[Job queue]
    G --> H[CadQuery: exact geometry]
    G --> I[Headless Blender: scene, motion, render]
    G --> J[ffmpeg: video, voice, captions]
    H --> K[STEP + GLB]
    I --> L[PNG + MP4]
    J --> M[Showcase exports + 3D pages]
    G -. live progress .-> N[Desktop UI timeline + 3D preview]
```

The desktop shell talks to a local backend that listens only on the loopback address and requires a per-session token. The app has no account and no telemetry.

## Tech stack

- **Desktop shell:** Tauri v2 with React + TypeScript
- **Backend:** Python, FastAPI, Pydantic, SQLite job store, WebSocket progress
- **Geometry:** CadQuery / OpenCascade (exact parametric solids → STEP + GLB)
- **Rendering & animation:** Blender 5.x, headless (Eevee)
- **Video:** ffmpeg
- **AI (optional):** Ollama (local) or Claude via copy and paste
- **Vision:** OpenCV for sketch reading. TripoSR (optional, GPU) for photo-to-3D
- **Voice:** Kokoro neural TTS (offline) or the built-in Windows voices
- **3D web viewer:** three.js, bundled for offline use
- **Packaging:** per-user Windows installer with its own Python runtime, a SHA-256 checksum and an SBOM

## Workflow walkthrough

1. **First start.** A setup screen finds Blender and ffmpeg, or accepts your own paths, and shows where projects will be stored.
2. **Describe it.** Type a prompt in the Workspace or fill a form. The plan appears as readable steps and shows who made it: the AI or the rules. You can edit it, ask Claude for an alternative or switch back to rules.
3. **Run.** The job timeline ticks through each part, the assembly, the scene and the render, while the 3D preview loads the model.
4. **Make it move.** In Render Bay or Motion, add a turntable, an exploded view or a working mechanism.
5. **Go further.** Lay out a factory, check a molded part for draft, or record a narrated explainer.
6. **Share it.** Showcase exports a LinkedIn-ready video or a single-file 3D page.

![Mold concept: draft check, core/cavity split and mold-opening video](images/app-mold-concept.png)
<!-- IMAGE: Real app screenshot. The Mold screen: tray parameters, the draft check summary (moldable, parting line, projected area, clamp force) and the build panel. -->

## Results

All the media in this post was produced by the app itself. Some milestones from the project's changelog:

- **A 72-part V8 engine** that runs on solved kinematics, with a cutaway and an exploded view in assembly order. Also a 40-part 5-speed gearbox, a 23-part robot cell, a 32-part quadcopter and a 22-part turbofan.
- **Faster video:** writing video-only frames as JPEG cut one gearbox render from **572 s to 382 s**. Parallel shots made explainers render **about 40% faster**.
- **Twelve everyday objects** (sofa, bicycle, car, house and more) that the studio builds in about a second each.
- **Rules-first fallback:** known requests are planned even when no AI is running, and a growing set of planner evaluation cases checks each release.

![V8 engine exploded view](images/result-v8-exploded.png)
<!-- IMAGE: App output. Exploded view of the procedurally built V8 engine, studio lighting. -->

![A complete workshop generated from a one-line business idea](images/result-workshop-from-business-idea.jpg)
<!-- IMAGE: App output. A steel hall with an overhead crane, machines in a U-shaped line, stores, offices and a forklift, generated from a business-idea prompt. -->

![Everyday objects built from short prompts](images/result-everyday-objects.jpg)
<!-- IMAGE: App output. Grid of 12 everyday objects (chair, table, sofa, bed, bookshelf, lamp, cup, bicycle, street lamp, house, tree, car). -->

<!-- add image: ![Architecture and workflow infographic](images/architecture-infographic.png) -->
<!-- IMAGE: architecture-infographic.png — workflow-hero infographic: idea → plan → validate → build → render → share (prompt in infographic-prompts.md). -->

## Limitations and roadmap

- Factory layouts, special-purpose machines and molds are **concepts, not engineered designs**. Dimensions are visually approximate, and every showcase export is watermarked "Concept — not engineered".
- Mold concepts don't model runners, gates, cooling, ejectors or shrinkage.
- Sketch-to-part handles simple prismatic plates: one closed outline with holes inside it.
- Photo-to-3D needs an NVIDIA GPU and an optional model download.
- Blender and ffmpeg are separate installs. The app finds them but doesn't bundle them.
- Windows 11 only. The installer isn't code-signed yet.

Next steps include more scene presets promoted from one-off "lab" scenes, more library components and broader prompt coverage, each released with tests and a matching agent skill.

---

Source code is private. Interested in a demo or collaboration? Reach out via my portfolio: https://sagarshedage7.github.io
