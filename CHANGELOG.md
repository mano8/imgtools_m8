# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> `2.1.0` (below) is reconstructed from Git history under
> `A32-changelog-version-parity` — tagged and released with no changelog
> entry. The two prior `## [2.0.0]` entries (dated 2026-05-29 and 2026-06-05)
> were siblings describing one and the same tagged `v2.0.0` release (there is
> no separate tag for the 2026-05-29 content); they are merged into the single
> entry below, dated at the tag's actual commit date, so the file no longer
> carries two headings for one version.

## [2.2.0] - 2026-12-13

### Security

- **`Pillow` floor raised to `>=13.0.0`** (`pyproject.toml` and
  `requirements.txt`; was `>=12.2.0`). Pillow 13.0.0 is the only release with
  the fixes for PYSEC-2026-4326 … PYSEC-2026-4343: decoder and encoder
  memory-safety and DoS issues (raw `P;2L`/`P;4L` decoders, TIFF encoder
  use-after-free and ColorMap over-read, FlashPix tile overflow, multi-frame
  loaders, XBM ReDoS and others). With the old floor, an install could still
  resolve a vulnerable 12.x. `media-worker-m8`, the sole consumer, already
  ships `pillow==13.0.0` in its lock (since `1.0.3`) and raises its own floor
  to `>=13.0.0`. **Why a minor:** an environment held on Pillow 12 can no
  longer install this release.

### Fixed

- **32-bit integer images (`I` mode) encode to PNG again on Pillow 13.**
  Pillow 13 refuses to write `I` as PNG; Pillow 12 clipped the values to
  `0..65535` on save and wrote `I;16`, with a deprecation warning no test
  exercised. A 32-bit TIFF (`image/tiff` is an upload type of
  `media-service-m8`) requested as a PNG variant raised `OSError: cannot
  write mode I as PNG`. `_convert_color_mode` now converts `I` to `I;16` for
  PNG, and the output is pixel-identical to Pillow 12's. Float (`F`) images
  to PNG still raise, as they did on Pillow 12.

### Changed

