# AGENTS.md — step-by-step install for an AI coding agent (Claude Code, Codex, Cursor...)

This file is for an agent setting up the project on a **Windows 10/11 PC with an NVIDIA GPU (≥ 4 GB VRAM)**. Follow the
steps in order. **On a Mac (Apple Silicon) skip to "6b. macOS".** Every step has a command, the expected output and a check. Do not skip a check. Turkish is fine for the
user-facing texts; commands are language-neutral. `CLAUDE.md`, `GEMINI.md` and `.github/copilot-instructions.md` point here (this file is the single source). Short version: `AGENTS_HIZLI.md` (12-step decision tree, exit code table). Error codes: `docs/hata_imzalari.json`.

## First, do this (agents)
- **Run first:** `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\tani.ps1`. Read-only: it prints the system, the card, the Python candidates, `ayarlar.json` and a DEVIATIONS section (first Python on PATH, locally changed files, `SES_*` overrides, settings that differ from `ayarlar.example.json`, a model copy in the Hugging Face cache). Read it to the user in plain words.
- **Keep a notebook:** `DURUM.md` in the repo root (git-ignored; `<ROOT>` instead of paths). Top three lines: `Now:` / `Next:` / `Question for you:`; below, one line per step with [measured] / [read] / [guess] and the command it came from. Update it after every step.
- **NEVER:** lower a quality setting; run two GPU jobs at once; clone a voice you were not given; change system Python, PATH, registry or the user profile; use a force flag to get past an error.
- **ASK first:** delete, move or re-download anything; install Python, packages or the engine; start a GPU run.
- **Same error twice:** stop; take the message and the first 20 log lines to the user. The 12-step card with exit codes is `AGENTS_HIZLI.md`.

Hard rules for agents working in this repo:
- Quality settings are fixed: 16 steps, cfg 2.0 (`ses_tasarim/motor.py: FIXED`). Never lower them "for speed".
- One GPU job at a time. Do not run two engine processes concurrently (`GGML_ASSERT mem_buffer`).
- Voice cloning is only for the user's own voice or a voice used with its owner's explicit permission. Keep the
  permission confirmation and the AI-generated notice in the UI; do not remove or bypass them. See `ETHICS.md`.
- Keep install paths short (`C:\vox`). Long paths break nvcc at the 260-character limit.
- `patches/*.patch` are LF. Never convert them to CRLF (`.gitattributes` protects them).
- Do not commit `ayarlar.json`, `sesler/`, `onbellek/`, models or build output (see `.gitignore`).

Two install paths. **Path A (default): prebuilt engine from the Releases page, no compiler.** Path B: build the engine
from source (needs Visual Studio Build Tools). Use A unless the user asks for B or the GPU is not covered by the release
(see "Supported GPUs" below).

## 0. Prerequisites (check, install what is missing)

| Need | Path | Check command | Expected | If missing |
|---|---|---|---|---|
| NVIDIA driver ≥ 570 (CUDA 12.8 runtime) | A, B | `nvidia-smi --query-gpu=name,driver_version,memory.total --format=csv,noheader` | e.g. `NVIDIA GeForce GTX 1050 Ti, 581.29, 4096 MiB` | update the driver (admin) |
| Git | A, B | `git --version` | `git version 2.x` | `winget install Git.Git` |
| Python 3.10–3.13, 64-bit | A, B | `py -3 -c "import sys,struct;print(sys.version,struct.calcsize('P')*8)"` | `3.1x ... 64` | `winget install Python.Python.3.12`, then open a new shell. 3.14 and newer are NOT supported (no numpy wheels); `kur.ps1` picks 3.12, 3.13, 3.11 or 3.10 itself even when `py -3` shows a newer one. The Microsoft Store "python" alias is not a Python; `kur.ps1` skips it |
| curl, tar (built into Windows 10 1803+) | A, B | `curl.exe --version`, `tar.exe --version` | version lines | update Windows |
| Disk | A | `fsutil volume diskfree C:` | ≥ 8 GB free | model 2.95 GB + CUDA DLL zips 0.7 GB + extracted 0.9 GB + engine 0.1 GB |
| Visual Studio 2022 Build Tools with **Desktop development with C++** (MSVC v143, Windows SDK, **C++ CMake tools for Windows**) | B only | `"%ProgramFiles(x86)%\Microsoft Visual Studio\Installer\vswhere.exe" -products * -requires Microsoft.VisualStudio.Component.VC.Tools.x86.x64 -property installationPath` | a path like `C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools` | `winget install Microsoft.VisualStudio.2022.BuildTools --override "--passive --wait --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"` (needs admin, ~7 GB) |
| Disk | B | `fsutil volume diskfree C:` | ≥ 12 GB free | + nvcc/cccl 0.2 GB + source 0.1 GB + build 0.4 GB |
| RAM | A, B | ≥ 8 GB total, ≥ 4.5 GB free when generating | – | – |

