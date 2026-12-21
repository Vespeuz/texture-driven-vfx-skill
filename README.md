<!-- markdownlint-disable MD032 MD033 -->

<p align="center">
  <img src="assets/vfx-banner.webp" alt="Texture-Driven VFX Skill — RGBA textures and flipbooks, low-poly geometry, animated GLB export" width="100%">
</p>

<p align="center">
  An open, portable AI skill for creating lightweight animated 3D visual effects.<br>
  <em>Make it look expensive, but render cheaply.</em>
</p>

<p align="center">
  <a href="https://github.com/Vespeuz/texture-driven-vfx-skill/releases/latest"><img src="https://img.shields.io/badge/VERSION-2.0-5B9BF0?style=for-the-badge" alt="Version 2.0"></a>
  <img src="https://img.shields.io/badge/PYTHON-3.10%2B-3C53B6?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/OUTPUT-GLTF%202.0%20%7C%20GLB-5B9BF0?style=for-the-badge" alt="Output: glTF 2.0 / GLB">
  <a href="LICENSE"><img src="https://img.shields.io/badge/LICENSE-UNLICENSE-3C53B6?style=for-the-badge" alt="License: The Unlicense"></a>
</p>

---

## 🤔 **What is this skill all about?**

**Texture-Driven VFX** turns reference videos, images, or a written effect brief into **self-contained, animated GLB effects** for games and real-time 3D — built from original RGBA textures, low-poly geometry, and native glTF animation instead of heavy meshes and custom shaders.

* **Textures do the visual work** — detailed RGBA sprites, flipbooks, and padded texture atlases carry the silhouettes, gradients, and energy detail.
* **Geometry stays deliberately simple** — planes, crossed cards, cylinders, cones, rings, and ribbons with purpose-built UVs.
* **Animation is native glTF** — node translation, rotation, and scale, morph targets, STEP-gated flipbooks, and optional rigid-skin draw batching.
* **Portable, self-contained GLBs** — embedded textures and standard materials; no mandatory custom shader, runtime code, or engine extension.
* **Measured, not guessed** — validators check triangles, texture sizes, animation timing, and estimated draw submissions, while real GPU cost gets profiled in your target engine.

> 🎯 _Default budgets: **512 × 512** atlases · every meaningful frame kept at source cadence · **fewer than 10** base-pass draw submissions, under **20** as a fallback._

---

## 🎬 **Showcase**

<p align="center">
  <img src="assets/magic-spell-vfx.png" alt="Blue cylindrical magic beam and cyan magic circle in Blender" width="707">
</p>

<p align="center"><em>Blue cylindrical magic beam + custom cyan magic circle — Blender viewport preview of an animated GLB</em></p>

---

## 📦 **What it produces**

| Output | What's in it |
|:--|:--|
| **Animated GLB** | Embedded textures, standard glTF materials, native animation — default clip name `Animation` |
| **RGBA textures** | Original sprites, padded atlases, or authorized baked sequences |
| **Editable inputs** | JSON effect specifications or flipbook manifests |
| **QA report** | Triangle count, texture sizes, animation timing, estimated draw submissions, and portability notes |
| **Visual review** | Reference comparison sheets and target-engine playback checks where available |

---

## ⚡ **Installation**

1. **Clone the repo and install the two dependencies**

   ```bash
   git clone https://github.com/Vespeuz/texture-driven-vfx-skill.git
   cd texture-driven-vfx-skill
   python -m pip install -r requirements.txt
   ```

2. **Hand the folder to your agent** — copy the whole repository into your agent's skills directory, keeping `SKILL.md`, `scripts/`, `examples/`, and `references/` together. Or point any file-reading agent straight at [`SKILL.md`](SKILL.md).

> 💡 _No special runtime required: **Python 3.10+** with Pillow and NumPy. **FFmpeg / FFprobe** are optional — needed only for video inspection and authorized video-derived flipbooks._

---

## 🚀 **Quick start**

**Let your agent do the work.** Give it a reference and a sentence:

> Use the texture-driven-vfx skill to recreate this magic beam as an animated GLB. Preserve the source animation cadence, use 512 × 512 textures, and target fewer than 10 draw calls.

**Or build the bundled procedural shockwave yourself:**

```bash
python scripts/build_vfx.py --spec examples/rising_shockwave.json --out output/rising_shockwave.glb
python scripts/validate_glb.py output/rising_shockwave.glb --strict
```

That writes a **24-triangle** animated GLB — 11 animation channels, about 137 KB, and strict validation passes with zero errors.

**Three ready-made specs in [`examples/`](examples/):**

| Spec | Effect | Triangles | Est. submissions | Channels |
|:--|:--|--:|--:|--:|
| [`rising_shockwave.json`](examples/rising_shockwave.json) | Rising shockwave with ground ring, filaments, splash, and sparks | 24 | 7 | 11 |
| [`healing_pulse.json`](examples/healing_pulse.json) | Healing circle, soft glow, stream, and sparks | 12 | 4 | 7 |
| [`slash_arc.json`](examples/slash_arc.json) | Slash arc with impact star | 8 | 2 | 3 |

_Every spec rebuilds from scratch with `scripts/build_vfx.py` and passes `--strict` validation. Built GLBs and atlases are gitignored — [`output/README.md`](output/README.md) has the regeneration commands, including an optional draw-call batcher._

