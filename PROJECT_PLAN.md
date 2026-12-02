# Project Plan: HTML to MOV/WebM Converter

## Overview

Build a Python CLI that renders self-contained HTML to transparent video using Playwright + FFmpeg.

## Phases

### Phase 0: Scaffold (Day 1)

- [ ] Create `pyproject.toml` with metadata, dependencies, entry point
- [ ] Create `requirements.txt` (prod + dev extras)
- [ ] Create folder structure per README
- [ ] Create `html_to_mov/__init__.py` with version
- [ ] Verify `pip install -e .` works
- [ ] Verify `python -m html_to_mov --help` shows usage

### Phase 1: CLI & Args (Day 1-2)

**File:** `html_to_mov/cli.py`

- [ ] `ArgumentParser` with all options from README table
- [ ] Validate input file exists, output extension matches format
- [ ] Parse `--fps`, `--duration`, `--width`, `--height` as int/float
- [ ] Handle `--transparent` / `--no-transparent` / `--bg-color` mutually exclusive
- [ ] Set up logging (verbose flag)
- [ ] Return typed config object / dataclass

### Phase 2: Progress Config (Day 2)

**File:** `html_to_mov/progress.py`

- [ ] `ProgressConfig` dataclass: `fps`, `duration`, `width`, `height`, `transparent`, `bg_color`, `easing`, `show_progress`
- [ ] Property `total_frames` = `int(fps * duration)`
- [ ] Property `frame_interval_ms` = `1000 / fps`
- [ ] Method `frame_time(frame_idx)` → timestamp in seconds
- [ ] Easing functions: `linear`, `ease-in`, `ease-out`, `ease-in-out` (CSS cubic-bezier equivalents)
- [ ] Unit tests for frame count, timing, easing values

### Phase 3: HTML Renderer (Day 3-4)

**File:** `html_to_mov/renderer.py`

- [ ] Class `HTMLRenderer` with `ProgressConfig`
- [ ] `async def render(html_path: Path, output_dir: Path) -> List[Path]`
- [ ] Launch Chromium with:
  - `--transparent` flag for transparent background
  - `--disable-gpu`, `--no-sandbox` (CI compatibility)
  - Viewport: `width` × `height`
  - Device scale factor: 1
- [ ] Load HTML via `page.goto(f"file://{html_path}")`
- [ ] Wait for:
  - `networkidle`
  - Fonts loaded: `await page.evaluate("document.fonts.ready")`
  - Optional: custom `data-ready="true"` on body
- [ ] Capture frames:
  - Loop `total_frames` times
  - `await page.screenshot(path=frame_path, type="png", omit_background=transparent)`
  - Progress bar update (tqdm or custom)
- [ ] Return sorted list of frame paths
- [ ] Cleanup: close browser, context

**Key Playwright settings:**
```python
browser = await playwright.chromium.launch(
    headless=True,
    args=["--disable-gpu", "--no-sandbox", "--disable-dev-shm-usage"]
)
context = await browser.new_context(
    viewport={"width": width, "height": height},
    device_scale_factor=1,
    is_mobile=False,
    has_touch=False,
    color_scheme="light",
    reduced_motion="no-preference",
)
if transparent:
    context.set_default_timeout(30000)
```

### Phase 4: Video Encoder (Day 4-5)

**File:** `html_to_mov/encoder.py`

- [ ] Class `VideoEncoder` with config
- [ ] `def encode(frames: List[Path], output: Path, config: ProgressConfig) -> Path`
- [ ] Build FFmpeg command per output format:

**MOV (ProRes 4444, alpha):**
```bash
ffmpeg -y -framerate {fps} -i {frame_dir}/frame_%04d.png \
  -c:v prores_ks -profile:v 4444 -pix_fmt yuva444p10le \
  -colorspace bt709 -color_primaries bt709 -color_trc bt709 \
  {output}.mov
```

**WebM (VP9, alpha):**
```bash
ffmpeg -y -framerate {fps} -i {frame_dir}/frame_%04d.png \
  -c:v libvpx-vp9 -pix_fmt yuva420p -auto-alt-ref 0 \
  -b:v 0 -crf 30 -row-mt 1 \
  {output}.webm
```

