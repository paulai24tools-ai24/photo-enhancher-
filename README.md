# Master Prompt — Paul and Rakesh Project

> Paste this whole file into a new Claude or Claude Code session to resume exactly where this left off. It contains the idea, the scope decisions, what was actually built, and the open questions — not just a summary.

---

## 1. One-liner

An AI that reads a photo the way a creative director would — subject, mood, light, story — and turns that read into design direction. Working name for the product concept: **AI Visual Identity Studio**.

## 2. Origin idea (condensed)

The original concept was much bigger than a single tool: a "Creative Operating System" where one uploaded photo could become dozens of different creative outputs — posters, magazine covers, campaign shots, wallpapers — each in a different design language (A24 Film, Vogue Editorial, Studio Ghibli, Swiss Typography, etc.), produced by a pipeline of specialist AI "agents" (vision analyst, lighting director, color artist, prompt engineer, quality inspector...).

Five conceptual layers were proposed:
1. **Image Understanding** — read meaning, not just objects (not "person, black shirt" but "quiet confidence, premium branding opportunity")
2. **Creative Director AI** — recommend direction, don't make the user pick from a menu
3. **Transformation Pipeline** — a real multi-stage process (analysis → planning → generation → critique → refinement), not upload-then-generate
4. **Design DNA** — style as a named design language/reference, not a generic filter
5. **Multi-Agent System** — ten specialist roles collaborating

This is a strong *vision* document. It is not a build spec — it assumes infrastructure (real image generation, backend, auth, billing, video) that doesn't exist in a chat artifact.

## 3. Scope decision for v1 (made deliberately, not by default)

Given the gap between the vision and what's buildable in a single chat artifact, v1 was scoped down on purpose:

- **What v1 is:** the *intelligence layer* only — vision analysis → creative direction → prompt synthesis. Real Claude API calls, not mocked reasoning.
- **What v1 is not:** image generation, multi-agent orchestration, motion/video, backend, auth, billing. These were explicitly deferred, not forgotten.
- **Why:** proving the hard, differentiated part (does AI creative-direction reasoning actually add value, or is it generic-sounding?) is cheap to test now. Infrastructure is expensive to build before that question is answered.

## 4. What was actually built: LOUPE

A working single-file HTML artifact (`code/loupe.html`). Real, not a mockup, for everything except final image rendering:

- **Upload** → downscales and base64-encodes the photo client-side
- **Vision analysis** (real Claude API call, vision input) → subject, mood, story, lighting, composition
- **Direction recommendation** (same call) → 4 distinct design directions, each with a named reference (design language), rationale tied to specifics in *this* photo, palette, mood words
- **Prompt synthesis** (second real Claude API call) → a production-ready image-generation prompt, negative prompt, camera notes, lighting setup, for the user's chosen direction
- **Final render** → intentionally mocked (a palette-gradient placeholder), with an in-app explanation of why, not hidden from the user

Design direction: "LOUPE" concept — a photographer's loupe/light-table aesthetic. Dark warm charcoal base, film-sprocket rail motif (photography metaphor made structural, not decorative), Fraunces (display) + IBM Plex Sans/Mono (body/data). Documented so the aesthetic isn't lost if rebuilt.

**Verdict as of last review: 7/10.** Real and honestly scoped. What would push it higher: running it against real varied photos to check whether the four directions actually diverge meaningfully or start feeling templated — that test hasn't been run yet.

## 5. The wall we hit: real image generation

The user wants step 5 for real: take the photo, produce an actual new/reimagined image (not just a text prompt describing one). This was pushed on directly and the honest findings were:

- **No image-generation tool is available in this chat at all** — not built-in, not via artifact. Claude's API (even inside an artifact) is text + vision only; it does not generate images.
- **Canva** (connected) was tried first. Two hard blockers:
  - Its asset-upload tool only accepts already-public URLs — it explicitly refuses to take private/local files, and explicitly refuses to route around that by publishing the user's photo somewhere public as a workaround.
  - Even with an image uploaded, `generate-design` *composites* an existing photo into a designed layout (poster, wallpaper, collage) — it does not repaint or reimagine the photo's content. Different capability from what was asked for.
- **Adobe for creativity** was identified as the right-shaped tool (Firefly-class generative transformation) but the user declined to connect it.
- **Embedding a real image-gen API key (Replicate/fal.ai/Stability/OpenAI Images) directly in the artifact's client-side code** was ruled out on principle, not just difficulty: the key would be exposed in page source to anyone who opens the artifact, and most providers block direct browser calls (CORS) specifically to prevent this.

**Conclusion:** real "photo in, new photo out" generation needs one of:
- (a) A connected image-generation MCP connector (Adobe, Hugging Face, or similar) — user declined for now, or
- (b) A real backend holding a secret API key server-side, proxying requests — this is a **Claude Code** project, not a chat-artifact project.

There is no third option inside a chat artifact. This was stated directly rather than worked around with another mock.

## 6. Open questions (need Paul's decision, not more building)

1. **The wedge:** is the product the *analysis* (people pay for creative direction) or the *output* (people pay for finished images)? This determines almost everything about what to build next, more than any technical choice.
2. **First paying user:** who specifically? (Founder wanting LinkedIn banners? Photographer wanting client previews? Someone else?) Not yet answered.
3. **Generation route:** Adobe connector, Hugging Face connector, or custom backend with a chosen image-gen API, once ready to revisit.
4. **Breadth vs depth:** the origin idea listed 20+ output formats (Netflix poster, Vogue cover, album cover...). Flagged risk: that's breadth-first thinking. One use case proven deep is the stronger next step before expanding.

## 7. Immediate next actions

1. Run LOUPE (`code/loupe.html`) against 5-6 real, varied photos. Judge honestly: do the four directions actually feel different and specific, or generic and interchangeable?
2. Answer the wedge question (Section 6.1) before writing more code.
3. When ready to build real generation: move to Claude Code, not another chat artifact. Either wire a proxy backend with an image-gen API key, or connect Adobe/Hugging Face properly with time to work through their actual asset-upload requirements.

## 8. How to resume

Open a new Claude Code session (recommended, since the next real step — a generation backend — needs one), paste this file in, and say what you want to work on from Section 6 or 7. Everything needed to pick back up without re-explaining is above.