Known-good toolchain: VS 2022 17.14 (MSVC 14.44), CUDA 12.8.2 redist, Windows 10 22H2, driver 581.29. CUDA 13 does
**not** support Pascal (GTX 10xx); CUDA 11.8 does not build with MSVC 14.44. This is why the installer pins CUDA 12.8.

**Supported GPUs.** CUDA release v0.3.2 `audiocpp_cli.exe` carries native code for sm_61 (GTX 10xx), sm_75 (RTX 20xx),
sm_86 (RTX 30xx), sm_89 (RTX 40xx), sm_120a (RTX 50xx) plus compute_89 PTX; other CUDA GPUs from Pascal on run the PTX
through the driver JIT (works, slower first start). Maxwell (GTX 9xx) and older: not supported by CUDA 12.8. Verified
only on a GTX 1050 Ti 4 GB. Check what a given exe contains with `cuobjdump --list-elf audiocpp_cli.exe` (CUDA
`cuda_cuobjdump` redist package).

**Vulkan (experimental, AMD/Intel/NVIDIA).** Engine v0.3.2 (patches 0001 + 0002, word timings included), two release
zips: `…-win64-vulkan.zip` (AVX2 build; also uses FMA, F16C, BMI2) and `…-win64-vulkan-uyumlu.zip` (SSE2, any x86-64; a
voice's first reading ~2.2x as long, later readings same speed). `kur.ps1 -Kok C:\vox -Vulkan` runs
`model,python,hazir,ayar,kontrol` (no `cuda` step; `python` first because it picks the package): `-Islemci oto` (default)
reads numpy's CPU detection via `python -m ses_tasarim.islemci`, then test-runs the AVX2 exe from a temp folder and
installs the compatible zip on any result but `ok`; `-Islemci avx2|uyumlu` forces one. It writes `"backend": "vulkan"`,
`"cuda_bin": ""`; `kontrol` needs a `Vulkan:N` line from `--list-devices` and, when several devices are listed, writes
the index of the `[GPU]` line as `"cihaz"` (passed to the engine as `--device N`). Cards with
`maxComputeWorkGroupCount` < 2^20 (e.g. Intel HD 630) decode in 5 s chunks (`ses_tasarim/vulkan_sinir.py`; audio
unchanged). Tested on a GTX 1050 Ti via Vulkan (same seed → bit-identical wav) and Intel HD Graphics 630 (integrated;
~8 GB system RAM while reading); not on AMD by us. Build: `derle.ps1 -Vulkan [-VulkanSdk <dir>] -Islemci
native|avx2|tasinabilir` (`kur.ps1` has no Vulkan build path; needs `glslc.exe`, Vulkan headers incl.
`spirv/unified1/spirv.hpp`, `vulkan-1.lib`; `VULKAN_SDK` env var is the default). Runtime: a driver with Vulkan 1.2+
(`vulkan-1.dll`). Details: `docs/vulkan.md`.

## 1. Get the code

```powershell
git clone https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi.git
cd voxcpm2-turkce-ses-tasarimi
```
(`kur.ps1` creates `.venv` and installs `requirements.txt` itself in its `python` step.)

## 2. Path A: run the installer with the prebuilt engine (default)

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\kur.ps1 -Kok C:\vox
```
Takes ~10 min (downloads ~3.7 GB). Run it in the background and poll the log if your tool has a timeout. Expected
marker lines, in order: `MODEL_OK`, `CUDA_OK`, `HAZIR_OK`, `PYTHON_OK`, `AYAR_OK`, `KONTROL_OK`, `KURULUM_OK`. The
script is idempotent: re-run it after a failure; verified downloads are skipped. The last step runs the engine's
`--list-devices` and fails loudly if no `CUDA:0` device is seen.

Steps can be run one at a time with `-Adim model,cuda,hazir,python,ayar,kontrol` (any subset, comma-separated). What each
step does and how to check it by hand:

| Step | Does | Check |
|---|---|---|
| `model` | downloads `voxcpm2-q8_0.gguf` from `https://huggingface.co/audio-cpp/audio.cpp-gguf/resolve/661a224e9d9adbd49c01626f85e426f5f425d771/VoxCPM2-GGUF/voxcpm2-q8_0.gguf` (pinned commit; the file on `main` was replaced on 2026-10-19 with a different build, 2 955 007 488 bytes, sha256 `8df1faf2…`, not verified with this engine) to `C:\vox\model\` | `(Get-FileHash C:\vox\model\voxcpm2-q8_0.gguf).Hash` = `C8E01AB4416011E12A28F24EDE298A1AA5CE64B43F8E8AAAD53B1E2FE7C96432`, size 2 955 000 480 bytes |
| `cuda` | downloads the CUDA 12.8.2 redist zips (cudart, cublas, cufft; with `-Derle` also nvcc, cccl; sha256 pinned in the script), merges them into `C:\vox\cuda\{bin,include,lib}`; no system install, PATH untouched | `cudart64_12.dll`, `cublas64_12.dll`, `cublasLt64_12.dll`, `cufft64_11.dll` exist in `C:\vox\cuda\bin` |
| `hazir` | downloads the release zip pinned in the script (`$REL_SURUM`, `$REL_ZIP_SHA`, `$REL_EXE_SHA`) from `https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/releases/download/<version>/<zip>`, verifies both sha256, unpacks `audiocpp_cli.exe` (+ LICENSE, THIRD_PARTY.md, README.txt) into `C:\vox\motor\build\bin\` | `(Get-FileHash C:\vox\motor\build\bin\audiocpp_cli.exe).Hash` equals `$REL_EXE_SHA` in `scripts\kur.ps1` |
| `python` | finds a 64-bit Python 3.10-3.13 (tries `py -3.12`, `-3.13`, `-3.11`, `-3.10`, then `py -3`, `python`, `python3`), refuses an existing `.venv` built with another version (before any download; it never deletes it), creates `.venv` in the repo, `pip install -r requirements.txt` | `.venv\Scripts\python.exe -c "import numpy, soundfile; print('ok')"` → `ok` |
| `ayar` | writes `ayarlar.json` in the repo root with the paths above | `type ayarlar.json` shows `motor`, `model`, `cuda_bin` |
| `kontrol` | checks exe + DLLs, runs `audiocpp_cli.exe --list-devices` with `C:\vox\cuda\bin` on PATH | prints a `CUDA:0 "<GPU name>"` line, then `KONTROL_OK` |

Offline or testing a zip you already have: `-HazirZip <path>.zip` (the sha256 must still match the pinned one).

## 2b. Path B: build the engine from source

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\kur.ps1 -Kok C:\vox -Derle
```
Takes ~30-45 min (downloads ~4 GB, build ~15-25 min on 6 cores). Markers, in order: `MODEL_OK`, `CUDA_OK`, `KAYNAK_OK`,
`BUILD_OK`, `DERLE_OK`, `PYTHON_OK`, `AYAR_OK`, `KONTROL_OK`, `KURULUM_OK`. Extra steps:

| Step | Does | Check |
|---|---|---|
| `kaynak` | downloads audio.cpp v0.7.2 tarball (sha256 `cab8db31…6cbf`), extracts to `C:\vox\motor\src` with Windows' own `tar.exe`, applies `patches/0001-voxcpm2-4gb-ve-hiz.patch` with `git apply` | inside `C:\vox\motor\src`: `git apply --reverse --check <repo>\patches\0001-voxcpm2-4gb-ve-hiz.patch` exits 0 (patch is applied) |
| `derle` | `scripts\derle.ps1` → CMake + Ninja + nvcc (all from Build Tools / the CUDA zips), target `audiocpp_cli`, `-DCMAKE_CUDA_ARCHITECTURES=<Mimari>` | `C:\vox\motor\build\bin\audiocpp_cli.exe` exists (~34 MB for one architecture); log ends with `BUILD_OK` |

GPU architecture for the build: `-Mimari native` (default) compiles for the GPU in this PC. Explicit values: GTX 10xx → `61`,
RTX 20xx → `75`, RTX 30xx → `86`, RTX 40xx → `89`, RTX 50xx → `120`; a list like `"61-real;75-real;86-real;89;120"` builds
a multi-GPU exe (what the release uses; ~5× longer CUDA compile). Fewer cores / quieter PC: `-Paralel 2`.

## 2c. Install layout and agent discipline
These rules apply to you (an AI agent) and to any sub-agent you start. They exist so that installing the engine leaves nothing behind outside its folders and downloads nothing twice.

1. **One root, plus the repo folder.** The engine install lives under one root, `<KOK>` (`-Kok`, default `C:\vox`): `motor` (engine), `cuda` (CUDA DLLs), `model` (the model file), `indirme` (downloaded zips and unpacking leftovers), `.onbellek\pip` (pip cache) and `gecici` (temporary files); only the folders that are really used are created.
   - Two things stay OUTSIDE the root on purpose, so the defaults do not change: the Python environment `<repo>\.venv`, and your own data in the repo folder (`ayarlar.json`, `sesler\`, `onbellek\` with measurements). Map: `README.md`, "Disk layout and removal".
   - Note the two caches: `<repo>\onbellek\` is application data; `<KOK>\.onbellek\` (dot prefix) is the install cache.
2. **No trace outside these folders.** For its own process only, `kur.ps1` sets `PIP_CACHE_DIR` to `<KOK>\.onbellek\pip` and `TMP`/`TEMP` to `<KOK>\gecici` while it installs the Python packages (`derle.ps1` already redirects `TEMP` for its build).
   - If you have already set your own `PIP_CACHE_DIR`, `kur.ps1` leaves it alone and uses it; an empty one is pointed into the root. `TMP` and `TEMP` always go to the root (this process only).
   - It does not change the system PATH (the CUDA DLLs are used from `<KOK>\cuda`, never added to PATH), the user profile, the registry or any global setting, and you must not either (no `setx`, no profile edits, no `reg add`).
   - `HF_HOME`, `HF_HUB_CACHE` and `TORCH_HOME` are not needed: the model comes from one pinned URL with a sha256 check, not through `huggingface_hub` or `torch.hub`; if you add a tool that uses them, point them into the root too.
   For your own manual `pip` calls in the same terminal (nothing is saved; the terminal forgets it when closed):
   ```powershell
   $env:PIP_CACHE_DIR = "<KOK>\.onbellek\pip"; $env:TMP = "<KOK>\gecici"; $env:TEMP = $env:TMP
   ```
3. **No double download.** A complete file with the right sha256 is skipped; an interrupted download continues from its `.part` file; a ready engine zip you already downloaded is used with `-HazirZip <path>` (its sha256 is still checked). Never fetch the model or the engine into a second place and never start a second `kur.ps1` while one is running.
4. **Measure first.** Check the prerequisites table above and the free disk (at least 8 GB for the prebuilt engine, 12 GB to build) before any download; tell the user the sizes and sources and wait for a yes. Run the dry run `kur.ps1 -Kok <KOK> -Kuru` (it writes and downloads nothing, prints one list of `HATA:` / `UYARI:` lines; exit 0 ready, 1 Python problem, 3 disk or driver not enough).
5. **Show before you delete.** Before removing anything (a half install, `indirme` leftovers, an old `.venv`) show the user the path, the size and the reason. The supported uninstall is deleting the two folders listed in the README (back up `sesler\` first: those are the user's voices); never delete anything else, never delete the user's own models. The scripts never delete the `.venv` or the user's data; they delete only their own leftovers (`.part` files and the `_ac_` unpacking folders in `indirme`).
6. **Same error twice: stop.** Do not try a third time; take the message and the first 20 lines of output to the user.
7. **Sub-agents follow the same rules.** Put these rules in the brief of any agent you start; one GPU job and one install at a time (`GGML_ASSERT mem_buffer` otherwise); no agent edits the install scripts to get past a check.

## 3. Verify the engine sees the GPU

```powershell
$env:PATH = "C:\vox\cuda\bin;" + $env:PATH
C:\vox\motor\build\bin\audiocpp_cli.exe --list-devices
```
Expected: a line containing `CUDA:0` and your GPU name. If only `CPU` is listed, the CUDA DLLs are not on PATH or the
driver is too old.

## 4. Smoke test (uses the GPU, ~1-2 min)

```powershell
.venv\Scripts\python.exe -m ses_tasarim.oku --liste
```
Expected: `Hazır sesler` followed by 14 voices: `hazir/anlatici_de` … `hazir/anlatici_zh` (language column `de` … `zh`)
and the 7 Turkish voices `hazir/belgesel_hanim` … `hazir/yasli_bilge` (`tr`).

```powershell
.venv\Scripts\python.exe -m ses_tasarim.oku --ses hazir/belgesel_hanim --metin "Merhaba, bu bir deneme okumasıdır." --cikti cikti\ilk
```
Expected last line: `bitti: ~3 sn ses, ~60-90 sn, VRAM tepe < 3300 MB → ...\cikti\ilk\okuma.wav` (the first run encodes
the reference, ~50 s; later runs with the same voice take ~2 s per second of audio). `cikti\ilk\ozet.json` lists the
sentences with start/end times. Play `okuma.wav` (48 kHz mono) to confirm.

Design test (~1 min):
```powershell
.venv\Scripts\python.exe -m ses_tasarim.tasarla --ad deneme --cesit 1 --tohum 42 --tarif "A calm Turkish woman in her forties with a warm, low voice, speaking slowly and clearly. Clean studio recording, no background noise." --metin "Merhaba, ben sakin sesli bir anlatıcıyım. Uzun yolculukları, eski şehirleri ve küçük insan hikâyelerini anlatmayı severim. Sesim yavaş ve sıcaktır; dinleyeni acele ettirmez, her cümleye nefes aldırır. Belgesellerde ve sesli kitaplarda yanınızdayım."
```
Expected: `çeşit 1: tohum 42, ~20-30 sn → ...\sesler\deneme\cesit_01` and `süre ~55 sn, VRAM tepe ~2800 MB`.

Other languages (all 30 VoxCPM2 languages tested; bundled voices: tr, en, fr, de, es, ru, zh, ja): the language is detected from the text (voice card `dil` if unsure), `--dil` is optional and overrides.
```powershell
.venv\Scripts\python.exe -m ses_tasarim.oku --ses hazir/anlatici_fr --metin @hazir_sesler/anlatici_fr/ornek_okuma_metni.txt --cikti cikti\fr
```
Expected: `bitti: ~11 sn ses, ...`. Offline unit tests (no GPU): `.venv\Scripts\python.exe -m unittest discover -s tests`
→ `OK`. To design and audition a voice with the user, follow `.claude/skills/ses-tasarimi/SKILL.md`.

Example prompts (no GPU): `.venv\Scripts\python.exe -m ses_tasarim.ornekler --dil en` → 18 lines (`en_belgesel_erkek`
… `en_spor_erkek`). If the user does not know what to describe, offer these: `--ornek <id>` designs from one
(`docs/ornek_tarifler.md`).

If the user wants to **dub videos** with a voice, point them to [DubWorld](https://github.com/alexturkey/dubworld): it
installs this repository as its VoxCPM2 engine (`scripts\kur.ps1 -Adim voxcpm2`, NVIDIA GPU) and reads a voice from
here with `ses.voxcpm2_ses = "<name>/<variant>"` (or a voice folder path).

## 5. Web UI

```powershell
.venv\Scripts\python.exe -m ses_tasarim.arayuz
```
Expected: `Arayüz hazır: http://127.0.0.1:8765/`. It binds 127.0.0.1 only and does **not** open a browser: tell the
user to open that address (or open it for them). Another port: `--port 8800`. If the port is busy the server exits with
`Address already in use` instead of silently sharing it. API check: `curl.exe http://127.0.0.1:8765/api/sesler` → JSON
with `"hazir"` (7 items). Jobs run one at a time (`/api/is/<id>` → `durum` sirada/calisiyor/bitti/hata; on `hata` the
`iz` field holds the traceback). Stop with Ctrl+C.

## 6. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Double-clicking `audiocpp_cli.exe` says `cudart64_12.dll` (or `cublas64_12.dll`) `was not found` | the exe is a command-line engine; the CUDA DLLs live in `C:\vox\cuda\bin` and are put on PATH by the Python package, not by Windows | never double-click it; run `kur.ps1` (puts exe, DLLs, model, settings in place), then `python -m ses_tasarim.arayuz` or `ses_tasarim.oku` |
| `bu kur.ps1 sürümünde hazır motor sha256'sı yok` | old checkout | `git pull` |
| `yerel zip sha256 tutmadı` / `exe sha256 tutmadı` | zip is not the pinned release build | download the pinned `$REL_SURUM` zip from Releases, or build (Path B) |
| `64-bit Python 3.10-3.13 bulunamadı` (the message lists any rejected version it found, e.g. `3.15`) | no real Python in 3.10-3.13: none installed, only the Store alias, or only 3.14+ (no numpy wheels; pip would try a source build and fail with `Unknown compiler(s)`) | `winget install Python.Python.3.12`, new shell, re-run `-Adim python,ayar,kontrol` (several Pythons can live side by side; `kur.ps1` picks the supported one) |
| `var olan .venv desteklenmeyen Python 3.xx ... kullanıyor` | the repo's `.venv` was created earlier with a Python outside 3.10-3.13 (or its Python was uninstalled); `kur.ps1` reuses a `.venv` as is and never deletes it | delete the folder named in the message (`Remove-Item -Recurse -Force <repo>\.venv`), re-run `-Adim python,ayar,kontrol`; the same check exists in `kur.sh` and `kur-linux.sh` |
| `motor ekran kartını görmedi` (KONTROL) | driver < 570, GPU not CUDA, or a Maxwell/older card | update driver; check `nvidia-smi`; see "Supported GPUs" |
| `sha256 tutmadı` | partial or changed download | re-run `kur.ps1`; the `.part` file is deleted automatically |
| `yama uygulanamıyor` | source is not pristine v0.7.2, or patch converted to CRLF | delete `C:\vox\motor\src`, re-run `-Adim kaynak`; check `git config core.autocrlf` (patch must stay LF) |
| `yama sessizce atlandı` | `C:\vox` is inside another git repository | move `-Kok` outside any repo, or `git apply --directory=...` |
| nvcc `Could not open output file ...obj.d` or `C1083` | path too long | shorter `-Kok` (e.g. `C:\v`) |
| `cmake configure failed` with CUDA not found | `C:\vox\cuda\bin\nvcc.exe` missing or VS lacks CMake/Ninja | re-run `-Adim cuda`; add "C++ CMake tools for Windows" to Build Tools |
| `C2137` during build | NUL byte inside a patch | never edit the patch in an editor that inserts NUL; re-clone |
| `--list-devices` shows only CPU | CUDA DLLs not on PATH, driver < 570, or GPU arch mismatch | `cuda_bin` in `ayarlar.json`; update driver; Path B with the right `-Mimari` |
| First generation on an RTX card takes minutes before any output | the driver is JIT-compiling the PTX (exe has no native code for that GPU) | normal once; cached by the driver. For full speed build Path B with `-Mimari native` |
| `motor rc=...` and `GGML_ASSERT mem_buffer` | two GPU jobs at once or < 4.5 GB free RAM | run one job; close other GPU apps |
| `CapacityError` | a single line exceeds the KV budget | shorten the line (one sentence per line) |
| EOS missing (`şu satırlar düzgün bitmedi`) | sentence too long or odd punctuation | split the sentence; remove digits and quotes (write numbers in words) |
| `okunamayan işaret` | digits or quotes in text | write numbers in words (`iki bin yirmi altı`), remove quotes |
| Build is slow / PC freezes | all cores used | `-Paralel 4` (kur.ps1 / derle.ps1) or `derle.ps1 -DusukOncelik` |

## 6b. macOS (Apple Silicon, Metal)

No prebuilt engine: the installer builds it from source with Metal (~1 min). Details and measurements: `docs/mac.md`.

| Need | Check | If missing |
|---|---|---|
| Apple Silicon | `uname -m` → `arm64` | Intel Macs are untested |
| Xcode Command Line Tools + Metal compiler | `xcrun --sdk macosx --find metal` → a path | `xcode-select --install` (full Xcode also works) |
| cmake, Python 3.10-3.13 | `cmake --version`, `python3.12 --version` | `brew install cmake python@3.12` |

```bash
bash scripts/kur.sh            # root ~/vox; --kok <dir>; --adim model,kaynak,derle,python,ayar,kontrol
```
Expect `MODEL_OK`, `KAYNAK_OK`, `DERLE_OK`, `PYTHON_OK`, `AYAR_OK`, `KONTROL_OK` (with a `MTL:0 "Apple M…" [GPU]` line) and
finally `KURULUM_OK`. `ayarlar.json` gets `"backend": "metal"`, `"cuda_bin": ""`. Smoke test (step 4) works the same with
`.venv/bin/python`; the UI starts with `./baslat.command`. Determinism check: run the same reading twice, the two
`okuma.wav` files must have the same `shasum`.

## 6c. Ubuntu / Linux (NVIDIA CUDA, experimental)

Follow `docs/linux.md`. `scripts/kur-linux.sh` builds the pinned, patched audio.cpp source with CUDA and creates
`.venv` using Python 3.10–3.13; it never invokes sudo. Alternatively build `Dockerfile.linux` (Ubuntu 24.04,
CUDA 12.8.1, default GPU architecture 86 / RTX 30xx; override for other cards). Run the offline tests and a real
reading and design on the GPU before claiming support for a new platform. Keep quality settings and the
loopback-only UI / Host checks unchanged. Use SSH forwarding for remote access. Do not call this stable across
Ubuntu versions based on one machine's result.

## 7. Layout

```
ses_tasarim/      Python package: ayarlar (settings), okunus (text prep), motor (engine), tasarla (step 1), oku (step 2), arayuz (web UI), ornekler (example prompts)
                  klonla (consented-voice cloning), okuma_listesi (reading list), taslaklar (reading drafts), ses_yonetimi (rename/hide/trash),
                  sure_tahmini (progress-bar time estimate); __init__.py holds __version__ (shown in the UI header) and utf8_cikti (CLI UTF-8)
ses_tasarim/arayuz_dilleri/  UI text in 30 languages (<lang>.json, same keys in every file)
user data (never in git): sesler/ (designed voices, okuma_listesi.json, taslaklar.json, yerel_katman.json), ayarlar.json, onbellek/sure_olcumu.json
ses_tasarim/ornek_tarifler/  roller.json (18 English role templates) + <lang>.json (nationality, accent, design texts): 144 examples, docs/ornek_tarifler.md
hazir_sesler/     14 bundled synthetic voices (7 Turkish + anlatici_<en|fr|de|es|ru|zh|ja>): referans.flac + ses.json (+ ornek_okuma.mp3)
.claude/skills/ses-tasarimi/  Claude Code skill: design, reference-based audition, sentence-by-sentence reading (EN + TR)
docs/cok_dilli.md multilingual use, per-language commands, lessons
tests/            offline unit tests (python -m unittest discover -s tests)
patches/          0001-voxcpm2-4gb-ve-hiz.patch — audio.cpp v0.7.2 changes (LF, apply with git apply)
scripts/          kur.ps1 (installer: prebuilt or -Derle; -Kuru = dry run), derle.ps1 (build), release_zip.ps1 (packs a release zip)
                  denetim.py (--hizli: all repo gates in seconds; --tam adds the unit tests), on_kontrol.ps1 (same, with a clear message if Python is missing),
                  gizlilik_denetimi.py, yama_bekcisi.py, dil_eslik_denetimi.py (+ dil_profili.json), pr_kapi.py, pr_kombinasyon.py, tani.ps1 (local diagnostic; -Hata finds an error code)
ayarlar/          okunus_sozlugu.tsv pronunciation dictionary
docs/4gb.md       how it fits in 4 GB, measurements
docs/marka_sesi_rehberi.md   brand voice guide (prompt pattern, seeds, ethics)
docs/test_seti/cumleler.txt  shared Turkish test set (CC0; digit sentences need spelling out for this reader)
CONTRIBUTING.md   how to contribute (starter issues #5-#8, first PR in 5 steps, PR rules); SECURITY.md private reporting; PRIVACY.md, SUPPORT.md
AGENTS_HIZLI.md, llms.txt, CLAUDE.md, GEMINI.md, .github/copilot-instructions.md, .aider.conf.yml: agent entry points (only AGENTS.md holds the rules)
docs/hata_imzalari.json + docs/SIK_HATALAR.md: stable error codes (SES-E-...)
.github/          ISSUE_TEMPLATE (install problem form, Discussions link), pull_request_template.md, dependabot.yml, release.yml, workflows/denetim.yml (a failing check fails the run)
ayarlar.example.json, requirements.txt, LICENSE (Apache-2.0), THIRD_PARTY.md, ETHICS.md
```

Questions: [Discussions](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/discussions). Install failures:
[issue form](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/issues/new?template=kurulum-sorunu.yml).

## 8. Making a new release (maintainer)

1. Build the multi-GPU exe at a neutral, short path (the exe embeds source paths through `__FILE__`):
   `derle.ps1 -Kaynak E:\b\src -Build E:\b\bm -Cuda E:\b\cuda -Mimari "61-real;75-real;86-real;89;120"`.
2. Byte-scan the exe for personal paths (UTF-8 and UTF-16) → must be 0. `cuobjdump --list-elf` → sm_61/75/86/89/120a.
3. `scripts\release_zip.ps1 -Exe <exe> -Surum vX.Y.Z` → `dist\...zip`; copy `ZIP_SHA256` / `EXE_SHA256` into
   `kur.ps1` (`$REL_SURUM`, `$REL_ZIP`, `$REL_ZIP_SHA`, `$REL_EXE_SHA`), commit, tag, upload the zip to the GitHub Release.
4. Test on a clean root: `kur.ps1 -Kok <short> -HazirZip dist\...zip`, then after publishing without `-HazirZip`.
