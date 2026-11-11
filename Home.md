# ai-video-pipeline — Complete Technical Reference

> A reproducible, resumable pipeline that turns a timestamped narration script + image
> prompts into a finished, loudness-normalized 1080p narrated video.
> **Repo:** https://github.com/harshcode1/ai-video-pipeline
> **Stack:** Python 3.13 · edge-tts · fal.ai (FLUX.2 Turbo) · ffmpeg/ffprobe

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Tech Stack](#2-tech-stack)
3. [Pipeline Architecture](#3-pipeline-architecture)
4. [Repository Structure](#4-repository-structure)
5. [Stage-by-Stage Deep Dive](#5-stage-by-stage-deep-dive)
6. [Image-Provider Post-Mortem](#6-image-provider-post-mortem)
7. [Error Classification — the Part That's Actually Tested](#7-error-classification--the-part-thats-actually-tested)
8. [Input File Format](#8-input-file-format)
9. [CLI Reference](#9-cli-reference)
10. [Key Engineering Decisions](#10-key-engineering-decisions)
11. [Testing](#11-testing)
12. [How to Run Locally](#12-how-to-run-locally)

---

## 1. Project Overview

`ai-video-pipeline` converts two plain-text inputs — a timestamped narration script and a
matching list of image prompts — into a finished, narrated 1080p video: TTS voiceover with
per-line prosody, one AI-generated image per scene, a cinematic finish pass, crossfades, and
two-pass EBU R128 loudness normalization.

It is built around one hard constraint: **every stage is cached by content.** A 69-scene
render is a multi-hour, real-money job (image generation costs ~$0.019/image). A crash at
scene 50 must resume at scene 50, not restart from zero — so nothing in the pipeline assumes
a clean run.

There's also a Claude Code integration (`/make-video`, `/setup`) that drives the entire
process conversationally — asking for a topic, drafting the script, rendering a 45-second
sample for approval, then handing off the full multi-hour render — so no code needs to be
touched to make a video.

---

## 2. Tech Stack

| Concern | Technology | Notes |
|---|---|---|
| Language | Python | 3.13 |
| TTS | edge-tts | 7.3.1 — free, keyless, `hi-IN-SwaraNeural` voice |
| Image generation | fal.ai — FLUX.2 Turbo (Black Forest Labs) | default provider; pluggable, Gemini kept as fallback |
| HTTP | requests | 2.34.2 |
| Image I/O / validation | Pillow | 12.3.0 |
| File watching | watchdog | 6.0.0 — `src/watch.py` auto-rerun on input change |
| Video/audio engine | ffmpeg / ffprobe | external binary, not a Python package |
| Local upscaling (fallback only) | Real-ESRGAN (ncnn-vulkan) | auto-skips now that sources are already high-res |
| QA/forensics (optional) | numpy, librosa, opencv, praat-parselmouth | isolated in `requirements-forensics.txt`, never imported by a render |
| Testing | pytest | 265 tests, no network or API credits needed (fake providers + tiny synthetic ffmpeg clips) |
| Orchestration | Claude Code slash commands | `.claude/commands/make-video.md`, `setup.md` |

---

## 3. Pipeline Architecture

```
input/Script.txt    ─┐
input/Visuals.txt   ─┴─▶ parse ─▶ TTS ─▶ timing ─▶ images ─▶ upscale ─▶ assemble ─▶ output/*.mp4
```

| Stage | Module | What it does |
|---|---|---|
| 0. Parse | `src/parse.py` | Joins `Script.txt` + `Visuals.txt` on `MM:SS` timestamps into `build/scenes.json`. Validates the timestamp sets match exactly. No network. |
| 1. TTS | `src/tts.py`, `src/audio.py` | Per-line Hindi TTS via edge-tts (`hi-IN-SwaraNeural`), with per-line prosody from `[directives]` and real inserted silence for `[pause]`. Retries with exponential backoff. |
| 2. Timing | `src/timing.py` | Measures true audio duration with `ffprobe` — scene length follows the *actual* voiceover, not the nominal script timestamps. |
| 3. Images | `src/images.py` | One image per scene from the active `IMAGE_PROVIDER` (default: FLUX.2 Turbo at 2048×1152), throttled to 1 per 6s and disk-cached. Classifies API failures so deterministic ones fail immediately instead of burning retries. Style consistency via a fixed seed + identical style suffix. |
| 4. Upscale | `src/upscale.py` | Auto-skips: sources (2048×1152) already meet the working resolution. Real-ESRGAN 4× kept only for the case where sources are smaller. |
| 5. Assemble | `src/assemble.py` | Per-scene `zoompan` motion clip → cinematic finish filter chain → `xfade` crossfade chain → mux with two-pass EBU R128 loudness-normalized audio (`src/loudness.py`, target −14 LUFS). |

**Every stage is cached by a hash of its inputs** — a rerun after a crash, or after editing the
script, only redoes what changed (see §10).

---

## 4. Repository Structure

```
ai-video-pipeline/
├── CLAUDE.md                  auto-loaded context for Claude Code
├── .claude/commands/
│   ├── make-video.md          the /make-video conversational workflow
│   └── setup.md               environment install workflow
├── src/
│   ├── config.py               single source of truth: paths, voice, provider, filters
│   ├── parse.py                Script.txt + Visuals.txt → scenes.json
│   ├── tts.py / audio.py       edge-tts synthesis + silence insertion (75 + 78 lines)
│   ├── timing.py                ffprobe-measured scene durations
│   ├── images.py                pluggable image providers + error classification
│   ├── upscale.py               Real-ESRGAN fallback, GPU tile-size retry
│   ├── assemble.py              zoompan + xfade + loudness mux
│   ├── loudness.py              two-pass EBU R128 normalization
│   ├── render.py                CLI entrypoint, orchestrates all stages
│   ├── doctor.py                environment preflight check
│   ├── watch.py                 auto-rerun on input/ change
│   ├── forensics.py             QA: LUFS, pitch variation, motion metrics
│   ├── ffmpeg_utils.py           locates ffmpeg/ffprobe on PATH incl. winget
│   ├── silence.py               silence-clip generation for [pause]
│   ├── cache.py                 content hashes + atomic writes for every stage
│   ├── parallel.py              capped thread pool with fail-fast
│   └── ratelimit.py             thread-safe shared image rate limiter
├── tests/                       pytest suite: cache + invalidation matrix, parse, timing, doctor,
│                                 provider retry matrix, ffmpeg layer, pools (no network, no credits)
├── bench/                       parallel-stage benchmark script + results
├── input/                      Script.txt + Visuals.txt (gitignored, per-video)
├── build/                      all intermediates: audio, images, scene clips (gitignored)
├── output/                     finished videos (gitignored)
├── tools/                      Real-ESRGAN binary + models (gitignored, downloaded separately)
├── requirements.txt             core deps — small, pure-python, can't fail on a compile
└── requirements-forensics.txt  optional QA deps, isolated from the render path
```

`build/`, `output/`, and `tools/` are excluded deliberately: the first two are fully
reproducible from `input/` + `src/`, the third is a third-party download — keeping them out
is what keeps the repo a few hundred KB instead of several GB.

---

## 5. Stage-by-Stage Deep Dive

### `parse.py` — the join
```python
def ts_to_seconds(mm, ss) -> int: ...
def parse_header(lines): ...
def parse_script(path): ...
def parse_visuals(path): ...
def build_scenes(): ...
```
Joins both input files on `MM:SS` timestamps. If the timestamp sets don't match exactly, it
aborts and names which side is missing which key — rather than silently misaligning audio to
the wrong image. Pure text processing, no network calls, so it's a fast sanity check to run
before committing to a paid image-generation run.

### `images.py` — pluggable providers, real error handling
```python
class ImageProvider(abc.ABC):
    def fetch(self, prompt: str, out_path: Path) -> None: ...

class MissingAPIKeyError(RuntimeError): ...
class ImageRequestRejectedError(RuntimeError): ...
class ImageQuotaError(RuntimeError): ...
```
An abstract `ImageProvider` interface backs two concrete providers (fal.ai FLUX.2 Turbo,
Google Gemini) selected by one config flag (`IMAGE_PROVIDER`). At 421 lines this is by far
the largest module in the pipeline — deliberately over-built, because two providers already
died mid-project in the same month, so the cost of a provider swap mattered more here than
anywhere else in the codebase.

Gemini's response shape isn't officially documented, so `_extract_image_bytes()` *walks* the
JSON tree looking for the first plausible base64 image blob rather than hard-coding a guessed
field path — a defensive parsing choice that survives the API's undocumented shape changing
under it.

### `assemble.py` — motion, transitions, and the audio mux
```python
def render_scene_clip(scene: dict) -> Path: ...
def compute_offsets(durations: list, fade: float) -> list: ...
def build_xfade_filter(clip_durations: list, fade: float = config.CROSSFADE_SECONDS): ...
def xfade_chain(clip_paths: list, out_path: Path) -> None: ...
def mux_audio(video_path: Path, audio_path: Path, out_path: Path) -> None: ...
```
Each scene becomes its own `zoompan` motion clip, then a chain of `xfade` filters crossfades
consecutive clips together. `compute_offsets()` is the load-bearing function here — it
computes where in the timeline each crossfade should start, and a silent off-by-one would
cascade through every join in a 69-scene video, which is exactly why it's the one function
covered by `test_assemble.py`.

### `doctor.py` — preflight, not an afterthought
```python
check_python() → check_ffmpeg() → check_deps() → check_image_api()
→ check_upscaler() → check_inputs() → check_disk() → check_unit_tests()
```
Run before any real render. Verifies the Python version, that ffmpeg/ffprobe resolve on
`PATH` (including scanning the winget install location directly on Windows, so no shell
restart is needed after install), that the image API key is visible, that inputs parse
cleanly, and that disk space is sufficient — surfacing a wrong environment in seconds instead
of an hour into a paid render.

---

## 6. Image-Provider Post-Mortem

This project's README documents a real production incident rather than summarizing it away,
because the decisions only make sense with the timeline attached:

1. **Pollinations** (the original, keyless provider) silently capped every response at
   1024×576 regardless of the requested size — the actual cause of the soft/blurry output
   that Real-ESRGAN was being asked to fix after the fact. In Aug 2026 it also moved to
   prepaid credits; new prompts started failing `402 PAYMENT_REQUIRED` at a zero balance.
2. **Google Gemini** was the fix for image quality — native 16:9 4K generation meant nothing
   needed to be upscaled, cutting ~50 minutes off a full render. But its free image tier
   disappeared the same month: every Gemini image model now reports "Free Tier: not
   available," and a key on an unbilled project has a hard quota of zero.
3. **fal.ai / FLUX.2 Turbo** is the current default: ~8× cheaper than Gemini ($1.30 vs
   $10.42 per 69-scene video) and — more importantly than price — it exposes a **seed**,
   which is the style-consistency lever that both prior providers lacked or lost.

A full survey (documented inline in `config.py`, dated and verifiable) found no image
provider offering both a recurring free tier *and* native 16:9 at 1080p or above — settled
enough that the config explicitly tells future maintainers not to go looking again without
new evidence.

This is why `IMAGE_PROVIDER` is a one-line config flag and `ImageProvider` is an abstract
base class rather than a single hard-coded API call: the abstraction cost was paid up front
because the pipeline had already needed it twice.

---

## 7. Error Classification — the Part That's Actually Tested

`images.py`'s `_check_response()` classifies every non-200 response instead of blanket-retrying,
because a render is an unattended multi-hour job where retrying a deterministic failure six
times both wastes minutes and buries the real cause:

| HTTP status | Classified as | Behavior |
|---|---|---|
| 200 with zero-quota body | `ImageQuotaError` | fail immediately, no retry |
| 401 / 403 | `MissingAPIKeyError` | fail immediately, no retry |
| 429 (real rate limit) | — | exponential backoff, retry |
| 400 with rejected mime type | `_SwitchedMimeType` (internal) | swap JPEG↔PNG, retry once |
| 400 (other) | `ImageRequestRejectedError` | fail immediately, response body preserved |
| 5xx | — | exponential backoff, retry |

Every case in `test_images.py` (25 tests, 344 lines, no network or ffmpeg required) is a bug that
actually shipped:
- A bad key arrives as HTTP **400**, not 401/403 — and used to be retried six times under the
  wrong label before this classifier existed.
- A rejected `mime_type` had its explanation silently discarded by a bare `raise_for_status()`
  call — fixed by reading the response body before raising.
- A zero-quota response was being treated as a transient rate limit and slept through instead
  of failing fast.

The classifier is tested against real recorded response bodies, not hypothetical ones.

---

## 8. Input File Format

Two gitignored files, joined on `MM:SS` timestamps (the join key — order comes from
`Visuals.txt`):

**`Script.txt`** — narration with bracketed directives:
```
Title: Your video title here
Thumbnail Text: Short thumbnail hook

[00:00] [thoughtful] First line of narration.
[00:12] Second line of narration.
[00:28] [dramatic tone] A line delivered slower and lower.
[00:44] [pause]
[00:44] A line preceded by 400ms of silence.
```

| Directive | Effect |
|---|---|
| `whispers`, `softly` | slower, much quieter |
| `dramatic tone` | slower, lower pitch |
| `curious` | higher pitch |
| `thoughtful` | slightly slower |
| `sighs`, `exhales` | delivery color only (default prosody) |
| `pause` | insert 400ms of silence |
| `long pause` | insert 900ms of silence |

A pause is written as a standalone line sharing the timestamp of the content line that
follows it — both collapse into one scene. Unknown directives warn on stderr rather than
failing the parse.

**`Visuals.txt`** — one `IMAGE:` prompt per scene, same timestamps:
```
[00:00] IMAGE: A dark room, an empty lit throne, a still shadow in the fog. <style suffix>
[00:12] IMAGE: A golden crown floating in an empty brutalist hall. <style suffix>
```

A **byte-identical style suffix** repeated on every prompt, combined with the fixed
`IMAGE_SEED`, is what keeps all scenes reading as one film instead of N unrelated images —
the two reinforce each other, but only the suffix survives a provider swap (seeds aren't
portable across providers), so it's the one to guard most carefully.

---

## 9. CLI Reference

```bash
python src/doctor.py                        # environment preflight check
python src/parse.py                         # parse + inspect scene table, no network
python src/render.py --indices 1,2,5,34,65   # render a checkpoint subset of scenes
python src/render.py --all                   # full render
python src/render.py --all --no-upscale      # full render, skip Real-ESRGAN
python src/watch.py                          # auto-rerun pipeline on input/ change
python src/forensics.py                      # QA: LUFS, pitch/F0 variation, motion metrics
```

Optional `render.py` flags: `--label` names the output file, `--out` overrides the
output path, `--tts-workers N` / `--clip-workers N` set how many speech lines / scene clips run at
once (defaults: 4, and about half the CPU cores). Output lands in `output/`; every intermediate lands in `build/` (the content-hash
cache — never delete it mid-project).

**Claude Code path** (no code touched at all):
```
/make-video   # full conversational flow: topic → script → 45s sample → full render
/setup        # environment + API key setup only
```

---

## 10. Key Engineering Decisions

**Content-hash caching.** Every output is named by a short hash of everything that affects it
(speech: text + prosody + voice; image: full prompt + provider settings + seed; clip: picture +
narration length + motion + fps/filters; and so on, each with a per-stage version string), and a
stage skips when its exact file exists. A crash 50 scenes into a 69-scene run resumes by
rerunning the same command, and editing the script re-runs only what changed. This replaced
caching by scene *number*, which silently reused stale files: editing scene 3's text kept the old
voiceover, and inserting a scene shifted every later scene onto the previous scene's audio and
picture with no error. Files are written to a temp name and moved into place (`os.replace`), so a
crash can't leave a half-written file that looks valid. Old index-named files are ignored, never
deleted.

**Capped pools, a shared image limiter, and images stay sequential.** Speech lines and scene clips
run on a plain `ThreadPoolExecutor` with a worker cap (`--tts-workers`, default 4;
`--clip-workers`, default about half the cores); the first failure cancels pending work and
re-raises the original error. Images are not parallelized: the provider limit is one request per
6 seconds, enforced by a thread-safe limiter shared by every provider object. Measured with real
edge-tts (12 lines, 3 runs, one laptop): 15.86 s median with 1 worker vs 3.91 s with 4; network
latency varies. Clip-rendering speedup is not measured yet (the first attempt was invalid).

**Per-scene zoompan motion variants** chosen from each picture's content hash (not its position, so moving a scene never changes its
motion or re-renders its clip), because pure center
zoom-in across 69 consecutive clips read as visually monotonous against a reference video
that varies its motion.

**Small, pure-python `requirements.txt`** with QA dependencies (numpy, librosa, opencv,
praat-parselmouth) isolated in a separate `requirements-forensics.txt` that a render never
imports — so an environment where a native-compiled optional dependency fails to build still
produces videos.

**`forensics.py` as a measurement tool, not a gate.** "Sounds flat" and "looks static" are
subjective complaints; forensics.py turns them into numbers (F0 standard deviation in
semitones, RMS dynamic range, mean inter-frame difference) so a suspected regression can be
confirmed or ruled out rather than argued about.

---

## 11. Testing

```bash
pip install -r requirements-dev.txt    # adds pytest
python -m pytest                       # everything (media tests need ffmpeg)
python src/doctor.py                   # preflight; also runs a fast pytest selection
```

No network and no credits: providers are fakes, and the media tests use tiny synthetic clips with
real ffmpeg. The two original files still run standalone (`python tests/test_images.py`).

**Current size: 265 tests across 21 files (about 2,400 lines of tests against about 2,100 lines of
pipeline code in `src/`), all passing.** The largest groups are the cache layers (audio, image, clip, upscale,
final keys and the invalidation matrix: about 100 tests) and the image-provider failure matrix
(`test_images.py` + `test_provider_errors.py`: 35 tests).

| Area | Covers |
|---|---|
| cache + invalidation matrix | stable hashes, atomic writes, and counting real stage runs when a line/prompt is edited, a scene is inserted/reordered/deleted, or fps/seed/voice/loudness changes |
| `parse.py`, `timing.py`, `doctor.py` | mismatched timestamps, directives and pauses; measured durations; missing ffmpeg/key reported |
| image providers | the full HTTP-status → retry / fail-fast matrix for fal and Gemini, backoff checked |
| ffmpeg layer | argument lists only, `-nostdin`, real-duration xfade offsets, explicit 48 kHz loudnorm output |
| pools + limiter | worker cap, no duplicate requests, resume after a crash, fail-fast cancel, shared rate limit |

Not covered yet: an end-to-end render test with audio/video drift measurement, and a measured
clip-rendering speedup.

---

## 12. How to Run Locally

**Prerequisites:** Python 3.13, ffmpeg/ffprobe on `PATH`.

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows; source .venv/bin/activate on Unix
pip install -r requirements.txt
```

```powershell
# ffmpeg on Windows
winget install --id Gyan.FFmpeg -e

# Image API key (required — no provider has a free tier)
setx FAL_KEY "your-key-here"      # persists for future shells
$env:FAL_KEY = "your-key-here"    # current shell
```

Create `input/Script.txt` and `input/Visuals.txt` (see [Input File Format](#8-input-file-format)), then:

```bash
python src/doctor.py     # confirm the environment is ready
python src/render.py --all
```

A full ~69-scene run takes **1–2 hours**. Cost is roughly **$1.30** in image-generation API
calls at the default FLUX.2 Turbo settings.