> 🎨 _Bring your own artwork: list unique slot names in `texture.tiles` and pass `--tiles <folder>` with matching RGBA PNGs, or supply a correctly aligned 4×4 atlas with `--atlas`._

---

## 🧰 **Toolbox**

Everything lives in [`scripts/`](scripts/) — plain Python, no build step.

| Task | Tool |
|:--|:--|
| Original RGBA sprites and static effects | [`atlas.py`](scripts/atlas.py) · [`build_vfx.py`](scripts/build_vfx.py) |
| Flipbooks, authorized alpha extraction, baked motion | [`flipbook.py`](scripts/flipbook.py) |
| Shader-independent flipbook GLB export | [`build_flipbook.py`](scripts/build_flipbook.py) |
| Custom low-poly meshes and UVs | [`mesh_shapes.py`](scripts/mesh_shapes.py) |
| Native transforms, morphs, and layered specs | [`build_vfx.py`](scripts/build_vfx.py) |
| Rigid-skin draw batching | [`batch_drawcalls.py`](scripts/batch_drawcalls.py) |
| Texture resizing that keeps geometry and animation | [`optimize_textures.py`](scripts/optimize_textures.py) |
| Video inspection and storyboards | [`inspect_video.py`](scripts/inspect_video.py) |
| Structure, timing, and reference QA | [`validate_glb.py`](scripts/validate_glb.py) · [`check_flipbook.py`](scripts/check_flipbook.py) · [`compare_frames.py`](scripts/compare_frames.py) |

---

## 🗂️ **Repo tour**

```text
texture-driven-vfx-skill
├── SKILL.md                  the agent workflow — the heart of the skill
├── USAGE.md                  setup, prompts, commands, budgets, compatibility
├── about.md                  overview and design principles
├── assets/                   README banner + showcase still
├── examples/                 effect specs + JSON Schema
├── references/               technique guides + measured reference analysis
├── scripts/                  the pipeline: build, flipbook, batch, resize, validate
├── tests/                    regression tests for the v1 and v2 workflows
├── output/                   regeneration instructions + metrics (GLBs stay untracked)
├── requirements.txt          Pillow + NumPy
└── LICENSE                   The Unlicense
```

---

## 📝 **Good to know**

* **One camera isn't full 3D** — a flipbook built from video recreates what the reference camera saw; a single viewpoint can't prove exact volumetric geometry or occluded motion. Review it from several angles.
* **No shaders travel inside the GLB** — UV scrolling, shader distortion, bloom, additive blending, billboarding, and particle simulation are runtime features. Bake or approximate them offline when your target engine can't provide them.
* **Draw-call counts are estimates until profiled** — structural counts don't measure GPU fill cost. Check real draw calls, transparent overdraw, and texture memory in the destination renderer.
* **Cadence comes first** — the workflow never silently drops, deduplicates, or retimes frames to hit a triangle or draw budget. Ask before trading motion quality for size.
* **Batching has boundaries** — rigid-skin batching merges compatible indexed sprites and preserves geometry and animation, but it doesn't accept existing skins, morphs, or nested hierarchies. Keep a skin-free export when the target viewer's skinning support is unknown.
* **Defaults** — glTF 2.0 GLB, Y-up, 512 × 512 source atlases, clip name `Animation`, fewer than 10 base-pass draw submissions (< 20 fallback). Unlit materials use `KHR_materials_unlit` with a standard PBR fallback.
* **Assets are never bundled** — reference footage and third-party models stay local; generated GLBs and atlases are reproducible from the scripts in this repo.

---

## 📚 **Documentation**

* **[Usage guide](USAGE.md)** — installation, example prompts, quick-start and optimization commands, performance budgets, compatibility, and contributing.
* **[Agent instructions](SKILL.md)** — the complete production workflow an agent follows, plus export conventions.
* **[V2 techniques](references/V2_TECHNIQUES.md)** — flipbooks, custom meshes, layered effects, morphs, baked shader motion, and batching recipes.
* **[Texture workflow](references/TEXTURE_WORKFLOW.md)** — procedural and image-model-assisted texture generation, atlas layout, and custom tiles.
* **[Observed references](references/REFERENCE_ANALYSIS.md)** — what was measured from the reference files and the design lessons taken from them.
* **[About](about.md)** — project overview, principles, and what changed in v2.0.

---

## 🤝 **Contributing**

Suggestions, issues, and pull requests are welcome — open an [issue](https://github.com/Vespeuz/texture-driven-vfx-skill/issues) or send a PR with a reproducible example.

1. Keep existing workflows working, and add regression coverage for anything new.
2. Report visual and structural test results separately — they answer different questions.
3. Never commit private or unauthorized reference footage or third-party models.

Run the test suite from the repo root (10 tests, a few seconds):

```bash
python -m unittest discover -s tests -v
```

More detail lives in the [usage guide](USAGE.md#contributing).

---

## 📄 **License**

**[The Unlicense](LICENSE)** — free to use, modify, share, and sell, for personal or commercial projects. No attribution required. Provided as-is, without warranty. Third-party materials, if any, remain subject to their respective rights.

**Version 2.0** · Made with ❤️ by **[Vespeuz](https://github.com/Vespeuz)**