- [ ] Run via `subprocess.run()`, capture stderr, check return code
- [ ] Progress: parse FFmpeg `frame=` output for progress bar
- [ ] Cleanup temp frame directory on success
- [ ] Error handling: missing ffmpeg, encode failure, disk space

### Phase 5: Main Pipeline (Day 5)

**File:** `html_to_mov/__main__.py` or `cli.py` entry

- [ ] Wire: `cli.parse_args()` → `ProgressConfig` → `HTMLRenderer.render()` → `VideoEncoder.encode()`
- [ ] Temp directory for frames: `tempfile.mkdtemp(prefix="html2mov_")`
- [ ] Try/finally: cleanup temp dir on any error
- [ ] Logging: start, frame capture progress, encode progress, done
- [ ] Exit codes: 0 success, 1 input error, 2 render error, 3 encode error

### Phase 6: Tests (Day 6)

**Files:** `tests/`

- [ ] `test_progress.py` — frame count, timing, easing
- [ ] `test_renderer.py` — mock Playwright, verify args, frame capture calls
- [ ] `test_encoder.py` — mock subprocess, verify ffmpeg args per format
- [ ] `test_cli.py` — arg parsing, validation, help output
- [ ] `fixtures/sample.html` — minimal animated HTML for integration test
- [ ] Integration test: `pytest tests/integration/test_e2e.py` (mark slow, optional)

### Phase 7: Polish & Docs (Day 7)

- [ ] `examples/basic.html` — simple CSS animation
- [ ] `examples/progress.html` — progress bar demo
- [ ] Update README with any CLI changes
- [ ] Add `CHANGELOG.md`
- [ ] Verify `pipx run` or `python -m html_to_mov` works from any dir
- [ ] GitHub Actions CI: lint, typecheck, test (Ubuntu + Windows)

## Dependencies

**prod (requirements.txt):**
```
playwright>=1.40
tqdm>=4.66
```

**dev (requirements-dev.txt or [dev] extra):**
```
pytest>=8.0
pytest-asyncio>=0.23
pytest-mock>=3.12
ruff>=0.5
black>=24.0
mypy>=1.10
pre-commit>=3.6
```

**system:** FFmpeg, Playwright Chromium (`playwright install chromium`)

## File Specs

| File | Lines (est) | Key Exports |
|------|-------------|-------------|
| `cli.py` | 100 | `parse_args()`, `Config` dataclass |
| `progress.py` | 80 | `ProgressConfig` dataclass |
| `renderer.py` | 150 | `HTMLRenderer` class |
| `encoder.py` | 120 | `VideoEncoder` class |
| `utils.py` | 50 | `setup_logging()`, `find_ffmpeg()` |
| `__main__.py` | 40 | `main()` entry |

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Playwright API changes | Pin version, test on update |
| FFmpeg not in PATH | `shutil.which("ffmpeg")`, clear error |
| Transparent background fails | Test both MOV/WebM, document `--no-transparent` fallback |
| Large frame count → disk | Stream frames to FFmpeg via pipe (Phase 8) |
| Font rendering inconsistent | Document inline font requirement |

## Phase 8 (Future): Streaming Frames to FFmpeg

- Avoid temp disk usage: `page.screenshot()` → bytes → FFmpeg stdin pipe
- Requires `subprocess.Popen(stdin=PIPE)` and async frame generation
- Reduces disk I/O, enables longer videos

## Milestones

| Milestone | Target | Criteria |
|-----------|--------|----------|
| M1: Scaffold | Day 1 | `pip install -e .` works |
| M2: CLI + Progress | Day 2 | Args parse, config validates |
| M3: Renderer | Day 4 | Captures PNG frames from HTML |
| M4: Encoder | Day 5 | Produces valid MOV/WebM |
| M5: Pipeline | Day 5 | End-to-end works on sample.html |
| M6: Tests | Day 6 | `pytest` passes, coverage >80% |
| M7: Release | Day 7 | Docs, examples, CI green |

## Definition of Done

- [ ] All phases complete
- [ ] `python -m html_to_mov examples/basic.html -o out.mov` produces playable transparent video
- [ ] `python -m html_to_mov examples/basic.html -o out.webm` produces playable transparent video
- [ ] All tests pass
- [ ] Lint, typecheck clean
- [ ] README matches actual CLI