- Dev dependencies: `types-psutil` requirement raised to
  `>=7.2.2.20261206` (#86) and `types-tqdm` to `>=4.70.0.20261204` (#85).

## [2.1.4] - 2026-12-03

### Fixed

- **`dnn` extra capped at `opencv-contrib-python<5.1`.** OpenCV 5.1.0 cannot
  load the bundled EDSR TensorFlow `.pb` super-resolution models:
  `dnn_superres.readModel` routes them to the new ONNX importer, which fails
  with `(-215:Assertion failed) model_proto.has_graph()`. A fresh
  `pip install imgtools_m8[dnn]` on 2.1.3 resolves OpenCV 5.1 and DNN
  upscaling breaks. 5.0.0 loads the models and the full suite passes.
- **`requirements-dev.txt`: `opencv-contrib-python-headless>=5.0.0.93,<5.1`.**
  Dependabot #82 had raised the floor to `>=5.1.0.95`, which forced the
  broken OpenCV into the dev environment (3 upscaler tests fail). CI's
  `.[cli,test]` install does not include OpenCV, so its checks stayed green.
- Dependabot ignores `opencv-contrib-python*` `>=5.1` until the models ship
  as ONNX.

### Changed

- CI: `actions/upload-artifact` bumped from 7.0.1 to 7.0.2 (#76) and
  `pypa/gh-action-pypi-publish` from 1.14.2 to 1.14.3 (#77).
- Dev dependencies: `types-psutil` requirement raised to
  `>=7.2.2.20261122` (#80, #81) and `types-tqdm` to `>=4.70.0.20261122`
  (#79).

## [2.1.3] - 2026-09-26

### Changed

- CI: `codecov/codecov-action` bumped from 7.0.0 to 7.1.0 (#71).
- Dev dependencies: `build` requirement raised from `>=1.6.0` to `>=1.6.1`
  (#72).

---

## [2.1.2] - 2026-09-13

### Changed

- `ruff` `target-version` set to `py312` to match the Python 3.12 floor
  raised in `2.1.1`.

---

## [2.1.1] - 2026-08-15

### Added

- `tests/test_changelog_version_parity.py` — asserts the current
  `imgtools_m8.__version__` has a matching `## [x.y.z]` heading in
  `CHANGELOG.md`, and that no two headings claim the same version, so a
  release can no longer ship undocumented and the duplicate-`2.0.0` defect
  found by `A32-changelog-version-parity` cannot recur.

### Changed

- **Breaking:** floor raised to Python 3.12 (`requires-python`, classifiers,
  the CI test matrix, and `.readthedocs.yaml` all dropped 3.11).

### Documentation

- Merged the two sibling `## [2.0.0]` entries into one and backfilled the
  missing `2.1.0` entry below (`A32-changelog-version-parity`).

---

## [2.1.0] - 2026-06-07

### Added

- `process_image_async` / `process_images_async` — a non-blocking sibling to
  the synchronous `process_image` bytes API. The CPU-bound Pillow/OpenCV
  pipeline is offloaded to a worker thread via `asyncio.to_thread` so it no
  longer blocks an event loop (e.g. FastAPI routes); `process_images_async`
  fans multiple sources out concurrently with `asyncio.gather`, preserving
  input order. No new runtime dependency — stdlib `asyncio` only.

---

## [2.0.0] - 2026-06-05

### Breaking Changes

- `ImageTools` class removed — use `ImageProcessing` with a `conf` dict instead
- `ProcessConf` class removed — use `ImageProcessingSchema` dict config directly
- `opencv-contrib-python` is now optional — DNN upscaling requires `pip install imgtools_m8[dnn]`
- `MultiProcessImage` no longer inherits from `ImageTools` — use composition via `conf` dict

### Added

- `imgtools` CLI command with `--source`, `--output`, `--format`, `--width`, `--height`,
  `--size`, `--downscale`, `--upscale`, `--allow-upscale`, `--max-bytes`, `--subdirs`,
  `--flatten`, `--workers`, `--config`, `--debug` flags
- `[cli]` optional extra (`colorama>=0.4.6`) for colored log output
- `configure_logging()` uses colorama colors per log level when the `[cli]` extra is installed
- `num_processes` parameter on `MultiProcessImage` for direct worker-count override;
  clamped to `cpu_count - 1` to prevent system saturation
- `ImageProcessing` as the single authoritative image-processing pipeline (PIL + Pydantic)
- `global_options` config key: fallback formats and byte-limit for all `output_options` entries
- `include_subdirs` config key: scan subdirectories when source is a directory
- `flatten_output` config key: write all outputs flat (no subdir mirroring)
- DNN upscaling in `ImageProcessing` via optional `model_conf` parameter
- `CV2_AVAILABLE` module-level flag in `img_expander` for runtime cv2 detection
- `MultiProcessImage` composition pattern: one `ImageProcessing` instance per worker process
- Pool initializer (`_init_worker`) so DNN models load once per worker, not once per image
- `psutil` and `tqdm` made optional in `multiprocess.py`
- `ruff` and `mypy` added to dev tooling (`requirements-dev.txt`, `pyproject.toml`)
- pytest configuration in `pyproject.toml` (`testpaths`, `addopts`)
- 34 tests covering guards, static helpers, `process_file`, `run`, and `_enforce_max_bytes`
- `process_image(bytes) -> list[VariantResult]` storage-agnostic in-memory API
- `imgtools download-models` CLI; DNN models fetched on demand and SHA256-verified
- `IMGTOOLS_M8_MODELS_DIR` env override for model location
- `ModelNotFoundError` raised with a download hint when a required model is absent
- Models removed from the wheel (≈111 MB) — fetched to the user cache instead
- `Dockerfile` CUDA build upgraded to CUDA 13.3 / Ubuntu 24.04 / OpenCV 4.13;
  `CUDA_ARCH_BIN` build-arg added for GPU-specific compile (e.g. `8.9` for RTX 40xx)
- `.env.example` documenting `OPENCV_VERSION` and `CUDA_ARCH_BIN` build arguments
- `.dockerignore` to exclude `tests/`, `build/`, `docs/` from the Docker build context
- Docker section in README covering CUDA build, run, and compute-capability reference

### Changed

- Docker base image pinned by digest (`nvidia/cuda:13.3.0-cudnn-devel-ubuntu24.04`)
- Dockerfile now uses a Python venv so pip deps and OpenCV bindings share one environment
- `ENTRYPOINT` + `CMD ["--help"]` replacing the previous `command:` override

### Fixed

- `multiprocess.py` crash on import (missing `signal`, `List`, `Tuple` imports)
- DNN model was loaded once per image — now loaded once per worker process via pool initializer
- Schema `@model_validator` methods had wrong return-type annotations (`OutputOptions` on all)
- `get_format_kwargs` in `helpers/image_utils.py` raised `TypeError` due to `isinstance` on `Annotated[Union[...]]`
- `logging.basicConfig()` called at module level in multiple files — removed from all except `__init__.py`
- `requirements.txt` re-encoded as UTF-8 (was UTF-16 LE, broke `pip install`
  inside Docker)
- Coverage scoped to the `imgtools_m8` package only; pytest and VS Code
  reporter aligned
- All `ruff`, `mypy`, and `bandit` errors resolved across the codebase

### Removed

- `ImageTools` class (`img_tools.py` deleted)
- `ProcessConf` class (`process_conf.py` deleted)
- `upscaler.py` (dead code, replaced by `_dnn_upscale` in `ImageProcessing`)
- `helpers/cv_utils.py` (only used by `upscaler.py`)
- `modules/` directory (empty stubs)
- `ve_utils` dependency — replaced with `isinstance()` throughout
- `img_tools_sav.py`, `core/conf.py`, `core/source_scan.py` (dead/empty files)
- `tests/test_img_tools.py` and `tests/test_precess_conf.py` (obsolete tests)

### Build

- Python 3.11–3.14 declared as supported range in `setup.cfg`
- CI workflow split into independent jobs with SHA-pinned actions and
  Dependabot config

## [1.1.0] - 2024-01

### Added

- Pydantic v2 schema (`ImageProcessingSchema`) for config validation
- `OutputSize` with `fixed_width`, `fixed_height`, `fixed_size`, `fixed_downscale`, `fixed_upscale` variants
- Format discriminated union (`FormatConfig`) for JPEG, WEBP, PNG, GIF, AVIF

## [1.0.0] - 2023-06

### Added

- Initial release with `ImageTools` and `ProcessConf`
- OpenCV-based DNN super-resolution via `ImageExpander`
- `MultiProcessImage` for parallel batch processing
