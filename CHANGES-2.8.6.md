# llmserver 2.8.6: the two 2.8 lines joined

After 2.8.2 the releases split into two lines with the same version numbers:

| Line | 2.8.3 | 2.8.4 | 2.8.5 |
|---|---|---|---|
| A | Start at boot (`autostart on boot`, `boot.log`) | Defences against malicious Hugging Face repositories (ARTEX), secrets kept from engines | Secure defaults |
| B (GitHub, 24 and 25 Nov) | SkillSpector installed by llmserver, a stricter sandbox, gateway and build fixes | llama.cpp CUDA builds and `--latest` fixes | — |

The upload of 2.8.5 on 3 December replaced line B on GitHub, so `main` lost B's features. 2.8.6 contains both lines. Nothing from either line was removed.

`README.md`, `document.md` and `security-design.md` in this folder contain both lines. The manual labels B's test results by their dates, so its two other "2.8.3" and "2.8.4" are not confused with line A.

## How it was merged

- **Method:** a three-way merge, with 2.8.2 as the common base.
- **Conflicts:** only four, all lines that both sides changed. Each was combined by hand, keeping both sides:
  - the version number;
  - the trust helper now gets both the SkillSpector path (B) and the YARA rules (A);
  - each run record now has both `BY=` (A, boot) and `BUILD=` (B, old-build cleanup). This affects two records.
- **Checks on the result:**
  - Every line that either side added is in 2.8.6, except the lines 2.8.6 rewrote: those four, the list of path settings and one comment in the settings file.
  - Every function, setting, Python function and rule from 2.7.5, 2.8.0, 2.8.1, 2.8.2 and both lines is present.
  - The only function gone since 2.7.5 is `gh_latest`. 2.8.1 replaced it with `gh_release` on purpose.
  - 2.8.1's comment clean-up removed no code; every code line it removed was rewritten for the version settings.
- **The trust helper:** it is the same as 2.8.5, plus B's SkillSpector entry in the SBOM.

## What 2.8.6 has from line B

- **SkillSpector is installed by llmserver.**
  - `llmserver install skillspector`, `install all` and `setup` install NVIDIA SkillSpector v2.13.7 from a pinned commit.
  - The source is checked by its content SHA-256, and its packages come from a hash-locked file.
  - The first marketplace skill check installs it if it is missing (with `auto_install on`).
  - `versions` and the SBOM list it.
  - `skillspector auto` uses this copy before one on `PATH`.
- **Sandbox:**
  - `/mnt` (Windows drives under WSL2), `/media` and `/run/media` are hidden, and `sandbox_hide` hides more folders.
  - Engines see only the GPU devices, with a private `/dev/shm`. `sandbox_dev all` restores the full `/dev`.
- **Old builds:** a build that a running server still uses is kept. This covers vLLM, whose Python lies outside the build.
- **Gateway:** an embedding server no longer receives chat or completion requests, and a reranker receives only reranking requests.
- **Start lock:** the start is re-planned under the lock every time, and it never stops a model you did not agree to.
- **vLLM:** the FlashInfer sampler is turned off when its kernels are missing and `nvcc` or `ninja` is absent. This fixes the `'ninja'` error.
- **llama.cpp:**
  - The CUDA build comes from the release's own file list (13.4 became 13.5). `llama_build` takes `cuda-12` or `cuda-13`.
  - `upgrade llama --latest` skips GitHub's `v1.0.0` label.
  - `Q4_K_M` also matches unsloth's `UD-Q4_K_M` in the memory check.
- **README:** install from a release tag through `raw.githubusercontent.com`.

## Fixed during the merge

- **`sandbox_hide` and `sandbox_dev` are now real settings.** Line B read them, but they were not known settings: the settings file reported "unknown setting … ignored", `config set` did not take them, and nothing checked their values. Now they are validated (`gpu|all`; absolute paths), shown by `config list`, and kept when you run `setup` again.
- **SkillSpector wording:** the settings file, help text and `config` comments now say "llmserver's pinned copy, else PATH", not "when on PATH".
- **Setup text:** the security step says the sandbox also hides other disks.

## Upgrading

- **From line A (2.8.5):** nothing changes in your settings. Run `llmserver install skillspector`, or let the first skill check install it.
- **From line B (the 2.8.3 or 2.8.4 of November):** you get start at boot, the ARTEX checks and the secure defaults.
  - The first run explains the new `sandbox on` and `security strict` defaults once, and shows how to keep the old behaviour.
  - Models you checked before need `llmserver trust approve MODEL` once.

## Tested

In a home from line B's 2.8.4, with the real runtime, llama.cpp and Qwen2.5-0.5B-Instruct (CPU):

- **SkillSpector:** `install skillspector` from the real GitHub. The archive host was blocked on the test network, so it used the git fallback, and the content hash matched. It reported `SkillSpector v2.13.7`.
- **Skill check:** `skills check hf-mem` ran SkillSpector, which said `SAFE`. `strict` refused the skill for other findings, as designed.
- **Settings:** `doctor`, `versions` and `config` showed SkillSpector and the sandbox settings with no "unknown setting" warning. Bad values for `sandbox_dev` and `sandbox_hide` were refused.
- **Sandboxed start:** at `strict`, after `trust approve`. Seen from inside the engine:
  - only the basic devices were present;
  - `/mnt` and `/srv` (set in `sandbox_hide`) were empty;
  - only `engines` and `python` of `~/.llmserver` were visible;
  - only its own processes were visible;
  - no Hugging Face token was in its environment.
- **Requests:** the model answered with the key; without the key it returned 401. The record had `BUILD=` and `BY=`.
- **Boot:** `boot stop`, then `boot start`; the model came back with the masks still applied.
- **Setup rerun:** it kept `SANDBOX_HIDE`, `SANDBOX_DEV`, `YARA_RULES` and the security settings. A fresh home's install plan lists SkillSpector.
- **Content checks:** run against the malicious-repository copies, with the same results as 2.8.5. The 2.8.4 unit tests (M-NEW-SOURCE, YARA) passed.
- **Lint:** shellcheck shows the same 3 notes, and pyflakes the same 2, as both parents.

Not tested here: GPUs (none on this machine). Line B's own tests covered NVIDIA GPUs in the sandbox, vLLM and the llama.cpp CUDA builds. A real systemd boot was not tested.
