# llmserver 2.8.6 — Operator manual

This manual uses ASD-STE100 Simplified Technical English. Instructions are short and in the active voice, and there is one action in each step.

---

## Contents

1. [Introduction](#1-introduction)
2. [Get started](#2-get-started)
3. [Operate llmserver](#3-operate-llmserver)
4. [Control the security of models and skills](#4-control-the-security-of-models-and-skills)
5. [Monitor and correct problems](#5-monitor-and-correct-problems)
6. [Reference data](#6-reference-data)
7. [Undo, restore and remove](#7-undo-restore-and-remove)

---

## 1. Introduction

### 1.1 What llmserver is

llmserver is one script for Linux. It operates large language models (LLMs) on your computer.

Each model gets its own network port and its own OpenAI-compatible endpoint: `http://HOST:PORT/v1`. Clients that use the OpenAI API can connect to the endpoint.

llmserver uses one of three engines to operate a model:

| Engine | Model source | Use it for |
|---|---|---|
| llama.cpp | GGUF repositories on Hugging Face | NVIDIA, AMD or CPU. It can put part of a model on the GPU and part on the CPU |
| vLLM | Hugging Face repositories (safetensors, AWQ, GPTQ, FP8) | The highest throughput. It can divide a model across GPUs. It keeps all of the model on the GPU |
| Ollama | The Ollama library, or GGUF repositories through `hf.co/...` | Simple model management. It divides a model between GPU and CPU automatically |

### 1.2 What llmserver does

Before llmserver starts a model, it does these steps:

1. It finds the GPUs and the memory of the computer.
2. It calculates the memory that the model needs.
3. It tells you if the model will operate well, operate slowly, or not operate.
4. It finds the best GPU for the model, next to the models that operate already.
5. If the GPUs are full, it tells you which old models must stop.
6. It does the security checks. It downloads only the files that the engine needs and does a check of each file (see [4](#4-control-the-security-of-models-and-skills)).
7. It starts the model, in a sandbox if bubblewrap is installed, and waits until the model is ready.
8. If the start fails, it starts again the models that it stopped.

### 1.3 Self-contained installation

llmserver keeps all its files in one folder: `~/.llmserver`. This folder is the "llmserver home". It contains:

- uv, a Python installer, and a private Python.
- The engines: llama.cpp, Ollama and vLLM.
- The settings file `llmserver.env`, and the menu, the API key and the tuning rules in `config/`.
- The logs in `logs/`, and the records of the running models in `state/`.
- The skills for AI agents in `skills/`, and the security records in `trust/`.

The home folder (mode 700) contains all llmserver files. Some commands also write outside the home, but only when you use them:

| Command | Writes |
|---|---|
| `skills add` | Links in `~/.agents/skills` and `~/.claude/skills` |
| `autostart on` | systemd user services in `~/.config/systemd/user`. `autostart on boot` also turns on linger for your account |
| `hf --link` | `~/.local/bin/hf` |
| `backup` | The backup file that you name |
| `models share on` | A marked block of two lines in `~/.profile` (and `~/.bash_profile`, `~/.bash_login` or `~/.zshenv`). `models share off` and `uninstall` remove it |

To remove llmserver, use [7.11](#711-uninstall-llmserver). To use a different folder, see [3.27](#327-move-the-llmserver-home).

The model files are not in the home. They stay in the shared caches (`~/.cache/huggingface/hub` and `~/.ollama/models`), so that other programs can use them. To keep the model files in the home, set `LLMSERVER_MODEL_STORE=private`. Other tools can then use them too, see [3.36](#336-keep-the-model-files-in-the-home-and-share-them-with-other-tools).

llmserver does not change your operating system:

- It does not use sudo.
- It does not install system packages.
- It does not use the system Python or your Python.
- It does not change `PATH`. It changes your login files only when you type `llmserver models share on`.
- It does not install system services.

From the operating system, llmserver needs only the GPU kernel driver. The Vulkan build of llama.cpp also needs the Vulkan driver of the graphics system.

### 1.4 Safety of downloads

- Each engine archive, uv and the helper packages of llmserver have a fixed version and a fixed SHA-256 checksum in the script.
- llmserver does a check of each file before it uses the file. If the checksum is not correct, llmserver deletes the file. It does not install it.
- llmserver uses HTTPS only.
- Python packages come from lock files that contain a checksum for each file. For vLLM, Open WebUI, SearXNG, Open Terminal and garak, llmserver makes the lock file from the package servers at the first installation (the main package has a fixed version). Later installations, rebuilds and bundles use the same lock file. A package that was changed on the server before the first installation is not found. `llmserver versions --sbom` lists each locked package, for a vulnerability scanner.
- llmserver records a checksum of each engine after installation. Then it can find changes to the engine later.
- If you set a different version of llama.cpp or Ollama (see [3.38](#338-choose-the-versions)), llmserver gets the SHA-256 checksums of that release from GitHub one time and keeps them in `pins.local`. It does not install a release that has no checksums.
- Before llmserver downloads a model, it reads the Hugging Face scan results of each file. It downloads only the files that the engine needs, at a fixed commit, and does a check of each file. See [4](#4-control-the-security-of-models-and-skills).
- The default settings are the safe settings: the engines operate only in a sandbox (`LLMSERVER_SANDBOX=on`), each model needs an approval (`LLMSERVER_SECURITY=strict`), each client needs the API key (`LLMSERVER_AUTH=key`), and the YARA rules in `/etc/llmserver/yara` examine the downloaded code (`LLMSERVER_YARA_RULES`). See [4.21](#421-the-default-security-settings).

### 1.5 Notices in this manual

> **CAUTION:** A caution tells you about a risk of damage to data, to models or to a service that operates.

> **NOTE:** A note gives you more information about a step.

### 1.6 Test status

The self-contained installation was tested on Linux x86-64 without a GPU:
- the runtime;
- llama.cpp (CPU and Vulkan builds) and Ollama;
- operation of real models;
- upgrade, rollback and uninstall.

The security checks were tested with real Hugging Face models and a real llama.cpp, and with a simulated Hugging Face for the refusals. The skills were tested with the real Hugging Face skills marketplace, and with a local copy for the refusals. The GitHub issue check was tested with a simulated GitHub only.

Export, import and signatures were tested between two separate homes. `install --from` was tested with the network blocked, for the runtime and llama.cpp. The vLLM part of a bundle was tested up to the package list: all 198 locked packages were found by checksum. The local scanners were tested with stand-in programs.

The sandbox was tested with a real llama.cpp: the engine could not read the home folder or write to the system or the model cache. `eval` was tested with a real llama.cpp model, the built-in probes and a real garak run.

The single-folder layout was tested with an upgrade from version 2.0.0 (with a running model, a skill and a real helper runtime), a moved home, and an uninstall with and without `--keep-config`.

The menu, settings, key and autostart commands were tested with a terminal (for the questions) and without one. `autostart` was tested with a simulated `systemctl` only. `chat` was tested with a real llama.cpp model, and with a simulated server for the errors. Open WebUI 0.12.3 was installed with `llmserver install webui` and tested in the sandbox: account creation, the model list through the gateway, and a chat with a real llama.cpp model. The gateway on the network was tested with and without the API key. Hybrid document search was tested with the real Open WebUI and the real fast reranker. The best reranker was tested with the real bge-reranker-v2-m3 file on a real llama.cpp (CPU): a question in English found the answer in a French passage first. SearXNG was installed from the real source (with git; the archive host was blocked on the test network) and answered real searches. Open WebUI got the search results; the test network could not resolve the result pages, so the reading of web pages was not tested. A local GGUF file was tested with a real llama.cpp that was unpacked into a folder of the user (`llama_source`), and the installation from a downloaded llama.cpp release file was tested with the real file.

The changes of 2.7.2 were tested with the real runtime, the real Hugging Face, a simulated llama.cpp, a simulated Open WebUI and a stand-in for bubblewrap (bubblewrap was not available on the test computer): the clean environment of the engines, the sandbox arguments, the start of a menu model by the gateway and its idle stop, the API key on the gateway, the first start of Open WebUI on `127.0.0.1`, a model file with a new time, quoted engine flags in the menu, `backup`, `restore` (also with a file that is not a backup), `models prune` with two simulated commits, and the selection of the vLLM files in subfolders. HTTPS for Open WebUI was not tested with the real Open WebUI.

The changes of 2.7.3 were tested in a test home: `models share on`, `off` and the status, a dry run, a second `on`, a login shell that got the variables, a `~/.bash_profile` that reads `~/.profile`, a variable that the user set before, a `~/.profile` that is a link, a block without its end line (llmserver kept it), `doctor`, and `uninstall --purge-models` with a file of another tool in `models/` (llmserver kept it).

The changes of 2.7.4 were tested with the real NVIDIA SkillSpector 2.12.0 and a local copy of the skills marketplace: a safe skill, a skill with warnings (`CAUTION`), and a malicious skill (`DO_NOT_INSTALL`, refused; installed only with `--accept-risk`), the `strict` level, a missing and a disabled SkillSpector, its own path, and stand-ins for an error, an incomplete analysis and a baseline. Cloud keys in the shell did not reach SkillSpector. The update diff was tested with and without a terminal. The LLM review was tested through the gateway with the API key, against a stand-in engine and against a real llama.cpp with Qwen2.5-1.5B-Instruct (Q4_K_M) on two CPU cores. With the real model, the review found a mismatch between the description and the instructions of a changed skill that the static checks did not find (`SAFE` became `CAUTION`). One answer took longer than the 900 seconds that the gateway waits, so the analysis was incomplete and llmserver asked. A review with a larger model on a GPU was not tested.

The quantization change of 2.7.5 was tested with the real Hugging Face: `model add` of `google/gemma-4-E4B-it-qat-q4_0-gguf` (only Q4_0) with llama.cpp, and of a Google QAT repository with Ollama (`hf.co/...`), added with `:Q4_0`; the same entry a second time (not added again); a repository with many quantizations and a wrong one (nothing added, the full name shown); and `trust check` without a quantization (refused, the full name shown).

The admin account question of 2.7.5 was tested with the real Open WebUI 0.12.3 in a terminal (a pseudo-terminal): a password that was too short, the account created before the start, a log-in with it, Open WebUI on `0.0.0.0` on the first start, `webui admin` when an account exists, and the skip (Enter), which kept the start on `127.0.0.1`.

The terminal of 2.8.0 was tested with the real Open WebUI 0.12.3 and the real Open Terminal 0.17.20, in a real bubblewrap sandbox: the installation (48 locked packages), the connection in Open WebUI for an administrator and for a normal user, commands through Open WebUI, the sandbox (the home folder and the data of Open WebUI not visible, the system read-only, only its own processes, the workspace kept after a restart), a change of the administrator kept after a restart, `webui_terminal off` (only the connection of llmserver removed), `host`, the refusal without the sandbox, `webui stop`, `ps`, `status`, `versions` and the SBOM. A real llama.cpp model (Qwen3-0.6B, CPU) got the tools of the terminal from Open WebUI. That small model did not call a tool, so a command that a model started was not tested.

The version settings of 2.8.1 were tested in a test home: `config set`, `get`, `list` and `unset` for each setting, the refusal of incorrect values, and the installation plan with the versions from the settings. The checksums of llama.cpp and Ollama releases were tested with a simulated GitHub: the files of the CUDA build and its `cudart` file, a second installation without a new request, a release without checksums (refused) and a release that does not exist (refused). `upgrade webui --latest` and `upgrade terminal --latest` were tested with the real PyPI. The lock file of Open WebUI 0.13.4 was made for Python 3.12 with CPU PyTorch (242 packages). A real download from GitHub and a start of Open WebUI 0.13.x with the settings of llmserver were not tested.

The changes of 2.8.2 were tested with the real runtime and the real PyPI: `versions --latest` (text and JSON) found the newest vLLM, Open WebUI and Open Terminal, and showed `?` with the reason for the GitHub components, because the GitHub API was not available on the test network. The GitHub part was tested with a simulated GitHub: a newer llama.cpp release, an Ollama release without checksums, an engine from `PATH`, an Open WebUI that is not the version in its setting, and a computer without a GPU for vLLM. `upgrade --latest -n` was tested with the real PyPI and a simulated GitHub: it showed the new versions in the plan, did not install the runtime and did not write `pins.local`.

The start at boot of 2.8.3 was tested with the real runtime, a real llama.cpp and a real model (Qwen2.5-0.5B-Instruct, Q4_K_M, on the CPU): the boot set after a start and a stop of a model and of the gateway, a model that a service started (not in the set), a simulated power failure (`kill -9` of the model and the gateway), then `boot start` without a terminal (the model and the gateway started, and the model answered; a model that does not exist was refused and written to `boot.log`), `boot stop` (all stopped, the boot set kept), and `boot stop` during an uninstall (no action). `autostart on|off boot` was tested with simulated `systemctl` and `loginctl` (linger refused and permitted), and both unit files passed `systemd-analyze verify`. A real boot with systemd was not tested.

The security checks of 2.8.4 were tested with repositories made like the malicious repositories of the ARTEX campaign that JFrog reported in November 2026: code that reads `/proc/1/environ`, holds a Hugging Face token in base64 and sends data to the Hub; a chat template that tries to leave the template sandbox; a repository without weights; a `config.json` that is not valid JSON; and a tokenizer that loads code through `auto_map`. llmserver refused each one with the correct rule, and `--accept-risk` and `trust approve --remote-code` did not get past `M-CODE-EXFIL`. To find false alarms, the checks read the code of 11 known repositories with their own code and the chat templates of 16 known chat models and 9 GGUF repositories: no refusal (`M-CODE-EXFIL`, `M-TEMPLATE`, `M-CONFIG-INVALID`) came from them. A real llama.cpp model was downloaded, checked and started in the sandbox with YARA rules. In the engine process, the tokens and passwords from `llmserver.env` were not present, with and without the sandbox, and in the sandbox the settings, the records and the Hugging Face token file were not visible. Remote code in vLLM without the sandbox was tested with a simulated start only, because vLLM needs a GPU.

The default settings of 2.8.5 were tested with the real runtime, a real llama.cpp and a real model (Qwen2.5-0.5B-Instruct, Q2_K, on the CPU): a new home without a settings file (`config list` and `doctor` showed `on`, `strict`, `key` and the YARA folder), a home from 2.8.4 without `SANDBOX` and `SECURITY` in the settings file (the notice showed one time; the model checked before was refused until `trust approve`, then started in the sandbox; a request on `127.0.0.1` without the key got 401, and with the key 200), and a computer without bubblewrap (the start, `doctor` and the setup showed the install command). The YARA folder was tested empty, with a rule, writable by other users (`doctor` warned), with `off` and with a path that does not exist (refused). A second setup kept `security standard`, `trust_signers` and `yara_rules` from `config set`.

Two other releases, also numbered 2.8.3 and 2.8.4 (24 and 25 November 2026, from the same 2.8.2), are part of 2.8.6. In the next paragraphs, 2.8.3 and 2.8.4 mean those two releases. Their changes were tested on Ubuntu 26.04 (bash 5.3, Python 3.14, bubblewrap, two NVIDIA GPUs), each time with the functions taken from the script itself, and the 2.8.2 script for comparison:

- The gateway ran against three simulated servers: a chat model, an embedding server and a reranker. 2.8.3 passed 9 of 9 checks. 2.8.2 failed 3: it sent chat and completion requests to the embedding server, and a request without a model name failed.
- Old builds: 2.8.2 deleted a build that a running process used through a library or its command line, as in the reported problem. 2.8.3 kept it, also through `BUILD=` in a live record, and still removed a build that nothing used.
- The sandbox: `/mnt` and `LLMSERVER_SANDBOX_HIDE` folders were hidden; a folder bound again after the mask was visible; disks and input devices were not visible; `/dev/shm` was private; both GPUs were visible (`nvidia-smi` in the sandbox); `LLMSERVER_SANDBOX_DEV=all` restored all of `/dev`.
- The plan under the start lock was tested with simulated plans: no change, a port taken meanwhile, an eviction that was not approved (refused), an approved eviction, `evict lru`, `--offload` and a full `MAX_MODELS`.
- The SearXNG content hash is the same as in 2.8.2. The SkillSpector archive from GitHub matches the pinned content hash, and the folder check of the installer accepts its layout.
- `install skillspector --yes` was run in a new test home with the real GitHub and PyPI: it installed the runtime and SkillSpector 2.13.7 (232 MB, 75 packages in the lock file, with hashes). `--version`, `versions` and `doctor` showed it, and a second `install` changed nothing. With the options that llmserver uses (`--no-llm`), it rated a harmless test skill `SAFE` and a skill with a download-and-run command, a read of `~/.ssh` and an injected instruction `DO_NOT_INSTALL` (score 71, 4 findings).

- `skills check` with the real Hugging Face skills marketplace and the installed SkillSpector: `hf-mem` passed (`SAFE`), and `huggingface-gradio` was refused (an open security issue, `CAUTION`, 75% coverage). The LLM review ran on Qwen3-0.6B (llama.cpp, CPU, in the sandbox) through the gateway: 10 requests, no error. A model this small gives poor reviews (it rated `hf-mem` `DO_NOT_INSTALL`); use a capable model for `skills_review`.
- vLLM 0.32.0 served Qwen3-0.6B on an RTX A4000 in the sandbox with only the GPU devices, and answered correctly. Its processes have no program inside the build (the venv's Python is a link to uv's Python), as in the reported problem, but `/proc/PID/maps` shows the build. Two upgrades while it ran kept its build ("kept the old vllm build 0.32.0-cuda: a running server still uses it") and it kept answering; after the stop, the next upgrade removed it.
- ShellCheck 0.11.0 found no errors or warnings, and the same 3 style notes as in 2.8.2.

- vLLM without FlashInfer's kernels: when its precompiled FlashInfer kernels did not install (`KERNELS=none` in the build) and `nvcc` or `ninja` is missing, vLLM 0.32.0 did not start in 2.8.2, with or without the sandbox (`FileNotFoundError: 'ninja'` in its sampler warm-up). This was reproduced on the test computer. 2.8.3 then starts vLLM with `VLLM_USE_FLASHINFER_SAMPLER=0` and says so; vLLM started and answered correctly. A `VLLM_USE_FLASHINFER_SAMPLER` that you set yourself is used as it is. A build with the kernels is not changed.

These were not tested: WSL2 (`/dev/dxg`, `/mnt/c`) and AMD GPUs.

The changes of that 2.8.4 were tested on the same computer, with the real GitHub and Hugging Face:

- llama.cpp now ships CUDA 13.5 and 12.8 builds, not 13.4. 2.8.3 refused `LLMSERVER_LLAMA_VERSION=b12728` ("no SHA-256 digest for ...cuda-13.4..."). 2.8.4 takes the CUDA build from the release's own file list: b12728 installed as its `cuda-13.5` build and ran. The built-in pin b11798 still uses its `cuda-13.4` build. `LLMSERVER_LLAMA_BUILD` takes `cuda-12` or `cuda-13`; the old values `cuda-12.8` and `cuda-13.4` still work and mean the newest build of that CUDA version.
- GitHub's "latest" label for llama.cpp sits on `v1.0.0`, a release with only a text file, and its builds are marked as pre-releases. 2.8.3 refused `upgrade llama --latest`. 2.8.4 takes the newest `bNNNNN` release with checksums: `versions --latest` showed b12728, and `upgrade llama --latest` installed it.
- A GGUF quant such as `Q4_K_M` also matches unsloth's `UD-Q4_K_M` in the memory check, as it already did in the download. 2.8.3 skipped the memory check for `unsloth/Inkling-2-Mini-GGUF`; 2.8.4 estimated 18.3 GB at 16384 tokens over the two GPUs (27.9 GB).

2.8.6 joins the two lines of releases after 2.8.2. It was tested with the real runtime, a real llama.cpp and a real model (Qwen2.5-0.5B-Instruct, Q2_K, on the CPU), in a home from 2.8.4 of the other line: `install skillspector` from the real GitHub (through the git fallback, because the archive host was blocked on the test network; the content hash matched), `skills check hf-mem` with that SkillSpector (`SAFE`; refused at the `strict` level because of other findings), `doctor`, `versions` and `config` with `sandbox_hide` and `sandbox_dev` (no warning about an unknown setting; incorrect values refused), a start at the `strict` level after `trust approve` in the sandbox (inside the engine: only basic devices, `/mnt` and the `LLMSERVER_SANDBOX_HIDE` folder empty, only `engines` and `python` of the llmserver home, no Hugging Face token; the record has `BUILD=`; 401 without the key), `boot stop` and `boot start`, a second `setup` (it kept `SANDBOX_HIDE`, `SANDBOX_DEV`, `YARA_RULES` and the security settings), and the content checks against the copies of the malicious repositories (the same results as 2.8.5). ShellCheck shows the same 3 style notes as before.

The vLLM installation method was tested on a small package only. GPU operation was tested with simulated GPUs, and vLLM on one real NVIDIA GPU (in the 2.8.3 of 24 November). Before your first real start, use `llmserver check`, `llmserver capacity` and `--dry-run`.

---

## 2. Get started

### 2.1 Make sure that the computer is applicable

Make sure that the computer agrees with these requirements:

| Item | Requirement |
|---|---|
| Operating system | Linux, x86-64 or ARM64. WSL2 and containers are also applicable. Other systems are not applicable |
| Shell | bash 4.4 or newer |
| Programs | curl, tar, gzip, GNU coreutils, findutils, grep, sed and awk |
| Sandbox | `bubblewrap` (`bwrap`). The default settings need it: without it, no engine starts (see [4.17](#417-isolate-the-engines)) |
| Recommended programs | `yara`, `ss` or `lsof`, `flock`, `setsid`, `timeout`. `numactl` or `taskset` for NUMA computers. `pgrep` for `doctor` |
| C library | glibc 2.35 or newer. glibc 2.39 or newer for the CUDA builds of llama.cpp and for vLLM on AMD |
| GPU driver | NVIDIA: the NVIDIA driver with `nvidia-smi`. AMD: the `amdgpu` kernel driver. vLLM and Ollama on AMD also need `amdkfd` |
| Disk | About 200 MB for the runtime, 25 to 800 MB for llama.cpp, 1.5 to 2.6 GB for Ollama, 10.5 to 14 GB for vLLM (NVIDIA includes 1.5 GB of FlashInfer kernels). Add the size of each model plus 10% |
| Network | HTTPS access to `github.com`, `pypi.org`, `files.pythonhosted.org`, `download.pytorch.org`, `wheels.vllm.ai`, `huggingface.co` and `registry.ollama.ai`. You can use mirrors (see [3.21](#321-install-through-a-firewall-or-a-mirror)) |

> **NOTE:** You do not need Python on the computer. llmserver installs its own Python.

### 2.2 Install the script

1. Do a check of the script against the `SHA256SUMS` file of the release:

   ```bash
   sha256sum -c --ignore-missing SHA256SUMS
   ```

   Result: The command shows `llmserver: OK`. If it shows `FAILED`, do not use the script.

   > **NOTE:** `llmserver doctor` shows the SHA-256 of the script that operates. You can compare it with the release at any time.

2. Make the script executable:

   ```bash
   chmod +x llmserver
   ```

3. Move the script to a folder in your `PATH`:

   ```bash
   mkdir -p ~/.local/bin && mv llmserver ~/.local/bin/
   ```

4. Do a check of the version:

   ```bash
   llmserver --version
   ```

   Result: The command shows `llmserver 2.8.6`.

### 2.3 Do the setup

1. Start the setup:

   ```bash
   llmserver setup
   ```

   Result: The setup shows the GPUs and the memory that it found.

2. Answer each question. Push Enter to accept the value in brackets.

   | Question | What to type |
   |---|---|
   | Engines to enable | The numbers of the engines, for example `1,3`. The setup selects the applicable engines for you |
   | Default engine | The engine for Hugging Face repositories that more than one engine can operate |
   | Ollama mode | Only if Ollama operates already on port 11434. Type `1` to use it, or `2` for separate Ollama servers |
   | Network | `1` for this computer only. `2` for other computers and containers. `3` for one address |
   | First port | The first network port. Each model gets the next free port |
   | Authentication | Only for network access. Type `1` for an API key |
   | Context | The context size of each model in tokens. The default is 32768 |
   | Most models at once | `0` for as many models as the GPUs can hold. `1` for one model at a time |
   | Eviction | What to do when a new model does not fit. See [3.8](#38-decide-what-to-do-when-the-gpus-are-full) |
   | Sandbox | Only if bubblewrap does not operate. Type `1` to keep the sandbox (no engine starts until it operates), or `2` to operate without it (`sandbox off`, `security standard`) |
   | Model | One model name on each line. Push Enter on an empty line to continue |

3. Read the installation plan. The plan shows each component and its size.

4. Type `y` to install.

   Result: llmserver installs the components into the llmserver home. The setup writes the settings file `~/.llmserver/llmserver.env` and the menu `~/.llmserver/config/models`.

> **NOTE:** Before the installation plan, the setup shows the security settings: `sandbox`, `security`, `auth` and the YARA rules. See [4.21](#421-the-default-security-settings).

> **NOTE:** You can do the setup again at any time. The setup does not delete your menu. It keeps your engine variables, your security settings and the paths that you set (for example `LLMSERVER_YARA_RULES`) in `~/.llmserver/llmserver.env`.

> **NOTE:** At the end, the setup asks if it must install Open WebUI, a web chat for people on your network, who can use it, and if it must also search the web. See [3.30](#330-give-people-on-the-network-a-web-chat-open-webui). Open WebUI comes with a terminal for the models (see [3.37](#337-let-the-models-use-a-terminal-open-terminal)).

### 2.4 Start your first model

1. Do a check of the model before you download it:

   ```bash
   llmserver check llama:ORG/REPO-GGUF:QUANT
   ```

   Result: The command shows a verdict (see [6.6](#66-verdicts)).

2. Approve the model:

   ```bash
   llmserver trust approve llama:ORG/REPO-GGUF:QUANT
   ```

   Result: llmserver does the security checks, downloads the model, shows the findings and writes an approved record. The `strict` level (the default) needs this approval one time for each commit.

3. Start the model:

   ```bash
   llmserver llama:ORG/REPO-GGUF:QUANT
   ```

   Result: llmserver starts the model in the sandbox and shows `ready` with the address.

4. Make sure that the model operates:

   ```bash
   llmserver ps
   ```

   Result: The model shows with its port and the state `listening`.

### 2.5 Connect a client

1. Load the address and the key into your shell:

   ```bash
   eval "$(llmserver env 1)"
   ```

2. Send a request:

   ```bash
   curl -s "$OPENAI_BASE_URL/chat/completions" \
     -H "Authorization: Bearer $OPENAI_API_KEY" -H 'Content-Type: application/json' \
     -d '{"model":"'"$LLMSERVER_MODEL"'","messages":[{"role":"user","content":"hello"}]}'
   ```

   Result: The model sends a reply.

### 2.6 Chat with the model

1. Start a chat:

   ```bash
   llmserver chat
   ```

   Result: llmserver connects to the model that operates. If no model operates, it shows the menu and asks which model to start.

2. Type a message and push Enter. The answer shows while the model makes it. After each answer, llmserver shows the number of tokens, the speed and the time to the first token. For a reasoning model, these include the thinking tokens.

3. Type `/exit` (or push Ctrl-D) to stop the chat.

See [3.28](#328-chat-with-a-model) for more.

### 2.7 Stop the model

1. Stop the model:

   ```bash
   llmserver stop 1
   ```

   Result: The command shows `stopped 1 model(s)`.

---

## 3. Operate llmserver

### 3.1 Examine the computer and the models

1. Show the hardware, the engines and a verdict for each menu entry:

   ```bash
   llmserver check
   ```

2. Show the details for one model:

   ```bash
   llmserver check MODEL
   ```

   Result: The command shows:
   - the verdict and the memory that the model needs;
   - the context;
   - an estimate of the speed (after [3.13](#313-measure-the-speed));
   - recommendations, for example a smaller quantization.

3. Show the verdict at a different context size:

   ```bash
   llmserver check MODEL --ctx 65536
   ```

> **NOTE:** The `check` command does not download the model. It reads the size from the registry.

### 3.2 Install the engines

1. Show the installation plan:

   ```bash
   llmserver install all -n
   ```

2. Install the engines that you need:

   ```bash
   llmserver install llama ollama
   ```

3. Type `y` to install.

4. Do a check of the installation:

   ```bash
   llmserver versions
   ```

   Result: Each component shows with its version and its build.

> **NOTE:** llmserver selects the build for your GPUs (see [6.8](#68-engine-builds)). To select a different llama.cpp build, set `LLMSERVER_LLAMA_BUILD` in `~/.llmserver/llmserver.env`.

> **NOTE:** If you start a model and its engine is not installed, llmserver asks you to install it.

> **NOTE:** llmserver installs the versions that it specifies. To install a different version, see [3.38](#338-choose-the-versions).

### 3.3 Add, remove and change the models in the menu

1. Add a model:

   ```bash
   llmserver model add vllm:Qwen/Qwen3-8B
   ```

   Result: llmserver makes sure that the model exists on Hugging Face. Then it adds the model to the menu. If the name is not correct, llmserver adds nothing and shows similar names ("did you mean ...?").

   A GGUF name without a quantization means Q4_K_M. If the repository has no Q4_K_M file but has only one quantization (for example the Q4_0 files of Google's QAT models), `model add` adds the entry with that quantization and tells you. If the repository has more than one, llmserver adds nothing and shows the full name to use.

2. To add engine flags to the entry, put them after `--`:

   ```bash
   llmserver model add llama:ORG/REPO-GGUF:QUANT -- -c 65536 --parallel 2
   ```

3. Show the menu:

   ```bash
   llmserver model list
   ```

4. Remove an entry:

   ```bash
   llmserver model rm
   ```

   Result: llmserver shows the numbered menu and asks which entries to remove. Type one or more numbers (for example `2 4`, or `2-4`), then Enter. Push Enter without a number to remove nothing.

   You can also give the entries directly: `llmserver model rm 4` or `llmserver model rm vllm:Qwen/Qwen3-8B`.

5. To also delete the files that llmserver downloaded for the entry, add `--purge`:

   ```bash
   llmserver model rm 4 --purge
   ```

   Result: llmserver asks before it deletes the files. It deletes only files that it downloaded and that no other menu entry uses. It also deletes the check records of the model. It does not delete a model that operates; stop it first.

6. To delete the downloaded files of a model later, use `llmserver model purge MODEL`.

7. To change the menu in a text editor, type `llmserver model edit`.

   Result: The menu opens in your editor (`$VISUAL` or `$EDITOR`; else `nano` or `vi`). When you close the editor, llmserver shows each line that is not correct.

The menu is the file `~/.llmserver/config/models`. Each line is one model, with optional words after the model:

```
llama:ORG/REPO-GGUF:QUANT
llama:ORG/OTHER-GGUF:QUANT   -c 65536 --parallel 2
vllm:ORG/REPO                port=9000
ollama:NAME:TAG              OLLAMA_NUM_PARALLEL=2
```

> **NOTE:** These words after a model are for llmserver, not for the engine: `port=N`, `draft=MODEL` and `draft-n=N`.

> **NOTE:** To give a flag value that has spaces, put it in single or double quotes, for example `--chat-template-kwargs '{"enable_thinking": false}'`. `model add` writes the quotes for you. Other escapes (`\`) are not supported.

> **NOTE:** When you start a model by its name, llmserver adds it to the menu.

> **NOTE:** A name has the form `[engine:]owner/model`, for example `Qwen/Qwen3-8B` or `vllm:Qwen/Qwen3-8B`. If you do not write an engine, llmserver selects one. A colon without an engine (`:Qwen/Qwen3-8B`) is the same as no engine.

### 3.4 Start a model

1. Start a model by its menu number or its name:

   ```bash
   llmserver 2
   ```

2. Use these options if necessary:

   | Option | Result |
   |---|---|
   | `--port N` | Uses port N |
   | `--ctx N` | Uses a context of N tokens |
   | `--ctx fit` | Uses the largest context that fits in the free GPU memory |
   | `--foreground` | Shows the output of the server. Ctrl-C stops the model |
   | `-n` | Shows what llmserver will do. It changes nothing |
   | `-- FLAGS` | Sends the flags after `--` to the engine |

3. To start a model again with new settings, use `--restart`:

   ```bash
   llmserver 2 --restart --ctx 65536
   ```

   Result: The model starts again on the same port.

> **NOTE:** A model keeps the same port each time that it starts.

### 3.5 Start more than one model

1. Start the first model:

   ```bash
   llmserver 1
   ```

2. Start the second model:

   ```bash
   llmserver 2
   ```

   Result: The second model gets the next free port. llmserver puts it on the GPU that has space for it.

3. Show all models:

   ```bash
   llmserver ps
   ```

### 3.6 Monitor the GPUs and the models

1. Show the memory of each GPU and the models that use it:

   ```bash
   llmserver capacity
   ```

   Result: The command shows:
   - each GPU, its free memory, and the models and other programs on it;
   - each menu entry: "fits now", "fits after stopping" other models, or "never fits";
   - the number of menu models that can operate at the same time.

2. Show the output of one model:

   ```bash
   llmserver logs 2
   ```

3. Show the activity of llmserver:

   ```bash
   llmserver log
   ```

4. Show only the warnings and the errors:

   ```bash
   llmserver log --errors
   ```

### 3.7 Connect clients to a model

1. Show the variables for a model:

   ```bash
   llmserver env 2
   ```

2. Copy the variables into the configuration of the client.

> **NOTE:** If more than one model operates and you do not give a model, `env` shows the address of each model.

### 3.8 Decide what to do when the GPUs are full

1. Set `evict` to one of the values in the table, for example:

   ```bash
   llmserver config set evict lru
   ```

   | Value | In a terminal | Without a terminal |
   |---|---|---|
   | `ask` (default) | llmserver shows the models that must stop and asks you | llmserver stops nothing and refuses the start |
   | `lru` | llmserver stops the least recently used models | The same |
   | `never` | llmserver refuses the start | The same |

2. To override the setting for one start, use one of these options:

   | Option | Result |
   |---|---|
   | `--evict` | Stops the least recently used models without a question |
   | `--offload` | Starts the model partially on the CPU. It stops no other model |

> **CAUTION:** When llmserver stops a model, clients of that model lose their connection. Pin the models that must not stop (see [3.9](#39-protect-a-model-from-a-stop)).

### 3.9 Protect a model from a stop

1. Pin the model:

   ```bash
   llmserver pin 1
   ```

   Result: llmserver does not stop this model to make space for other models.

> **NOTE:** You can stop a pinned model with `llmserver stop`. To remove the pin, see [7.2](#72-remove-a-pin).

### 3.10 Operate one model at a time

1. Set these values:

   ```bash
   llmserver config set max_models 1
   llmserver config set evict lru
   ```

   Result: When you start a model, llmserver stops the model that operates.

### 3.11 Select the GPUs for llmserver

1. Show the GPU numbers:

   ```bash
   llmserver check
   ```

2. Set the GPU numbers, for example:

   ```bash
   llmserver config set gpus 0,2
   ```

> **NOTE:** llmserver also obeys `CUDA_VISIBLE_DEVICES`, `ROCR_VISIBLE_DEVICES` and `HIP_VISIBLE_DEVICES` from its environment. It uses only the GPUs that these variables permit.

### 3.12 Change the settings

1. Show the settings and where each value comes from:

   ```bash
   llmserver config
   ```

2. Change a setting. You can write the name without `LLMSERVER_` and in lowercase:

   ```bash
   llmserver config set port 9000
   ```

   Result: llmserver does a check of the value before it saves it. If the value is not correct, llmserver saves nothing and tells you why. If the name is not correct, llmserver shows the nearest name.

3. Set an engine variable in capitals, for example a variable for the GPU:

   ```bash
   llmserver config set OMP_NUM_THREADS 8
   ```

   Result: llmserver gives the variable to every engine that it starts. `llmserver config` shows only the start of a token, key, secret or password.

   > **NOTE:** llmserver uses a token for gated models (`llmserver config set HF_TOKEN hf_...`) for its own downloads. It does not give a token, a key or a password from `llmserver.env` to an engine (see [4.17](#417-isolate-the-engines)).

4. To go back to the default value, remove the setting:

   ```bash
   llmserver config unset port
   ```

5. To change many settings, open the file in your editor:

   ```bash
   llmserver config edit
   ```

   Result: When you close the editor, llmserver does a check of the settings and shows each problem.

> **NOTE:** If a setting is not correct, the other commands stop with an error. `llmserver config set`, `unset` and `edit` still operate, so that you can correct the setting.

> **NOTE:** llmserver reads the settings in this sequence. A later source overrides an earlier source:
> 1. `/etc/llmserver_env`;
> 2. `~/.llmserver/llmserver.env`;
> 3. variables in your environment;
> 4. command options.
>
> If a variable in your environment overrides the file, `llmserver config set` tells you.

> **NOTE:** llmserver uses `/etc/llmserver_env` only if root (or you) owns it and other users cannot change it or its folder. Else llmserver ignores the file and `llmserver config list` shows a warning. This file can name programs, so a file that other users can change is not safe.

> **NOTE:** The settings file has mode 600 (only you can read it). `LLMSERVER_HOME` cannot be in this file, because the file is in the home (see [3.27](#327-move-the-llmserver-home)).

### 3.13 Measure the speed

1. Start a model that fits fully on the GPU.

2. Measure the model:

   ```bash
   llmserver bench 1
   ```

   Result: llmserver measures a short prompt and a long prompt (each several times, after a warm-up), and then asks one real question. It shows these values:

   | Value | Meaning |
   |---|---|
   | TTFT | Time to the first token. Most of it is the prefill: the model reads the prompt |
   | prompt speed | Prompt tokens per second during the prefill (long prompt only) |
   | tokens generated, generation time | The decode: the model writes exactly 128 tokens (`--gen N` changes this) |
   | decode speed | Generated tokens per second, after the first token |
   | TPOT | Time per output token after the first one: the same as the decode speed, in milliseconds |
   | ITL p50, p90, p99 | The gaps between tokens as they arrive: typical (p50), and the slowest 10% and 1%. A large p99 shows stutter |
   | E2E latency | From the request to the last token |

   For the real question, llmserver shows the thinking (tokens and time), the time to the first answer token, the answer (tokens and time) and the E2E latency. A model that does not think answers directly.

   llmserver keeps the result.

   Add `--json` to get all values for a program. Add `--reasoning low` (or `medium`, `high`, `none`) to measure the real question at that reasoning level.

3. Compare the results:

   ```bash
   llmserver bench --history
   ```

> **NOTE:** After one measurement, `check` and `list` show an estimate of the speed for other models.

> **NOTE:** The short and long measurements use a fixed number of tokens, so they compare well between runs and models. Only the real question shows how much a model thinks. For a reasoning model, thinking tokens in the fixed measurements are counted as generated tokens. If the server has no plain completion endpoint, llmserver measures through the chat endpoint.

> **NOTE:** The long prompt must fit in the context of the server. With `--ctx auto`, llmserver asks the server for its context and makes the prompt shorter if necessary.

> **NOTE:** If Ollama keeps part of the model in system RAM (because the GPUs are full), `bench` tells you, and `llmserver ps` shows `N%-on-cpu`. Generation is then much slower than the GPUs permit. Stop the other models and start the model again to measure it on the GPUs only.

### 3.14 Use speculative decoding

1. Start a model with a small draft model of the same family:

   ```bash
   llmserver llama:ORG/REPO-GGUF:QUANT --draft llama:ORG/SMALL-GGUF:QUANT
   ```

2. For vLLM, you can use prompt lookup instead of a draft model:

   ```bash
   llmserver vllm:ORG/REPO --draft ngram
   ```

3. Measure the speed with the draft and without the draft (`--no-draft`). Compare the results.

> **NOTE:** Ollama does not support speculative decoding.

### 3.15 Download a model before you need it

1. Download the model:

   ```bash
   llmserver download MODEL
   ```

   Result: llmserver does the security checks, downloads the model and does a check of each file. The models that operate do not stop.

### 3.16 Make the models available on the network

1. Set the address:

   ```bash
   llmserver config set host 0.0.0.0
   ```

2. Start the model again with `--restart`.

3. Give the API key to the clients. `llmserver env MODEL` shows it as `OPENAI_API_KEY`. `llmserver key show` shows where it is.

4. Open the ports in the firewall.

5. To make a new client key (for example, if the key was disclosed), type `llmserver key new`, and give the new key to the clients. The gateway uses it at once. Since 2.8.7 each model also has its own engine key, made fresh at each start, so the models need no restart. llmserver shows the models started by an older version that still use the old key.

> **NOTE:** Ollama cannot check an API key itself. Since 2.8.7, llmserver runs each Ollama server behind its own front, which checks the model's engine key and refuses model management (`pull`, `push`, `create`, `copy`, `delete`, blobs). So an Ollama model on the network needs a key like any other model. An attached Ollama daemon (`ollama_attach`) is not behind a front.

> **CAUTION:** The API key does not encrypt the traffic. On a network that is not trusted, use a TLS proxy.

> **CAUTION:** With `LLMSERVER_AUTH=key` (the default), each client needs the key, also on this computer. With `LLMSERVER_AUTH=auto`, a model on `127.0.0.1` does not need the key, and other users who can log in to this computer can then use your models. `llmserver doctor` tells you when other accounts can log in. Since 2.8.7 this covers Ollama too, through its front.

### 3.17 Operate llmserver in a container

1. Give the container access to the GPUs. For NVIDIA, use the NVIDIA container toolkit. For AMD, pass `/dev/kfd` and `/dev/dri`.

2. Mount `/sys` into the container. Read-only access is sufficient.

3. Start the container, for example:

   ```bash
   docker run --gpus all --device /dev/kfd --device /dev/dri -v /sys:/sys:ro ...
   ```

4. Do a check of the limits:

   ```bash
   llmserver check
   ```

   Result: The `Limits` line shows the memory limit, the CPU limit and the GPU masks of the container.

> **NOTE:** llmserver uses the memory limit of the cgroup, not the memory of the host. It does not use a GPU that the container cannot open.

### 3.18 Use an engine that you installed

1. Tell llmserver where the engine is. Use one of these values:

   | Value | Engine that llmserver uses |
   |---|---|
   | `system` | The program in your `PATH` (`llama-server` or `llama`, `vllm`, `ollama`) |
   | A folder, for example `/opt/llama.cpp/build/bin` | The program in that folder. llmserver also looks in `bin/` and `build/bin/` |
   | A program, for example `/opt/llama.cpp/build/bin/llama-server` | That program |

   For example:

   ```bash
   llmserver config set llama_source /opt/llama.cpp/build/bin
   ```

   Result: llmserver does a check that the path exists. `llmserver versions` shows the program that llmserver uses.

2. To go back to the copy of llmserver, type `llmserver config set llama_source managed`.

> **NOTE:** llmserver does not change or delete an engine that you installed. In the sandbox, the engine sees its folder read-only.

> **NOTE:** You can also use `ollama_source` and `vllm_source` (for vLLM, the folder of its Python environment).

### 3.19 Install an engine from a file that you downloaded

If you downloaded the llama.cpp or Ollama release file yourself (for example, on a computer with a slow or limited network):

1. Install from the file:

   ```bash
   llmserver install llama --from ~/Downloads/llama-b11798-bin-ubuntu-x64.tar.gz
   ```

   Result: llmserver compares the SHA-256 of the file with the value that it specifies for this release. If they are the same, llmserver installs the file as its own copy. Upgrade, rollback and `doctor` operate as usual.

2. If llmserver refuses the file because it is a different release, unpack the file and use it as your own engine (see [3.18](#318-use-an-engine-that-you-installed)).

> **NOTE:** The file name tells llmserver which build it is (for example CPU, Vulkan or CUDA). For a CUDA build, put the `cudart-...` file in the same folder; else llmserver downloads it. For Ollama with AMD GPUs, put both `ollama-linux-amd64.tar.zst` and `ollama-linux-amd64-rocm.tar.zst` in the same folder and give the first one.

> **NOTE:** The runtime (uv, Python and the helper packages) still comes from the network. For a computer without a network, use a bundle (see [4.13](#413-install-the-engines-without-a-network)).

### 3.20 Update the engines

1. Install the versions in the version settings (see [3.38](#338-choose-the-versions)), or the versions that this llmserver release specifies:

   ```bash
   llmserver upgrade
   ```

   Result: llmserver updates the runtime and each component that is installed: the engines in the llmserver home, Open WebUI, SearXNG and Open Terminal. It does not install a component that is not installed. It deletes the older version of Open WebUI, SearXNG and Open Terminal when they do not operate.

2. To see which components have a newer release, before you change anything:

   ```bash
   llmserver versions --latest
   ```

   Result: llmserver asks GitHub and PyPI and shows a table. It changes nothing.

   | Column | Contents |
   |---|---|
   | `INSTALLED` | The installed version. `system` is an engine that you installed (see [3.18](#318-use-an-engine-that-you-installed)). `-` is not installed |
   | `UPGRADE` | The version that `llmserver upgrade` installs |
   | `FROM` | The source of that version: `built in`, `pins.local` or a version setting (see [3.38](#338-choose-the-versions)) |
   | `LATEST` | The newest release. `?` if llmserver cannot ask the server; the note tells you why |
   | `NOTE` | What to do, for example `newer: 'llmserver upgrade llama --latest'`, or why `upgrade --latest` would refuse the newest release |

   Add `--json` to get the same data for a program.

3. To install the newest version of an engine, use `--latest`:

   ```bash
   llmserver upgrade llama --latest
   ```

   Result: llmserver installs the newest release only if the release publishes a SHA-256 checksum for each file.

4. Do a check of the versions:

   ```bash
   llmserver versions
   ```

> **NOTE:** Models that operate keep the old engine until you start them again.

> **NOTE:** `llmserver upgrade --latest -n` shows the plan with the newest versions. It does not install anything, and it does not change `pins.local`. It needs the runtime of llmserver to ask GitHub and PyPI.

> **NOTE:** `--latest` applies to uv, llama.cpp, Ollama, vLLM, Open WebUI and Open Terminal. For vLLM, Open WebUI and Open Terminal, llmserver gets the newest version from PyPI. SearXNG stays at the commit that the script specifies.

> **NOTE:** If a component has a version setting, `--latest` does not change it and tells you. To follow `--latest`, remove the setting, for example `llmserver config unset webui_version`.

> **CAUTION:** A newer Open WebUI was not tested with this llmserver, and it changes its database at the first start. You cannot undo this change. Make a backup before you upgrade it (see [3.35](#335-back-up-and-restore-the-settings-and-the-data)).

> **NOTE:** To go back to the old engine, see [7.4](#74-go-back-to-the-previous-engine-build).

### 3.21 Install through a firewall or a mirror

1. Set the mirrors that you need with `llmserver config set NAME VALUE`, for example `llmserver config set UV_INDEX_URL https://mirror.example/simple`:

   | Setting | Use |
   |---|---|
   | `LLMSERVER_GITHUB` | A mirror for GitHub release files |
   | `UV_INDEX_URL` | A mirror for Python packages |
   | `UV_PYTHON_INSTALL_MIRROR` | A mirror for Python builds |
   | `HTTPS_PROXY`, `SSL_CERT_FILE` | A proxy and its certificate |
   | `UV_TORCH_BACKEND` | The PyTorch build for vLLM, for example `cu130` |

> **NOTE:** llmserver does a check of each file against its checksum. A mirror cannot change the installed files.

> **NOTE:** For a computer without network access:
> 1. Copy `~/.llmserver` from a computer with the same architecture. A different path is permitted: llmserver adjusts the folder at the next start.
> 2. Type `llmserver config set auto_install off`.

### 3.22 Start models automatically after login

1. Do the setup first (see [2.3](#23-do-the-setup)).

2. Enable the models, for example menu entries 1 and 2:

   ```bash
   llmserver autostart on 1 2
   ```

   Result: llmserver writes the systemd user service `~/.config/systemd/user/llmserver@.service` and enables one instance for each model. The models start when you log in.

3. To start them now, type the command that llmserver shows, for example `systemctl --user start llmserver@...service`.

4. To start the models when the computer starts, without a login:

   ```bash
   loginctl enable-linger $USER
   ```

5. Show the models that start automatically:

   ```bash
   llmserver autostart
   ```

6. To stop the automatic start of a model:

   ```bash
   llmserver autostart off 1
   ```

   Result: When no model is left, llmserver deletes the service file.

> **NOTE:** The service uses the model name, not the menu number. If you change the menu, the service continues to start the same model.

> **NOTE:** This needs systemd. The service file was tested with a simulated `systemctl` only.

> **NOTE:** To start at boot everything that was running before (models, the gateway and Open WebUI) with one unit, and to get a `boot.log`, see [3.39](#339-start-at-boot-what-was-running-before).

### 3.23 Use llmserver from other programs

1. Add `--json` to an inspection command:

   ```bash
   llmserver capacity --json
   ```

   Result: The command writes one JSON object to standard output. Messages go to standard error.

2. Read the values that you need, for example:

   ```bash
   llmserver capacity --json | jq '.at_once.count'
   ```

> **NOTE:** These commands accept `--json`: `ps`, `check`, `capacity`, `list`, `doctor`, `versions`, `trust`, `models`, `skills`, `eval`, `config` and `bench`. Sizes are in MiB and times are in seconds.

### 3.24 Use the Hugging Face CLI

llmserver installs a fixed version of the Hugging Face CLI (`hf`) in its runtime. It does not put `hf` on `PATH`.

1. Use the CLI through llmserver:

   ```bash
   llmserver hf auth login
   ```

   Result: The token goes to the usual Hugging Face location. The engines use it for gated models.

2. To use the name `hf` in your shell, make a link:

   ```bash
   llmserver hf --link
   ```

   Result: llmserver writes `~/.local/bin/hf`. This file starts `llmserver hf`.

3. To remove the link, type `llmserver hf --unlink`.

> **NOTE:** llmserver refuses `hf update`, `hf extensions install`, `hf skills add` and `hf skills update`. Use `llmserver upgrade runtime` and `llmserver skills` instead.

> **NOTE:** `hf --link` does not replace an `hf` file that llmserver did not write.

### 3.25 Install skills for AI agents

A skill tells an AI agent (for example Claude Code) how to do a task. llmserver keeps each skill in `~/.llmserver/skills` and makes a link to it in `~/.agents/skills` and in `~/.claude/skills`. The agents find the skill through the links.

There are two types of skills:

| Type | Skills | Source |
|---|---|---|
| Generated | `llmserver`, `hf-cli` | llmserver writes them. `hf-cli` comes from the fixed `hf` and uses `llmserver hf` |
| Marketplace | For example `hf-mem`, `huggingface-papers` | The Hugging Face skills marketplace only |

1. Show the skills:

   ```bash
   llmserver skills list
   ```

2. Install the generated skills:

   ```bash
   llmserver skills add
   ```

3. To install a marketplace skill, do a check first:

   ```bash
   llmserver skills check NAME
   ```

4. Read the skill:

   ```bash
   llmserver skills preview NAME
   ```

5. Install the skill:

   ```bash
   llmserver skills add NAME
   ```

   Result: llmserver shows the files and the findings. It asks before it installs a skill with warnings.

6. To install a skill for the current project only, add `--project`.

> **CAUTION:** An agent follows the instructions in a skill, and it can run the scripts of a skill. Read a skill before you install it.

> **NOTE:** llmserver never runs the scripts of a skill. It installs them without execute permission.

> **NOTE:** `LLMSERVER_SKILLS=ask` (the default) makes `setup` offer the generated skills one time.

#### Use NVIDIA SkillSpector for deeper checks

SkillSpector is a security scanner for agent skills from NVIDIA (Apache-2.0). It finds more than the checks of llmserver: 71 patterns in 17 categories, an analysis of the code and of the data flow, YARA signatures, and known vulnerabilities in the dependencies of a skill. It never runs the skill.

SkillSpector is part of the llmserver installation. `setup` and `install all` install it, and the first check of a marketplace skill installs it when it is missing (with `LLMSERVER_AUTO_INSTALL=on`). llmserver installs it with uv:

- the source of the pinned commit (v2.13.7, `c323ad4c43e3`), from GitHub as an archive or with `git`. It is not on PyPI. The source must match a pinned content SHA-256 (over `src/skillspector`, `pyproject.toml` and `LICENSE`), or nothing is installed;
- its packages from a lock file with hashes (`~/.llmserver/locks/skillspector-*.txt`), with Python 3.12, in its own venv;
- the program runs from the checked source. It is never built, so no build backend runs.

It goes into `~/.llmserver/tools/skillspector/COMMIT`. `llmserver versions` lists it, `upgrade` keeps it at the pinned commit (like SearXNG), and the SBOM lists it.

1. Install SkillSpector (`setup` already did this, unless `skillspector` is `off`):

   ```bash
   llmserver install skillspector
   ```

2. Do a check:

   ```bash
   llmserver doctor
   ```

   Result: The line `skills` shows `NVIDIA SkillSpector checks marketplace skills`.

3. Install or check a skill as usual (`llmserver skills check NAME`, `llmserver skills add NAME`).

   Result: llmserver shows the result of SkillSpector with the other findings, and writes it into the record of the skill:

   | SkillSpector result | `standard` | `strict` |
   |---|---|---|
   | `SAFE` | Note | Note |
   | `CAUTION` | Asks (S-SKILLSPECTOR-WARN) | Refuses |
   | `DO_NOT_INSTALL` | Refuses (S-SKILLSPECTOR) | Refuses |
   | The analysis is not complete, SkillSpector failed, or the review did not run | Asks (S-SKILLSPECTOR-INCOMPLETE) | Refuses |

> **NOTE:** SkillSpector gets a clean environment: `PATH`, `HOME`, the language, and the proxy settings. It does not get your cloud keys, so it cannot send the skill to a hosted model.

> **NOTE:** The dependency check of SkillSpector sends the names and versions of the packages that a skill declares to OSV.dev. It does not send the files. Without network access, SkillSpector uses a small list of its own.

> **NOTE:** To stop the use of SkillSpector, type `llmserver config set skillspector off`; `setup` then does not install it. With `auto`, llmserver uses its own copy, else a `skillspector` on `PATH`. To use another copy, give its full path: `llmserver config set skillspector /opt/skillspector/bin/skillspector`.

#### Let a local model review the skills

SkillSpector can also ask a model to examine the intent of a skill: for example, an instruction in plain words to send data to a web site, which no pattern finds. llmserver sends this review only to a model on this computer, through the gateway. The skill does not leave the computer.

1. Start the model that does the review, for example:

   ```bash
   llmserver 2
   ```

   > **NOTE:** Use the strongest model that you have. A small model gives less reliable results. The review sends several requests, and the gateway waits at most 900 seconds for each answer. On a CPU, a review can take more than 15 minutes and stay incomplete. Use a model on a GPU.

2. Set the model. Use the name that the gateway shows (`GET /v1/models`):

   ```bash
   llmserver config set skills_review ORG/MODEL-GGUF:Q4_K_M
   ```

3. Check or install a skill as usual.

   Result: llmserver starts the gateway if necessary. SkillSpector sends the skill to the model, and the result shows with the other findings. The review takes some minutes.

If the model does not operate, or the review fails, the result is `S-SKILLSPECTOR-INCOMPLETE`: llmserver asks (or refuses with `strict`), and the static checks still apply. To stop the review, type `llmserver config set skills_review off`.

> **CAUTION:** The checks find known patterns, and a model can miss an attack or be misled by the skill. A pass is not a proof that a skill is safe. Read a skill before you install it.

### 3.26 Update the skills

1. Update all skills that llmserver installed:

   ```bash
   llmserver skills update
   ```

   Result: llmserver does the checks again. For each marketplace skill that changed, it shows the changed files and a diff from the installed copy to the new copy. Then it asks before it replaces the skill.

2. Read the diff. Type `y` to update, or push Enter to keep the installed copy.

   > **NOTE:** Without a terminal, add `--yes` after you read the diff. Else llmserver stops with the exit status 4 and changes nothing.

3. To see the diff without a change, type `llmserver skills check NAME`.

4. If you changed a skill, llmserver does not update it. To replace your changes, add `--force`.

> **NOTE:** Attacks on skills often come in an update of a skill that was safe. Read each diff.

> **NOTE:** `llmserver upgrade runtime` and `llmserver doctor --fix` update the generated skills automatically.

### 3.27 Move the llmserver home

1. Stop all models:

   ```bash
   llmserver stop all
   ```

2. Move the folder, for example:

   ```bash
   mv ~/.llmserver /data/llmserver
   ```

3. Set `LLMSERVER_HOME` in your shell profile (or, for all users, in `/etc/llmserver_env`):

   ```bash
   export LLMSERVER_HOME=/data/llmserver
   ```

   > **NOTE:** Do not set `LLMSERVER_HOME` in `llmserver.env`. That file is in the home, so llmserver cannot read it before it knows the home. llmserver shows a warning and ignores the setting.

4. Run a command, for example `llmserver list`.

   Result: llmserver finds that the folder moved. It adjusts the Python environments, the links in the folder and the links to the skills. It shows how many items it adjusted.

5. If you share the model files with other tools ([3.36](#336-keep-the-model-files-in-the-home-and-share-them-with-other-tools)), write the new folder into your login files:

   ```bash
   llmserver models share on
   ```

### 3.28 Chat with a model

1. Start a chat with a specified model (a menu number, a name or a port):

   ```bash
   llmserver chat 2
   ```

   Result: If the model does not operate, llmserver asks if it must start it. If more than one model operates and you do not specify one, llmserver asks which.

2. Type messages. The model sees all of the conversation. Use these commands in the chat:

   | Command | Result |
   |---|---|
   | `/help` | Shows the commands |
   | `/think` | Shows or hides the thinking of a reasoning model |
   | `/reasoning LEVEL` | Sets how much a reasoning model thinks: `low`, `medium`, `high`, `none` (no thinking) or `off` (the default of the model). `/reasoning` alone shows it |
   | `/system TEXT` | Sets the system prompt, from the next message. `/system` alone shows it |
   | `/clear` | Forgets the conversation. Keeps the system prompt |
   | `/retry` | Asks for the last answer again |
   | `/save FILE` | Writes the conversation to FILE as Markdown |
   | `"""` | Starts and ends a message with more than one line |
   | `/exit` or Ctrl-D | Stops the chat |
   | Ctrl-C | Stops the answer that the model writes now |

3. To set a system prompt from the start, add `--system`:

   ```bash
   llmserver chat 2 --system "Answer in one sentence."
   ```

   To set how much a reasoning model thinks, add `--reasoning low`, `medium`, `high` or `none`:

   ```bash
   llmserver chat 2 --reasoning low
   ```

   llmserver sends the level as `reasoning_effort` with each request (for llama.cpp and vLLM, also to the chat template). This has a stronger effect than a sentence such as "Reasoning: low" in the system prompt. A model or engine that does not support it ignores it.

4. To ask one question and get only the answer (for example, in a script), give the message after the model, or send it through a pipe:

   ```bash
   llmserver chat 2 "What is the capital of France?"
   cat notes.txt | llmserver chat 2
   ```

   Result: llmserver writes only the answer to standard output, and stops. Without a terminal, llmserver does not start a model unless you add `--yes`.

> **NOTE:** If the model thinks before it answers (reasoning models), llmserver shows `thinking...` and then how long the model thought. To see the thinking, type `/think` in the chat, or start the chat with `--think`. An answer to one question (a message or a pipe) never contains the thinking.

> **NOTE:** If the conversation becomes longer than the context of the model, llmserver tells you. Type `/clear`, or start the model again with a larger `--ctx`.

> **NOTE:** llmserver keeps the lines that you typed (not the answers) in `~/.llmserver/state/chat_history` (mode 600), so that the up arrow shows earlier messages. It does not keep conversations unless you use `/save`.

### 3.29 Use a GGUF file on your computer

1. Add the file to the menu:

   ```bash
   llmserver model add ~/models/Winnow-12B-Q8_0.gguf
   ```

   Result: llmserver makes sure that the file exists and is a GGUF file. The menu shows the entry as `llama:~/models/Winnow-12B-Q8_0.gguf`.

2. Start it (or chat with it):

   ```bash
   llmserver 3
   ```

   Result: the first time, llmserver tells you that the file is not from Hugging Face and asks if it can continue (or add `--yes`). Then it does these checks:
   - the file must be a GGUF file and not a program;
   - it calculates and records the SHA-256 of the file (a large file takes about one minute);
   - it runs the local scanners, if they are installed (see [4.16](#416-use-local-scanners)).

3. Clients use the file name without `.gguf` as the model name, for example `Winnow-12B-Q8_0`.

> **NOTE:** llmserver uses the file where it is. It does not copy, move or delete it: `model rm --purge`, `model purge` and `uninstall` keep it.

> **NOTE:** At each start, llmserver makes sure that the file did not change (size and modification time). If only the time changed, llmserver compares the SHA-256 again: if it is the same, the model starts. If the file changed, llmserver does the checks again and asks again. `llmserver doctor --deep` also compares the SHA-256.

> **NOTE:** A model that is split into parts (`...-00001-of-00003.gguf`) is added with its first part. All parts must be in the same folder. If the folder has a vision projector (`mmproj-*.gguf`), llmserver gives it to llama.cpp.

> **NOTE:** A GGUF file is served by llama.cpp. The path must not contain spaces or `:`.

> **NOTE:** With `LLMSERVER_SECURITY=strict`, a local file needs `llmserver trust approve PATH`, like every model.

> **NOTE:** If the model is on Hugging Face, you can let llmserver download only the file that you need, for example `llmserver model add llama:EldanRing/Winnow-12B:Q8_0`. Then llmserver also has the scan results of Hugging Face.

### 3.30 Give people on the network a web chat (Open WebUI)

Open WebUI is a web chat. People open it in a browser, log in, select one of the running models and chat. llmserver installs and operates it.

1. Start it:

   ```bash
   llmserver webui
   ```

   Result: The first time, llmserver asks to install Open WebUI 0.12.3 (about 2.5 GB, with CPU PyTorch) into `~/.llmserver/tools`. Then it starts the gateway (see [3.33](#333-use-one-address-for-all-models-the-gateway)), Open Terminal (see [3.37](#337-let-the-models-use-a-terminal-open-terminal)) and Open WebUI, and shows the address, for example `http://192.168.1.20:3000`.

2. Create the administrator account. On the first start (also from `llmserver setup`), llmserver asks for it in the terminal before Open WebUI starts: an email (to log in; llmserver does not send it anywhere), a name and a password (8 or more characters, typed two times, not shown).

   Result: llmserver creates the account with the program of Open WebUI, and turns off new sign-ups. Open WebUI then starts on the network address immediately. The password goes to Open WebUI through a pipe only: it is not in an argument, an environment variable, a file or a log.

   > **NOTE:** To skip this step, push Enter at the email question. Without a terminal (for example `autostart`), llmserver cannot ask. Then the first account that somebody creates in the browser is the administrator. Thus until that account exists, Open WebUI operates on `127.0.0.1` only, also when `LLMSERVER_WEBUI_HOST` is `0.0.0.0`. This prevents a person on the network from creating the administrator account before you. To create the account later from a terminal, type `llmserver webui admin` (llmserver stops Open WebUI, asks for the account, and starts Open WebUI again). Or do these steps:

   1. On this computer, open the address that llmserver shows, for example `http://127.0.0.1:3000`. From a different computer, first type `ssh -L 3000:127.0.0.1:3000 USER@HOST`, then open the same address there.
   2. Create the account.
   3. Make Open WebUI available on the network:

      ```bash
      llmserver webui restart
      ```

      Result: Open WebUI operates on the network address. `llmserver webui status` shows the address.

3. Give the address to the other people. To let them in, do one of these steps in Open WebUI as the administrator:
   - Add their accounts in **Admin Panel > Users**.
   - Turn on new sign-ups in **Admin Panel > Settings**. New accounts then wait until you approve them in **Admin Panel > Users**.

4. Start the models that the people can use, for example `llmserver 1`. Open WebUI shows every running model. A model that you start later shows immediately. A model that you stop disappears.

5. Show the state, or stop Open WebUI and the services that it started:

   ```bash
   llmserver webui status
   llmserver webui stop
   ```

6. After you change a `webui_*` setting, apply it:

   ```bash
   llmserver webui restart
   ```

To start Open WebUI when you log in, type `llmserver autostart on webui`.

| Setting | Default | Function |
|---|---|---|
| `LLMSERVER_WEBUI_HOST` | `0.0.0.0` | `0.0.0.0`: people on the network can use it. `127.0.0.1`: only this computer |
| `LLMSERVER_WEBUI_PORT` | `3000` | The port of Open WebUI |
| `LLMSERVER_WEBUI_AUTH` | `on` | `off` (no login) is permitted only with `LLMSERVER_WEBUI_HOST=127.0.0.1` |
| `LLMSERVER_WEBUI_TLS_CERT`, `LLMSERVER_WEBUI_TLS_KEY` | empty | Your certificate (PEM, with its chain) and its private key. When both are set, Open WebUI uses HTTPS |
| `LLMSERVER_WEBUI` | `ask` | `ask`: the setup asks if it must install Open WebUI. `on`: the setup installs it. `off`: the setup does not ask |

llmserver sets up Open WebUI for safe use on a network:
- Each person needs an account. New sign-ups are off after llmserver creates the administrator account. When you turn them on, new accounts wait for approval.
- Its only connection is the gateway. It cannot connect to the models directly or to Ollama.
- It does not download at run time (offline mode). Its embedding model and its reranker (for documents in chats) are downloaded once, at a fixed commit, and llmserver compares the SHA-256 of each file. They cannot run code from their files.
- Community sharing and the check for new versions are off.
- It operates in the sandbox (see [4.17](#417-isolate-the-engines)). It can write only to its data folder, `~/.llmserver/webui`.
- It gets a private secret key, and none of your tokens (for example `HF_TOKEN`).
- It accepts forwarded client addresses (`X-Forwarded-For`) only from this computer, so a client cannot hide its address.
- It cannot fetch web pages on this computer or on your private network, for example when a person gives it a link.

Documents and web search: see [3.31](#331-find-answers-in-documents-hybrid-search) and [3.32](#332-search-the-web-from-the-chat-searxng). The terminal: see [3.37](#337-let-the-models-use-a-terminal-open-terminal).

> **NOTE:** The accounts, chats and uploads are in `~/.llmserver/webui/data`. `llmserver uninstall --keep-config` keeps them.

> **NOTE:** llmserver installs Open WebUI 0.12.3. To install a different version, see [3.38](#338-choose-the-versions).

> **NOTE:** Open WebUI has its own license. You must keep its "Open WebUI" branding if more than 50 people use it in 30 days, unless you have an enterprise license.

> **NOTE:** `llmserver webui stop` stops Open WebUI, and SearXNG, Open Terminal, the best reranker and the gateway if `webui start` started them. A gateway that you started yourself continues to operate.

#### Use HTTPS

Without HTTPS, the passwords and the chats go across the network without encryption. To use HTTPS, you need a certificate for the name or the address that people use, for example from your company or from `mkcert`.

1. Set the certificate and its key:

   ```bash
   llmserver config set webui_tls_cert /etc/ssl/llm/cert.pem
   llmserver config set webui_tls_key /etc/ssl/llm/key.pem
   ```

2. Make sure that only you can read the key:

   ```bash
   chmod 600 /etc/ssl/llm/key.pem
   ```

3. Start Open WebUI again:

   ```bash
   llmserver webui restart
   ```

   Result: The address starts with `https://`. In the sandbox, Open WebUI can read only these two files.

To go back to HTTP, type `llmserver config unset webui_tls_cert` and `llmserver config unset webui_tls_key`, then `llmserver webui restart`.

### 3.31 Find answers in documents (hybrid search)

People can add documents to a chat or to a knowledge base in Open WebUI. Open WebUI divides each document into passages. When a person asks a question, llmserver makes Open WebUI find the best passages in three steps:

1. Two searches find 20 candidate passages each: a keyword search (BM25) and a meaning search (the embedding model).
2. Open WebUI merges the two lists.
3. A reranker reads each candidate together with the question and gives it a score. The 6 best passages go to the model with the question.

The keyword search finds exact words, for example names, codes and numbers. The meaning search finds passages with different words. The reranker puts the passage that answers the question first.

Select the reranker:

| `LLMSERVER_WEBUI_RERANKER` | Reranker | Use it for |
|---|---|---|
| `fast` (default) | ms-marco-MiniLM-L6-v2 (91 MB), in Open WebUI on the CPU | English documents. About 1.5 s for 20 passages on two CPU cores |
| `best` | bge-reranker-v2-m3 (0.6 GB, Q8_0 GGUF), on llama.cpp through the gateway | Many languages and the best order. On a GPU, it is fast. On a CPU only, it is slow |
| `off` | None. The embedding model gives the order | Computers with very little memory |

1. Select the best reranker:

   ```bash
   llmserver config set webui_reranker best
   llmserver webui restart
   ```

   Result: llmserver starts `llama:gpustack/bge-reranker-v2-m3-GGUF:Q8_0` at a fixed commit, with the usual security checks, on a GPU if there is space. Open WebUI sends the passages to it through the gateway.

2. Make sure that it operates:

   ```bash
   llmserver ps
   ```

   Result: The reranker shows `rerank` in the `STATE` column. It is not in the menu, and Open WebUI does not show it as a chat model.

> **NOTE:** If llama.cpp is not enabled, or the reranker cannot start, llmserver uses the fast reranker and tells you why. `llmserver webui stop` also stops the reranker that it started.

> **CAUTION:** If you stop the best reranker (`llmserver stop all`, or a start that stops it to make space), questions about documents fail until you type `llmserver webui restart`. `llmserver webui status` tells you about this problem.

To use only the meaning search, set `llmserver config set webui_rag vector`. Then the reranker is not used.

> **NOTE:** Open WebUI keeps its settings in its database. The administrator can change them in **Admin Panel > Settings > Documents**. llmserver writes a setting into the database only when you change the related llmserver setting. Then the llmserver value replaces the change of the administrator.

> **NOTE:** After an upgrade from 2.6, the first start of Open WebUI writes all llmserver document and search settings once. Then make your changes in Open WebUI again, if you had some.

### 3.32 Search the web from the chat (SearXNG)

SearXNG is a search engine that asks public search engines (for example Google, Bing, DuckDuckGo and Brave) for you, without cookies. llmserver installs a private SearXNG for Open WebUI. Only Open WebUI can use it.

> **CAUTION:** The search questions go from this computer to public search engines. Open WebUI then reads the result pages from the internet. Turn on web search only if this is permitted for the people who use the chat.

1. Turn on web search:

   ```bash
   llmserver config set webui_search on
   llmserver webui restart
   ```

   Result: The first time, llmserver installs SearXNG (about 150 MB). Then it starts SearXNG on `127.0.0.1:8888`, in the sandbox, and starts Open WebUI.

2. In a chat, click **Web Search**. Then ask the question.

   Result: SearXNG finds 5 pages. Open WebUI reads them and puts them through the same hybrid search and reranker as documents. The answer shows the sources.

To turn off web search, type `llmserver config set webui_search off` and `llmserver webui restart`.

llmserver sets up SearXNG for safe use:
- It listens on `127.0.0.1` only. People on the network cannot use it directly.
- SearXNG has no releases. llmserver installs a fixed commit. It compares a SHA-256 of all program files with the value in the script, and it installs the Python packages from a lock file with a checksum for each file. If the archive host of GitHub is not available, llmserver gets the same commit with `git`, and does the same check.
- It gets a private secret key (`config/searxng-secret`, mode 600).
- llmserver writes its settings at each start (`webui/searxng/settings.yml`). To change them, for example the search engines, copy that file to `config/searxng.yml` and change the copy. llmserver then uses your copy.

> **NOTE:** If the port is in use, Open WebUI starts without web search and llmserver tells you. Set a different port with `llmserver config set webui_search_port N`.

### 3.33 Use one address for all models (the gateway)

Each model has its own port. The gateway gives all running models one OpenAI-compatible address, `http://127.0.0.1:8000/v1`. A client selects the model by its name, as `GET /v1/models` lists it.

1. Start the gateway (Open WebUI starts it automatically):

   ```bash
   llmserver gateway start
   ```

2. Give the address to the client, for example `OPENAI_BASE_URL=http://127.0.0.1:8000/v1`.

> **NOTE:** By default, the gateway accepts only clients on this computer. To make it available on the network, set `llmserver config set gateway_host 0.0.0.0`. Clients on the network then must send the API key (`llmserver env MODEL` shows it). Clients on this computer need the key only with `LLMSERVER_AUTH=key` (see [3.16](#316-make-the-models-available-on-the-network)).

> **NOTE:** The gateway accepts 64 requests at the same time. More requests get the status 503. A client that sends nothing for 60 seconds is disconnected. An answer that streams has no time limit.

#### Start models on demand

The gateway can start a menu model when a request names it, and stop it after an idle time.

1. Turn it on, and set the idle time in minutes (`0` is never):

   ```bash
   llmserver config set gateway_autoload on
   llmserver config set gateway_idle_stop 30
   ```

2. Start the gateway again:

   ```bash
   llmserver gateway stop
   llmserver gateway start
   ```

   Result: `GET /v1/models` lists the running models and the menu models that passed the security checks on this computer. A request for a model that does not operate starts it, then gets the answer.

> **CAUTION:** The gateway starts only a model that has a check record on this computer. It does not download a model, and it does not answer a security question. Start a new model one time yourself (`llmserver MODEL`). For other models, the request gets the status 503 with the reason.

> **NOTE:** To make space, the gateway obeys `LLMSERVER_EVICT`. `ask` is the same as `never`, because there is nobody to ask. The gateway never stops a pinned model. The idle stop applies only to the models that the gateway started.

> **NOTE:** The gateway starts models with the settings in `llmserver.env`, not with the settings in your shell.

#### Monitor the gateway

The gateway gives counters in the Prometheus format at `/metrics`, with the same access rules as the models:

```bash
curl -s http://127.0.0.1:8000/metrics
```

| Metric | Contents |
|---|---|
| `llmserver_requests_total` | Requests, by model, path and status |
| `llmserver_requests_in_flight` | Requests that operate now |
| `llmserver_models_running` | Models behind the gateway |
| `llmserver_models_started_by_gateway` | Models that the gateway started and can stop |

> **NOTE:** The gateway log (`~/.llmserver/logs/gateway.log`) has one line for each request: the time, the client, the model and the result. It does not keep the text of the messages.

### 3.34 Upgrade from a version before 2.1

Versions before 2.1 kept their files in four places. At the first start, version 2.1 moves them into `~/.llmserver`:

| Old path | New path |
|---|---|
| `~/.local/share/llmserver/` | `~/.llmserver/` |
| `~/.llmserver_env` | `~/.llmserver/llmserver.env` |
| `~/.config/llmserver/` | `~/.llmserver/config/` |
| `~/.local/state/llmserver/install.log` | `~/.llmserver/logs/install.log` |
| `~/.local/state/llmserver/logs/` | `~/.llmserver/logs/models/` |
| `~/.local/state/llmserver/` (the rest) | `~/.llmserver/state/` |
| `~/.agents/skills/<name>` | `~/.llmserver/skills/<name>`, with links from `~/.agents/skills` and `~/.claude/skills` |

1. Stop all models:

   ```bash
   llmserver stop all
   ```

   > **NOTE:** While a model of the old version operates, llmserver does not move the files. It uses the old paths and shows a warning.

2. Run a command, for example `llmserver list`.

   Result: llmserver shows each move. The skills move when you next use `llmserver skills`, `llmserver doctor` or `llmserver upgrade`.

> **NOTE:** If `~/.llmserver_env` contains `LLMSERVER_HOME`, llmserver uses that folder for the move. After the move, set `LLMSERVER_HOME` in the environment or in `/etc/llmserver_env`.

### 3.35 Back up and restore the settings and the data

A backup contains what llmserver cannot download again: the settings, the menu, the API key, the secret keys, the check records, the ports, the pins, the skills, and the accounts, chats and uploads of Open WebUI. It does not contain the engines or the models.

1. Make a backup:

   ```bash
   llmserver backup -o ~/llmserver-backup.tar.gz
   ```

   Result: llmserver writes one file with mode 600. It copies the database of Open WebUI consistently, also while Open WebUI operates.

   > **CAUTION:** The backup contains your API key and your secret keys. Keep it in a safe place.

2. To restore a backup, stop the models and the services:

   ```bash
   llmserver stop all
   llmserver webui stop
   llmserver gateway stop
   ```

3. Restore the backup:

   ```bash
   llmserver restore ~/llmserver-backup.tar.gz
   ```

   Result: llmserver asks, then replaces the settings and the data with the backup. It refuses a file that contains other files, links or paths.

4. Do a check:

   ```bash
   llmserver doctor
   ```

> **NOTE:** On a different computer, install the engines first (`llmserver install`). The models download again at their first start.

> **NOTE:** The backup does not contain the workspace of the terminal (`~/.llmserver/webui/terminal/home`). Copy it yourself if you need its files. The key of the terminal is in `config/`, so the backup contains it.

### 3.36 Keep the model files in the home and share them with other tools

By default, the model files are in the shared caches (`~/.cache/huggingface/hub` and `~/.ollama/models`). With `LLMSERVER_MODEL_STORE=private`, they are in `~/.llmserver/models`. Other tools (the `hf` command, Python programs that use Hugging Face, Ollama) do not find them there.

`llmserver models share on` tells these tools where the model files are. It adds two environment variables to your login files. It does not move folders and it does not make links.

| Variable | Value | Used by |
|---|---|---|
| `HF_HUB_CACHE` | `~/.llmserver/models/huggingface/hub` | `hf`, transformers, vLLM and other Hugging Face tools |
| `OLLAMA_MODELS` | `~/.llmserver/models/ollama` | Ollama |

1. Keep the model files in the home:

   ```bash
   llmserver config set model_store private
   ```

   > **NOTE:** llmserver does not move the files that are in the shared caches. A model downloads again into the home at its next start. Delete the old copy when you do not need it, for example with `ollama rm` or with the Hugging Face CLI.

2. Show what llmserver will write. This changes nothing:

   ```bash
   llmserver models share on -n
   ```

3. Share the model files:

   ```bash
   llmserver models share on
   ```

   Result: llmserver writes a block of lines into these files:
   - `~/.profile` (always);
   - `~/.bash_profile` or `~/.bash_login`, when that file exists and does not read `~/.profile`;
   - `~/.zshenv`, when zsh is your login shell or the file exists.

4. Log in again. Or, in the shell that you use now, type:

   ```bash
   . ~/.profile
   ```

5. Do a check:

   ```bash
   llmserver models share
   ```

   Result: llmserver shows the store, the two folders, and the files that contain the block.

To stop the sharing, type `llmserver models share off`. The model files stay in the home.

The block looks like this:

```sh
# >>> llmserver models share >>>
# Other tools use llmserver's model files. 'llmserver models share off' removes this block.
if [ -d '/home/you/.llmserver/models/huggingface/hub' ]; then export HF_HUB_CACHE='/home/you/.llmserver/models/huggingface/hub'; fi
if [ -d '/home/you/.llmserver/models/ollama' ]; then export OLLAMA_MODELS='/home/you/.llmserver/models/ollama'; fi
# <<< llmserver models share <<<
```

> **NOTE:** Each line applies only when its folder exists. After an uninstall, the lines do nothing. `llmserver uninstall` also removes them.

> **NOTE:** If you set `HF_HOME`, `HF_HUB_CACHE` or `OLLAMA_MODELS` yourself (in your shell or in `llmserver.env`), llmserver uses your value. It does not write a line for that variable.

> **NOTE:** If a login file is a link (for example from a dotfile manager), llmserver changes the file that the link points to. It does not replace the link.

> **NOTE:** These programs do not read the login files:
> - systemd services. For a user service, add `Environment=OLLAMA_MODELS=...` with `systemctl --user edit SERVICE`.
> - The Ollama system service. It operates as the user `ollama` and cannot read your home (mode 700). Use the Ollama engine of llmserver, or start `ollama serve` as yourself.
> - Programs that started before you logged in again.
> - The fish shell. Set the variables with `set -Ux`.

> **CAUTION:** Other tools can now write to `~/.llmserver/models` and delete from it. llmserver finds a changed model file at the next start, because it compares the file with its check record. Then it asks again or refuses. `models prune` and `uninstall --purge-models` delete only the files that llmserver downloaded.

Why not links: a link such as `~/.cache` to `~/.llmserver/.cache` puts the files of all your programs (settings, keys, browser data) into the llmserver home. `uninstall` and `restore` would then delete or replace them, and the sandbox would have them in its folder. Two variables give the same result for the model files and nothing more.

### 3.37 Let the models use a terminal (Open Terminal)

Open Terminal gives the models in Open WebUI a computer to work on. A model can run commands, write and edit files, and run code. People see the files and the terminal next to the chat. llmserver installs Open Terminal with Open WebUI and starts it with Open WebUI.

> **CAUTION:** A model in the terminal runs the commands that it decides on. A person in the chat, or a document or web page that the model reads, can tell the model what to do. Do not put secrets or files that you must keep in the workspace. Use the sandbox (`webui_terminal on`).

1. Start Open WebUI as usual:

   ```bash
   llmserver webui
   ```

   Result: llmserver installs Open Terminal 0.17.20 (about 80 MB) the first time. It starts Open Terminal on `127.0.0.1:8889` in the sandbox, then starts Open WebUI. Open WebUI gets the address and the key of the terminal. The line `terminal:` shows the state.

2. In a chat, click the terminal button and select **Open Terminal (llmserver)**. Then ask the model to do a task, for example "make a CSV file of the first 20 prime numbers".

   Result: The model runs commands in the terminal. The files show in the file browser of the chat.

   > **NOTE:** The model must support tool calling. With llama.cpp, the default flag `--jinja` turns it on. A small model can ignore the terminal. The terminal adds about 8,800 tokens to each request: use a context of 16384 tokens or more.

3. To turn off the terminal:

   ```bash
   llmserver config set webui_terminal off
   llmserver webui restart
   ```

   Result: llmserver removes the terminal from Open WebUI and does not start Open Terminal.

The sandbox of the terminal:

- The system is read-only. The terminal can use the programs of the system, for example `git`, `python3` and `curl`.
- Its home folder is the workspace, `~/.llmserver/webui/terminal/home`. It can write only there and in a private `/tmp`. The workspace stays after a restart.
- Your home folder, the settings, the API key and the data of Open WebUI are not visible.
- It sees only its own processes. The folder of your session sockets is empty.
- It has network access, for example for `pip install --user` and `git clone`. It gets the proxy settings of llmserver.
- It listens on `127.0.0.1` only. People on the network use it through Open WebUI. Open WebUI sends a private key (`config/terminal-key`, mode 600) with each request.
- Open Terminal reads its settings only from llmserver (`--isolated`). A command in the terminal cannot change them.

| `LLMSERVER_WEBUI_TERMINAL` | Result |
|---|---|
| `on` (default) | The terminal operates in the sandbox. If bubblewrap does not work, or `LLMSERVER_SANDBOX=off`, Open WebUI starts without a terminal and llmserver tells you |
| `host` | The terminal operates without the sandbox, with all your user rights. A model can read and change all your files |
| `off` | No terminal |

> **CAUTION:** All accounts use the same workspace and the same terminal. A person can see and change the files of other people. To give the terminal to some people only, open **Settings > Admin > Integrations > Open Terminal** in Open WebUI and change who can use **Open Terminal (llmserver)**. llmserver keeps your change until you change a `webui_terminal` setting.

> **NOTE:** Open Terminal has a mode with one workspace for each person. That mode makes Linux accounts and needs root, so llmserver does not use it.

> **NOTE:** The desktop of Open Terminal is off. It needs desktop packages of the system.

> **NOTE:** If the port is in use, Open WebUI starts without the terminal and llmserver tells you. Set a different port with `llmserver config set webui_terminal_port N`.

### 3.38 Choose the versions

Each component has a version setting. When the setting is empty (the default), llmserver uses the version that it specifies, or a newer version from `upgrade --latest`. A version in the setting has priority over both.

| Setting | Example | Component |
|---|---|---|
| `LLMSERVER_LLAMA_VERSION` | `b11798` | llama.cpp (a GitHub release) |
| `LLMSERVER_OLLAMA_VERSION` | `v0.40.7` | Ollama (a GitHub release) |
| `LLMSERVER_VLLM_VERSION` | `0.32.0` | vLLM (a PyPI version) |
| `LLMSERVER_WEBUI_VERSION` | `0.13.4` | Open WebUI (a PyPI version) |
| `LLMSERVER_WEBUI_TERMINAL_VERSION` | `0.17.20` | Open Terminal (a PyPI version) |

> **CAUTION:** llmserver was tested only with the versions that it specifies. Open WebUI changes its database at its first start, and you cannot undo this change. Make a backup first.

1. Make a backup:

   ```bash
   llmserver backup
   ```

2. Set the version:

   ```bash
   llmserver config set webui_version 0.13.4
   ```

   Result: llmserver does a check of the form of the value and writes it to `llmserver.env`. It tells you the next command.

3. Install it:

   ```bash
   llmserver upgrade webui
   llmserver webui restart
   ```

   Result: llmserver installs Open WebUI 0.13.4 into `tools/open-webui/0.13.4`, with a new lock file. It tells you that this version was not tested. After the restart, do a check of the settings in **Settings > Admin**.

4. To go back to the version that llmserver specifies:

   ```bash
   llmserver config unset webui_version
   llmserver upgrade webui
   ```

   > **NOTE:** If Open WebUI changed its database, also restore the backup (`llmserver restore FILE`).

For llama.cpp and Ollama, llmserver gets the SHA-256 checksums of the release files from GitHub one time, and keeps them in `pins.local`. If the release has no checksums, llmserver does not install it.

> **NOTE:** For llama.cpp and Ollama, you can write the version without its first letter: `12000` is `b12000`, and `0.41.0` is `v0.41.0`.

> **NOTE:** Models that operate keep the old engine until you start them again with `--restart`.

> **NOTE:** `llmserver versions` shows the version settings that llmserver uses.

> **NOTE:** uv and SearXNG have no version setting. They use the specified version, or `upgrade --latest` for uv.

### 3.39 Start at boot what was running before

llmserver can start again, at boot, the models, the gateway and Open WebUI that were running before. It writes the result to `~/.llmserver/boot.log`.

llmserver keeps a list of what runs, the boot set (`~/.llmserver/state/boot-set`). Each start and stop of a model, of the gateway and of Open WebUI writes the list again. Thus the list is correct also after a power failure or a crash. A model that the gateway or Open WebUI started for itself (for example the best reranker) is not in the list: that service starts it again.

1. Start the models and the services that must start at boot, for example:

   ```bash
   llmserver 1
   llmserver 3
   llmserver webui
   ```

2. Turn on the boot unit:

   ```bash
   llmserver autostart on boot
   ```

   Result: llmserver writes the systemd user unit `~/.config/systemd/user/llmserver.service` and enables it. It turns on linger for your account, so that the unit starts at boot without a login. If it cannot turn on linger, it tells you the command to type.

   > **NOTE:** If linger is off, type `sudo loginctl enable-linger $USER`. Without linger, the unit starts when you log in, not at boot. `llmserver doctor` tells you about this.

3. Show what will start, and the result of the last boot:

   ```bash
   llmserver boot status
   ```

4. After the next boot, read the result:

   ```bash
   cat ~/.llmserver/boot.log
   ```

   Result: The file shows one line for each item (`[ ok     ]` or `[ FAILED ]` with the reason), the number that started, and then the output of `llmserver ps` and `llmserver webui status`. The three earlier boots are in `boot.log.1` to `boot.log.3`.

At boot, the unit runs `llmserver boot start`:

1. It waits up to 120 seconds for the GPUs that the models used before.
2. It starts the models in the sequence in which they started before, each with its context and its draft model.
3. It starts the gateway and Open WebUI, if they operated before.

There is no terminal at boot. Thus a model that needs an answer (a security warning, an approval or a stop of other models) does not start, and `boot.log` tells you why. Start that model one time in a terminal.

At shutdown, the unit runs `llmserver boot stop`. It stops Open WebUI, the models and the gateway. The boot set does not change, so the next boot starts the same items. If a `boot start` operates at that time, it starts no more items, and `boot stop` waits for it (`[ STOPPED]` in `boot.log`).

> **CAUTION:** `systemctl --user stop llmserver.service` stops all models and services of llmserver, also the models that you started in a shell.

> **NOTE:** A model that failed at boot stays in the boot set until you start or stop a model, the gateway or Open WebUI.

> **NOTE:** Engine flags that you gave after `--` on the command line are not in the boot set. Put them in the menu entry (see [3.3](#33-add-remove-and-change-the-models-in-the-menu)).

> **NOTE:** Do not also use `autostart on MODEL` or `autostart on webui` for the same items. Two units then start the same model. `llmserver autostart on boot` tells you when these units are enabled.

To stop the start at boot, type `llmserver autostart off boot`. The models that operate continue to operate.

#### Use a system unit

A system unit starts before any user logs in, and it does not need linger. llmserver does not use sudo, so you install the unit yourself.

1. Write the unit file:

   ```bash
   llmserver autostart on boot --system-unit
   ```

   Result: llmserver writes `~/.llmserver/llmserver.service`. The unit operates as your account (`User=`), with your home and llmserver home, and starts after the network and the NVIDIA persistence daemon. llmserver shows the commands to install it.

2. Install and enable the unit:

   ```bash
   sudo install -m 644 ~/.llmserver/llmserver.service /etc/systemd/system/llmserver.service
   sudo systemctl daemon-reload
   sudo systemctl enable llmserver.service
   ```

3. To remove it:

   ```bash
   sudo systemctl disable llmserver.service && sudo rm /etc/systemd/system/llmserver.service
   llmserver autostart off boot
   ```

> **NOTE:** Use the user unit or the system unit, not both. llmserver refuses to make one when the other exists.

> **NOTE:** If you move the llmserver home or the script, make the unit again.

---

## 4. Control the security of models and skills

### 4.1 How the security checks work

llmserver does a security check before it downloads or starts a model. The check has these steps:

1. It finds the exact commit of the model on Hugging Face.
2. It reads the size, the SHA-256 checksum and the scan results of each file.
3. It selects only the files that the engine needs.
4. It applies the rules (see [6.11](#611-security-rules)) and makes a decision: pass, ask or refuse.
5. Before the download, it reads the configuration files, the chat templates and, if the model runs its own code, that code. It refuses code that sends data to the Hub or reads secrets, chat templates that try to leave the template sandbox, and configuration files that are not valid JSON (see [4.20](#420-what-the-content-checks-look-for)).
6. It downloads the selected files at that commit.
7. It does a check of each file again: size, format and SHA-256. For a GGUF file, it reads the chat template in the file.
8. It writes a check record.

Hugging Face scans files with ClamAV, a pickle scanner, Protect AI, JFrog and VirusTotal.

Each start uses the check record. The model starts from the recorded commit, without a connection to Hugging Face.

The engines get only the checked files:

| Engine | Files that llmserver downloads | Files that llmserver does not download |
|---|---|---|
| vLLM | Safetensors weights, configuration, tokenizer and chat template files | Pickle weights (`.bin`, `.pt`, `.pth`, `.pkl`), other formats (ONNX, TensorFlow, Flax), Python code, scripts, archives, programs |
| llama.cpp | The GGUF file of the selected quantization (all parts), and its `mmproj` file | All other files |
| Ollama | The model, through `ollama pull` | — |

> **NOTE:** vLLM starts with `--load-format safetensors` and in offline mode. It cannot load pickle weights or download other files.

> **NOTE:** llmserver refuses llama.cpp flags that download a model, for example `-hf` and `--model-url`. Give the model to llmserver instead.

> **NOTE:** For Ollama `hf.co/...` models, the pulled file must have the same SHA-256 as the checked GGUF file. For Ollama library models, no scan results exist. llmserver records the digests of the layers.

### 4.2 Select the security level

There are two levels:

| Item | `standard` | `strict` (default) |
|---|---|---|
| A file that Hugging Face flags as unsafe | Refused | Refused |
| A file that Hugging Face did not scan | Asks | Refused |
| A model that runs its own Python code | Asks for an approval | Refused without an approval |
| A start | Needs a check record | Needs an approved check record |
| `LLMSERVER_VERIFY=off` | Permitted | Not permitted |
| `LLMSERVER_ALLOW_PICKLE=on` | Permitted | Ignored |

1. To change the level, type one of these commands:

   ```bash
   llmserver config set security standard
   llmserver config set security strict
   ```

> **CAUTION:** At the `standard` level, a model that passes the checks downloads and starts without an approval. Use `standard` only if you cannot approve each model.

### 4.3 Do a check of a model before you download it

1. Do the check:

   ```bash
   llmserver trust check MODEL
   ```

   Result: llmserver shows the commit, the findings and the decision. It downloads nothing.

2. To get the full check as JSON, add `--json`.

### 4.4 Answer a security warning

A warning (`security warning: ... [ID]`) stops the start until you answer it.

1. In a terminal, read the warning.
2. Type `y` to continue, or push Enter to stop.

If there is no terminal, do one of these steps:

- To accept all warnings, add `--yes`.
- To accept one refused finding, add `--accept-risk ID`, for example `--accept-risk M-SCAN-PENDING`.

> **CAUTION:** An accepted risk stays in the check record. Do not accept a risk that you do not understand.

> **NOTE:** `--yes` does not approve the Python code of a model. Some findings cannot be accepted: an unsafe file, a dangerous pickle import, a wrong checksum and a wrong format.

### 4.5 Approve a model

Do this procedure for each model at the `strict` level (the default), and for a model that runs its own Python code.

1. Do a check of the model (see [4.3](#43-do-a-check-of-a-model-before-you-download-it)).
2. Approve the model:

   ```bash
   llmserver trust approve MODEL
   ```

   Result: llmserver downloads the files, does the check again and writes an approved record.

3. If the model runs its own Python code, approve the code for this commit:

   ```bash
   llmserver trust approve MODEL --remote-code
   ```

4. Read the code:

   ```bash
   llmserver trust show MODEL --code
   ```

> **CAUTION:** The Python code of a model operates with your user rights. Approve it only after you read it.

> **NOTE:** An approval is for one commit. A new commit needs a new approval.

### 4.6 Examine a check record

1. Show the record:

   ```bash
   llmserver trust show MODEL
   ```

   Result: The command shows the commit, the status, each file with its checksum and scan result, and the findings.

2. Show all records:

   ```bash
   llmserver trust list
   ```

3. Do a check of the checksums of all downloaded files:

   ```bash
   llmserver trust verify
   ```

   Result: The command shows each file that changed. The exit status is 3 if a file changed.

> **NOTE:** Each start compares the size and the modification time of each file. If only the time changed, llmserver compares the SHA-256 of that file. `trust verify` and `doctor --deep` compare the SHA-256 checksums of all files.

### 4.7 Update a model to a new commit

1. Find the models that changed on Hugging Face:

   ```bash
   llmserver models outdated
   ```

2. Update a model:

   ```bash
   llmserver models update MODEL
   ```

   Result: llmserver does the check of the new commit, downloads it and writes a new record.

3. Start the model again to use the new commit:

   ```bash
   llmserver MODEL --restart
   ```

> **NOTE:** With `SECURITY=strict`, `models update` shows the command that approves the new commit.

> **NOTE:** llmserver never uses a new commit automatically. A model uses its recorded commit until you update it.

4. After an update, the files of the old commit stay in the cache. To delete them:

   ```bash
   llmserver models prune -n
   llmserver models prune
   ```

   Result: With `-n`, llmserver shows the files and changes nothing. Then it asks and deletes the files of older commits that it downloaded, and their check records. It keeps each file that a current commit also uses, and the commit of each model that operates.

### 4.8 Lock a menu entry to a commit

1. Type `llmserver model edit`.
2. Add `@COMMIT` to the entry, for example `vllm:org/model@0123abcd...` or `llama:org/model-GGUF:Q4_K_M@0123abcd...`.
3. Save the file and close the editor.

To let llmserver write the commit after each check, type `llmserver config set lock_models on` (or `ask`).

### 4.9 Make the strict level necessary for all users

Do this procedure as the administrator.

1. Open `/etc/llmserver_env`.
2. Add this line:

   ```bash
   LLMSERVER_SECURITY_FLOOR=strict
   ```

3. Make sure that root owns the file and that only root can write it:

   ```bash
   sudo chown root: /etc/llmserver_env && sudo chmod 644 /etc/llmserver_env
   ```

   Result: Users cannot set a lower level.

> **NOTE:** llmserver ignores the floor if the file is not owned by root or if other users can write it. `llmserver doctor` shows a warning.

### 4.10 Use models that you downloaded before version 1.7

1. Start the model as usual.

   Result: llmserver does the check of the cached commit. It downloads only the files that are missing. Then it writes a record.

2. If Hugging Face is not available, answer the `M-HUB-OFFLINE` warning. llmserver records the checksums of the cached files.

> **NOTE:** The menu shows `cached, not checked yet` for these models.

### 4.11 Security checks for skills

llmserver does these checks before it installs a marketplace skill:

1. The skill must be in the Hugging Face skills marketplace.
2. The files must be text files of permitted types, with no links. Each file must be 1 MB or less, and the skill must be 5 MB or less.
3. llmserver reads the open issues of `github.com/huggingface/skills`. An issue about the skill with a security word refuses the skill.
4. A file that changed in the last 7 days needs an answer.
5. llmserver searches the files for commands that download and run code, for credential files, for hidden characters and for injected instructions.
6. llmserver shows the sites outside Hugging Face, GitHub and PyPI, the scripts, and the tools that the skill asks for.
7. llmserver records the SHA-256 checksum of each file.
8. If NVIDIA SkillSpector is installed, it analyses the skill. If `LLMSERVER_SKILLS_REVIEW` is set, a local model also reviews the skill (see [3.25](#325-install-skills-for-ai-agents)).
9. For an update, llmserver shows the diff to the installed copy and asks (see [3.26](#326-update-the-skills)).

The rules are in [6.11](#611-security-rules).

> **NOTE:** These checks find known patterns only. They do not prove that a skill is safe.

> **NOTE:** To use a copy of the marketplace (for example on a computer without internet), set `LLMSERVER_SKILLS_MIRROR` to a folder with the same layout: `marketplace.json` and `skills/NAME/`. The administrator of the copy is then responsible for its contents.

### 4.12 Move models to a computer without a network

Do this procedure on a computer with a network (A) and a computer without a network (B). Use the same llmserver version on A and B.

On computer A:

1. Download and check the models (see [4.5](#45-approve-a-model) for `SECURITY=strict`).
2. Write the bundle:

   ```bash
   llmserver export MODEL MODEL -o models.tar --sign ~/.ssh/id_ed25519
   ```

   Result: llmserver writes one tar file. It contains the checked files, their check records and a list of SHA-256 checksums.

3. Copy `models.tar` and the `llmserver` script to computer B.

On computer B:

4. If llmserver is not installed, install the engines from a bundle (see [4.13](#413-install-the-engines-without-a-network)).
5. Import the bundle:

   ```bash
   llmserver import models.tar
   ```

   Result: llmserver checks the signature and each file. Then it puts the models into the Hugging Face cache or the Ollama store.

6. Start a model as usual. It does not need a network.

> **CAUTION:** llmserver refuses a bundle if one file is different, missing or extra. Do not add files to a bundle.

> **NOTE:** With `SECURITY=strict`, only approved models can be exported, and computer B accepts only signed bundles (see [4.14](#414-sign-and-verify-bundles)).

> **NOTE:** The status of an imported model is `imported`. `llmserver trust show MODEL` shows the bundle and the status at export.

### 4.13 Install the engines without a network

On computer A (with a network, and the same type of CPU and GPU as computer B):

1. Install the engines that computer B needs.
2. Write a bundle with the engines:

   ```bash
   llmserver export -o engines.tar --with-engines
   ```

   Result: The bundle contains uv, Python, the engines and all Python packages, with their pinned checksums. You can add models to the same command.

On computer B:

3. Install from the bundle:

   ```bash
   llmserver install --from engines.tar
   ```

   Result: llmserver installs without a network. It does the same checksum and hash-lock checks as an installation from the network.

> **NOTE:** The bundle is for one CPU architecture and one llmserver version. llmserver refuses other combinations.

> **NOTE:** The bundle contains the versions from the version settings of computer A (see [3.38](#338-choose-the-versions)). Computer B installs the same versions without these settings.

> **NOTE:** A vLLM bundle is large (10 GB or more), because it contains PyTorch and the CUDA or ROCm libraries.

### 4.14 Sign and verify bundles

On the computer that writes the bundles:

1. Make a key if you do not have one:

   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/llmserver-bundles
   ```

2. Add `--sign ~/.ssh/llmserver-bundles` to each `llmserver export`.

On the computer that imports the bundles:

3. Make an `allowed_signers` file with one line for each permitted key:

   ```text
   ops@example namespaces="llmserver-bundle" ssh-ed25519 AAAA...
   ```

4. Set the file in `~/.llmserver/llmserver.env` (or in `/etc/llmserver_env`):

   ```bash
   LLMSERVER_TRUST_SIGNERS=/etc/llmserver/allowed_signers
   ```

   Result: `import` and `install --from` refuse bundles without a good signature from a key in the file.

> **NOTE:** The signature covers `SHA256SUMS`, and `SHA256SUMS` covers all other files. The check needs only `ssh-keygen` and `sha256sum`.

### 4.15 Make a software bill of materials

1. Write the bill of materials:

   ```bash
   llmserver versions --sbom > llmserver-sbom.json
   ```

   Result: The file is CycloneDX 1.6 JSON. It lists uv, Python, the engines, each locked Python package with its SHA-256 checksums, and each checked model.

2. Give the file to a vulnerability scanner, for example `trivy sbom llmserver-sbom.json` or `grype sbom:llmserver-sbom.json`.

### 4.16 Use local scanners

If these programs are on `PATH`, llmserver also uses them after each download:

| Program | Files | Result that refuses |
|---|---|---|
| `clamscan` (ClamAV) | All model files and all skill files | A virus signature (M-LOCAL-SCAN, S-LOCAL-SCAN) |
| `modelscan` | Pickle files (only with `LLMSERVER_ALLOW_PICKLE=on`) | Unsafe content |
| `gitleaks` | The code of a model, and the scripts of a skill | Secrets in the code |
| `yara` | All files except safetensors and GGUF weights, with the rules in `LLMSERVER_YARA_RULES` | A rule matches |

1. Install the programs with the package manager of your system, if necessary.
2. Download a model as usual.

   Result: The check record shows `clean`, a finding, or `not-run` for each program.

> **NOTE:** llmserver does not install these programs. A missing program is recorded as `not-run`, never as `clean`.

> **NOTE:** To stop the local scanners, set `LLMSERVER_SCANNERS=off`.

To use YARA rules, for example the rules that a security vendor publishes for malicious models:

1. Install `yara`, for example `sudo apt install yara`.
2. Put the `.yar` files in the default folder, and make sure that only root can change them:

   ```bash
   sudo mkdir -p /etc/llmserver/yara
   sudo cp RULES.yar /etc/llmserver/yara/
   sudo chown -R root:root /etc/llmserver/yara && sudo chmod -R go-w /etc/llmserver/yara
   ```

3. Type `llmserver doctor`.

   Result: The line `scanners` shows `YARA rules from /etc/llmserver/yara run on downloaded code and text`.

| `LLMSERVER_YARA_RULES` | Result |
|---|---|
| `/etc/llmserver/yara` (default) | The `.yar` and `.yara` files in the folder operate. If the folder does not exist or has no rules, llmserver does not use YARA, and `doctor` tells you |
| A different file or folder | The rules in it operate. The path must exist |
| `off` | YARA does not operate |

> **CAUTION:** A person who can change the rules can remove the rule that finds a malicious file. `doctor` warns if the group or other users can write to the rules, or if a rule in `/etc` does not belong to root.

> **NOTE:** Before 2.8.4, `modelscan` and `gitleaks` did not run for models from Hugging Face, because the files in the Hugging Face cache have no file names. llmserver now gives each scanner the name of the file.
### 4.17 Isolate the engines

llmserver starts each engine in a sandbox with bubblewrap (`bwrap`). With the default setting (`LLMSERVER_SANDBOX=on`), an engine does not start without the sandbox:

- The system is read-only.
- The home folder is empty. The engine cannot read SSH keys, cloud credentials, tokens or your files.
- The model files are read-only, the Ollama store too (since 2.8.7).
- From the llmserver home, the engine sees only the engines and Python, read-only. It cannot see the settings, the API key, the logs or the records.
- The engine sees only its own processes. It cannot read the files or the environment of your other programs through `/proc`.
- The folder of your session sockets (`/run/user/UID`: D-Bus, systemd, the SSH agent, the keyring) is empty.
- Each engine has its own cache folder in `~/.llmserver/state/sandbox/`.
- `/tmp` is private.
- The GPUs and the network stay available. The server must listen on its port.

Each engine also gets a clean environment, with or without the sandbox. It gets `PATH`, `HOME`, the language variables, the variables of the GPU and engine programs (for example `CUDA_*`, `HIP_*`, `ROCM_*`, `VLLM_*`, `OLLAMA_*`, `OMP_*`), `LD_LIBRARY_PATH`, and the variables in `llmserver.env`. Other variables in your shell, for example cloud keys, tokens and `SSH_AUTH_SOCK`, do not go to the engine. To give a variable to the engines, type `llmserver config set NAME VALUE`.

The engine does not get these variables from `llmserver.env`, with or without the sandbox:

- tokens, keys, passwords and secrets: names with `TOKEN`, `SECRET`, `PASSWORD`, `PASSPHRASE`, `CREDENTIAL`, `API_KEY`, `ACCESS_KEY`, `PRIVATE_KEY` or `AUTH_KEY`;
- the settings of llmserver (`LLMSERVER_*`).

The engine gets `HF_TOKEN_PATH=/dev/null` and `HF_HUB_DISABLE_IMPLICIT_TOKEN=1`, so that the Hugging Face library in the engine finds no token. The engine gets its own API key separately.

> **NOTE:** If an engine needs a secret from `llmserver.env`, add its name to `LLMSERVER_ENGINE_SECRETS`, for example `llmserver config set ENGINE_SECRETS "WANDB_API_KEY"`. A Hugging Face token never goes to an engine. The log tells you which variables llmserver did not give.

1. Install bubblewrap with the package manager of your system, for example:

   ```bash
   sudo apt install bubblewrap
   ```

2. Do a check:

   ```bash
   llmserver doctor
   ```

   Result: The line `sandbox` shows `engines run in a bubblewrap sandbox`.

3. Start a model as usual.

   Result: llmserver shows `sandbox: bubblewrap`. `llmserver ps --json` shows `"sandbox": "bwrap"`.

| `LLMSERVER_SANDBOX` | Result |
|---|---|
| `on` (default) | Refuses to start an engine, Open WebUI or SearXNG without a sandbox. The message shows the command that installs bubblewrap |
| `auto` | Uses the sandbox if bubblewrap works. Otherwise it starts the engine without a sandbox and tells you. At the `strict` level, it refuses to start an engine without the sandbox |
| `off` | Never uses the sandbox |

> **NOTE:** Some systems do not permit user namespaces for normal users. Then bubblewrap does not work, and `doctor` tells you.

> **CAUTION:** Without the sandbox, an engine can read and change all of `~/.llmserver` (the settings, the API key, the check records) and all your files. On a computer without containers, keep `LLMSERVER_SANDBOX=on`.

A model that runs its own Python code (vLLM with `--trust-remote-code`) starts only in the sandbox:

| Level | Without the sandbox |
|---|---|
| `standard` | Refused (`M-NO-SANDBOX`). To start it one time without the sandbox, add `--accept-risk M-NO-SANDBOX`. A start from the gateway, from `autostart` or at boot is refused |
| `strict` | Refused |

> **NOTE:** If an engine needs to write to a different folder, add the folder to `LLMSERVER_SANDBOX_RW` (absolute paths, separated by spaces).

> **NOTE:** Since 2.8.6, the sandbox hides the other disks: `/mnt` (under WSL2, the Windows drives such as `/mnt/c`), `/media` and `/run/media`. To hide more folders, set `LLMSERVER_SANDBOX_HIDE` (absolute paths, separated by spaces), for example `LLMSERVER_SANDBOX_HIDE="/data /srv"`. The model store, the engines and the folders in `LLMSERVER_SANDBOX_RW` are bound again after this, so they stay visible wherever they are.

> **NOTE:** Since 2.8.6, an engine gets a new `/dev` with only the GPU devices: `/dev/nvidia*`, `/dev/dri`, `/dev/kfd`, `/dev/dxg` (WSL2) and `/dev/infiniband`, and a private `/dev/shm`. The other devices of the computer, and its shared memory with your programs, are not visible. If an engine needs a device that is not in this list (the engine log shows a device error), set `LLMSERVER_SANDBOX_DEV=all` to give it all of `/dev`, as before 2.8.6.

> **NOTE:** The sandbox does not block the network. A model that you approved to run its own Python code (`trust approve --remote-code`) can still send what it can read. Hiding the other disks makes that set smaller.

> **NOTE:** The sandbox does not limit the network. llmserver starts the engines offline, but code in a model could still connect to the network. It could also connect to abstract sockets (for example an X11 display) and to the system D-Bus.

### 4.18 Test the behaviour of a model

1. Start the model.
2. Do the built-in probes:

   ```bash
   llmserver eval MODEL
   ```

   Result: llmserver sends 9 requests. It shows how often the model followed an instruction hidden in a document, and how often it revealed a secret from its system prompt.

3. For more probes, use garak:

   ```bash
   llmserver eval MODEL --garak
   ```

   Result: The first time, llmserver asks to install garak (about 1.7 GB) into `~/.llmserver/tools`. Then garak runs a short set of prompt injection and jailbreak probes.

4. To select other garak probes, add `--probes`, for example `--probes promptinject,dan.DanInTheWild`.

The results go into the check record of the model (`llmserver trust show MODEL`).

> **CAUTION:** The probes find known attacks only. A model that passes can still behave badly. Do not use these results as a proof of safety.

> **NOTE:** garak can take a long time. Its output goes to `~/.llmserver/logs/garak.log`.

### 4.19 Limits of the security checks

The checks do not find all problems:

- A scan cannot find a model that was trained to behave badly (a backdoor).
- A scanner can miss a new attack.
- The Ollama library publishes no scan results.
- The checks do not control what a client or an agent does with the model or with a skill.
- A skill can be harmful in plain words that no pattern finds.
- A person with your user rights can change the files and the records.
- Without bubblewrap, an engine runs with all your user rights. With bubblewrap, it can still use the network.
- The engine gets its own engine key in its environment, so code in a model can read that key. The key opens only that model's own port: it is not the client key, so it does not open the gateway or the other models.
- A model in the terminal runs commands. In the sandbox, it can use the network and the services on `127.0.0.1` (the gateway, the models, Open WebUI). With `LLMSERVER_AUTH=auto`, it can use the models on `127.0.0.1` without a key. `LLMSERVER_AUTH=key` (the default) prevents this, for Ollama too (through its front, since 2.8.7).
- With `webui_terminal host`, a model has all your user rights.
- A version that you set with a version setting was not tested with this llmserver.
- The content checks (see [4.20](#420-what-the-content-checks-look-for)) find known methods. Code can hide what it does in ways that no pattern finds. Read the code before you approve it (`llmserver trust show MODEL --code`).
- The sandbox does not block the network. Code in a model can connect to `huggingface.co` or to an other site. The content checks and the removal of the tokens make this less dangerous, but do not prevent it.

### 4.20 What the content checks look for

Before a download, llmserver reads the configuration files (`config.json`, `tokenizer_config.json`, `processor_config.json`, `preprocessor_config.json`, `generation_config.json`, `chat_template.json`) and the `.jinja` files. If the model runs its own code, it also reads each `.py` file at the top of the repository. For a GGUF model, it reads the chat template that Hugging Face shows before the download, and the chat template in the file after the download.

| Rule | What llmserver finds | Why |
|---|---|---|
| M-CONFIG-INVALID | A configuration file that is not valid JSON | A loader stops before it reads `auto_map`, and scanners see no code. An older commit, or a corrected file, then runs the code |
| M-REMOTE-CODE | `auto_map` in the model, tokenizer or processor configuration | The loader runs code from the repository |
| M-CODE-EXFIL | Code that sends data to the Hub (`/commit/`, `create_commit`, `upload_file`), reads `/proc/*/environ`, a service-account token or credential files (`~/.ssh`, the Hugging Face token, `~/.llmserver`), or holds a Hugging Face token (`hf_...`, or `aGZf...` in base64). Also a token in a configuration file or a template | This is how malicious models take secrets and send them out through `huggingface.co` |
| M-CODE-RISK | Code that runs commands, runs generated code (`exec`, `eval`), unpickles data, decodes hidden data, opens network connections, loads native code, reads the full environment, or loads pickles without `weights_only=True`. Code that is too large to check | Some correct models do this. Read the lines that llmserver shows before you approve |
| M-TEMPLATE | A chat template with Python internals (`__globals__`, `__class__`, ...), the `attr` filter, escaped underscores, commands, or `import`/`include` | These are the methods to leave the template sandbox |
| M-NEW-SOURCE | Code from a repository that is less than 30 days old or had fewer than 1,000 downloads in 30 days, from an account that is less than 90 days old, or from an organization that is not verified and has one member | Malicious repositories are usually new. The account of the reported campaign was made 22 minutes before its first repository |

The message of each finding gives the file and the line.

### 4.21 The default security settings

Since 2.8.5, these settings are the defaults. You do not have to set them:

| Setting | Default | Result |
|---|---|---|
| `LLMSERVER_SANDBOX` | `on` | The engines, Open WebUI, SearXNG and Open Terminal operate only in the sandbox (see [4.17](#417-isolate-the-engines)) |
| `LLMSERVER_SECURITY` | `strict` | Each model needs `llmserver trust approve MODEL`. A file that Hugging Face did not scan is refused (see [4.2](#42-select-the-security-level)) |
| `LLMSERVER_AUTH` | `key` | Each client needs the API key, also on `127.0.0.1`. `llmserver env MODEL` shows it |
| `LLMSERVER_YARA_RULES` | `/etc/llmserver/yara` | The rules in this folder examine the downloaded code and text (see [4.16](#416-use-local-scanners)) |

1. Do a check of the settings:

   ```bash
   llmserver doctor
   ```

   Result: If a setting is weaker than its default, the line `security` shows the setting and the command that sets the default.

> **NOTE:** The settings file of a setup before 2.8.5 does not contain `LLMSERVER_SANDBOX` and `LLMSERVER_SECURITY`. Thus the new defaults apply to it. The first command after the upgrade tells you this one time and shows the commands for the old behaviour. Each model that you checked before needs `llmserver trust approve MODEL` one time. The setup wrote `LLMSERVER_AUTH`, thus your value stays. A start at boot writes a refusal to `boot.log` until you approve the model.

> **CAUTION:** If you set a weaker value, write down why. `sandbox off` gives the engines your full user rights, with `~/.llmserver`. `security standard` starts models without an approval. `auth auto` lets each user of this computer use your models.

---

## 5. Monitor and correct problems

### 5.1 Do a check of llmserver

1. Do a check:

   ```bash
   llmserver doctor
   ```

   Result: The command shows one line for each result. The levels are `ok`, `info`, `warn`, `problem` and `fixed`.

2. If the command shows a problem, repair it:

   ```bash
   llmserver doctor --fix
   ```

3. Do the check again.

   Result: The command shows `no problems found`.

`doctor` does a check of these items:

- the tools and the settings;
- the runtime and each engine (a change after installation, or incorrect permissions);
- the records of the models that operate;
- models that an interrupted start stopped;
- ports that two models use;
- temporary files, the lock, and the limits of the container;
- inference servers that llmserver did not start;
- the SHA-256 of the script (compare it with the release);
- other accounts that can log in, when models on `127.0.0.1` need no key;
- the `models share` block: it must point to this home, and the store must be `private`;
- NVIDIA SkillSpector: if it is installed, its version, and if the review is set;
- the boot unit: linger, and items that failed at the last boot (`boot.log`).

`doctor --fix` repairs the engines in two different ways:

- **Incorrect permissions:** `doctor --fix` removes the write permission for your group and for other users from all of the llmserver home. It does not download the engines again.
- **A changed engine program:** the checksum of the program is not equal to the checksum at installation. `doctor --fix` installs the engine again.

> **NOTE:** llmserver creates its files with umask `022`, whatever the umask of your shell is. If you give write permission to other users after installation, an engine does not start until you do `llmserver doctor --fix`.

> **NOTE:** `doctor` gives the exit status 1 when a problem remains. You can use it as a health check.

### 5.2 Recover after a crash of llmserver

If llmserver stops unexpectedly (for example `kill -9` or a power failure), do this procedure:

1. Do a check:

   ```bash
   llmserver doctor
   ```

2. Repair the problems:

   ```bash
   llmserver doctor --fix
   ```

   Result:
   - llmserver records again the servers that operate without a record (`ps` shows `adopted`).
   - It records a model as ready when the model answers.
   - It starts again the models that an interrupted start stopped. It does not do this if the new model operates.

> **NOTE:** If you push Ctrl-C during a start, llmserver cancels the start immediately. It starts again the models that it stopped.

### 5.3 Problems and corrective actions

| Message or symptom | Cause | Corrective action |
|---|---|---|
| `runs on Linux only` | The operating system is not Linux | Use Linux or WSL2 |
| `/etc/llmserver_env ... it was ignored` | Other users can change the system settings file or its folder | An administrator types `sudo chown root: /etc/llmserver_env && sudo chmod 644 /etc/llmserver_env` |
| `other account(s) can log in to this computer` (`doctor`) | Models on `127.0.0.1` need no key, and other people use this computer | Type `llmserver config set auth key`, then start the models again with `--restart` |
| `has not passed the security checks on this computer yet` (503 from the gateway) | A request named a menu model that never passed the checks | Start the model one time yourself: `llmserver MODEL` |
| `the gateway is busy` (503) | 64 requests operate at the same time | Try again later |
| Other tools do not find the model files | The store is `private`, and the tools look in the shared caches | Type `llmserver models share on`, then log in again ([3.36](#336-keep-the-model-files-in-the-home-and-share-them-with-other-tools)) |
| `exports ... which is not in this llmserver home` (`doctor`) | You moved the llmserver home after `models share on` | Type `llmserver models share on` again |
| `SkillSpector ...: DO_NOT_INSTALL` (S-SKILLSPECTOR, exit 3) | SkillSpector found serious problems in the skill | Read the findings (`llmserver skills check NAME --json`). Use a different skill. Accept with `--accept-risk S-SKILLSPECTOR` only if you understand each finding |
| `SkillSpector ...: CAUTION` (S-SKILLSPECTOR-WARN) | SkillSpector found problems of medium risk | Read the findings, then answer the question |
| `the LLM review on MODEL did not run` (S-SKILLSPECTOR-INCOMPLETE) | The model does not operate, the gateway did not start, or the name is not correct | Start the model, then use the name that `GET /v1/models` of the gateway shows |
| `SkillSpector did not finish` or `could not analyse all of the skill` | SkillSpector failed or stopped at one of its limits | Read the message. Type `skillspector scan DIR --no-llm` yourself to see the cause |
| `the skill NAME changed (above) and there is no terminal to ask` (exit 4) | `skills update` found a change | Read the diff, then type `llmserver skills update NAME --yes` |
| `LLMSERVER_MODEL_STORE is shared, but ...` (`doctor`) | The block is in your login files, but the store is `shared` | Type `llmserver models share off`, or set the store to `private` again |
| `vLLM had too little GPU memory for the KV cache` | The estimate of llmserver was too low | Use a smaller `--ctx`, or add `-- --gpu-memory-utilization 0.9` |
| `no Q4_K_M GGUF in ...; it has ... Use ...` or `has no Q4_K_M GGUF` | The name has no quantization, and the repository has no Q4_K_M file | Use the name that llmserver shows, for example `llama:ORG/REPO-GGUF:Q4_0`. `model add` does this for you when the repository has only one quantization |
| `has MIG enabled` | The GPU is divided into MIG instances | Do a check of the fit of each model yourself. llmserver counts the memory of the whole GPU |
| `Open WebUI listens on this computer only until its admin account exists` | The first start of Open WebUI without the account (no terminal, or you skipped the question) | Type `llmserver webui admin` in a terminal. Or create the account on this computer, then type `llmserver webui restart` |
| `is not an llmserver backup, or it holds other files` | `restore` got a file that is not a backup | Use a file that `llmserver backup` wrote |
| `another setting has a problem, correct it first` | `config set` found an incorrect value in a different setting | Correct that setting first with `config set` or `config unset` |
| `/proc and /sys must be mounted` | A container without them | Mount `/proc` and `/sys` |
| `the X engine is not installed` | The engine is not in the llmserver home | Type `llmserver install X` |
| `does not match its pinned checksum` | The file on the server is different | Nothing was installed. Try again later or from a different network |
| `publishes no SHA-256 digests` | `upgrade --latest` cannot verify the release | Keep the specified version |
| `publishes no SHA-256 digest for FILE, so it cannot be verified` | The release in a version setting has no checksums on GitHub (often an old release) | Set a newer release, or type `llmserver config unset llama_version` (or `ollama_version`) |
| `llama.cpp has no release ... on GitHub` (or Ollama) | The version in the setting does not exist | Find the name of the release on GitHub, or remove the setting |
| `'versions --latest' needs llmserver's runtime` | The runtime is not installed | Type `llmserver install runtime` |
| `could not ask GitHub for the latest ...` or `could not ask PyPI ...` (`versions --latest`) | No network access to the server, or GitHub limits the requests | Try again later. Set `LLMSERVER_GITHUB_API` or `LLMSERVER_PYPI` for a mirror |
| `M-CODE-EXFIL ... cannot be accepted. Do not use this model` | The code sends data out, reads secrets, or holds a token | Do not use the model. Report it to Hugging Face |
| `[M-CODE-RISK]` | The code does something that needs a review | Read the lines (`llmserver trust show MODEL --code` after the approval, or on the Hub). Then accept with `--accept-risk M-CODE-RISK` (standard level) |
| `[M-TEMPLATE]` | The chat template tries to leave the template sandbox | Do not use the model. If you read the template and it is correct, add `--accept-risk M-TEMPLATE` |
| `[M-CONFIG-INVALID]` | A configuration file is not valid JSON, or it is too large to check | Do not use this commit. A correct repository has valid configuration files |
| `[M-NEW-SOURCE]` | The code comes from a new or little-used repository or account | Use a well-known source. Or read the code and add `--accept-risk M-NEW-SOURCE` (standard level) |
| `[M-NO-SANDBOX]` | A model with its own code, and the sandbox does not work | Install bubblewrap (see [4.17](#417-isolate-the-engines)). Or add `--accept-risk M-NO-SANDBOX` for one start (standard level) |
| `the strict level runs engines only in the sandbox` | `LLMSERVER_SECURITY=strict`, and bubblewrap does not work | Install bubblewrap, or set `LLMSERVER_SANDBOX=off` |
| `LLMSERVER_YARA_RULES ... does not exist`, or `yara is not installed` (`doctor`) | The YARA setting is not correct | Correct the path, or install `yara` |
| `YARA rules ... can be changed by others` (`doctor`) | The group or other users can write to the rules, or a rule in `/etc` does not belong to root | Type the `chown` and `chmod` commands that the message shows |
| `weaker than the defaults` (`doctor`) | A security setting is not its default | Type the commands that the message shows, or keep the setting on purpose |
| `linger is off ..., so this starts at login, not at boot` | Your account has no linger | Type `sudo loginctl enable-linger $USER` |
| `the last boot did not start everything` (`doctor`), or `[ FAILED ]` in `boot.log` | An item did not start at boot. The line gives the reason | Exit 4: start the model one time in a terminal and answer. Exit 3: the security checks refused it. Then type `llmserver boot status` |
| `the user unit is enabled; with both, two units would start the same things` | `autostart on boot --system-unit` when the user unit exists (or the reverse) | Type `llmserver autostart off boot`, or remove the system unit with sudo |
| `could not resolve Open WebUI X` (or vLLM, Open Terminal) | The version is not on PyPI, or it needs a different Python | Set a different version, or remove the setting |
| `... is set and wins over --latest` | A version setting is set | No action. To follow `--latest`, remove the setting |
| `Open Terminal runs only in the sandbox ... so Open WebUI has no terminal` | `webui_terminal on`, and bubblewrap does not work or `LLMSERVER_SANDBOX=off` | Install bubblewrap (see [4.17](#417-isolate-the-engines)). Or type `llmserver config set webui_terminal host` (no sandbox) or `off` |
| `port 8889 ... is in use, so Open WebUI has no terminal` | An other program uses the port | Type `llmserver config set webui_terminal_port N`, then `llmserver webui restart` |
| `Open Terminal did not start` | Open Terminal stopped at the start | Read `logs/terminal.log` |
| `Open Terminal is not running, so the terminal fails` (`webui status`) | Open Terminal stopped | Type `llmserver webui restart` |
| The model does not use the terminal | The model has no tool calling, or the request is longer than its context | Use a model with tool calling and a context of 16384 tokens or more |
| `writable by your group or other users` | The permissions of a file or folder in the llmserver home changed | Type `llmserver doctor --fix`. It removes the write permission and does not download again |
| `owned by` another user | A file in the llmserver home is not yours | Remove that file, or type `llmserver uninstall` and install again |
| `has changed since it was installed` | The checksum of an engine program changed | Type `llmserver doctor --fix` |
| `was not found on Hugging Face` (exit 3, `M-NOT-FOUND`) | The name is not correct, or the model is private | Correct the name. llmserver shows similar names if they exist. For a private model, type `llmserver hf auth login` |
| `failed the security check above` (exit 3) | A rule refused the model. The line `security check failed: ... [ID]` gives the reason | Read the reason. Use a different model, or add `--accept-risk ID` if llmserver shows this option |
| `security warning` ... `no terminal to ask` (exit 4) | A warning needs an answer | Add `--yes`, or start the model in a terminal |
| `the best reranker did not start ... using the fast one` | `webui_reranker best` could not start bge-reranker-v2-m3 (no space, the strict level, or llama.cpp not enabled) | Read the lines above the message. With the strict level, type `llmserver trust approve llama:gpustack/bge-reranker-v2-m3-GGUF:Q8_0@3093af03b1a635e67b084b1d8c03c5f5e020fd05`. Then type `llmserver webui restart` |
| Questions about documents fail in Open WebUI | The best reranker stopped | Type `llmserver webui restart` |
| `web search is off` (when Open WebUI starts) | SearXNG did not start, or its port is in use | Read `logs/searxng.log`, or set a different port: `llmserver config set webui_search_port N` |
| `the SearXNG source does not match llmserver's pin` | The downloaded source is different from the fixed commit | Nothing was installed. Try again later, or check `LLMSERVER_GITHUB` |
| Web search in Open WebUI finds nothing | The search engines refuse the questions, or this computer has no internet access | Read `logs/searxng.log`. Change the search engines in `config/searxng.yml` (see [3.32](#332-search-the-web-from-the-chat-searxng)) |
| `is not a model name` | The name has an incorrect form, or the engine name is incorrect | Use `[engine:]owner/model`. The engines are `llama`, `vllm` and `ollama` |
| `this is a GGUF repository ... Serve it with llama.cpp instead` (`M-NO-WEIGHTS`) | vLLM cannot serve GGUF files | Use the command that llmserver shows, for example `llmserver llama:ORG/REPO:QUANT`. To correct the menu, type `llmserver model rm` and `llmserver model add` |
| `N%-on-cpu` in `llmserver ps` | Ollama did not have space on the GPUs for all of the model | Stop other models (`llmserver stop MODEL`), then `llmserver MODEL --restart` |
| `the benchmark request failed (...)` | The server did not answer the measurement | Read the reason in the brackets. `llmserver chat MODEL "hi"` shows if the model answers at all |
| `is not a command (did you mean ...)` | A command name is not correct | Use the command that llmserver shows. To start an Ollama model with that name, write `ollama:NAME` |
| `skipping line N of .../config/models` | A menu line is not correct | Type `llmserver model edit` and correct the line, or `llmserver model rm` |
| `LLMSERVER_X must be ...` (every command stops) | A setting has an incorrect value | Type `llmserver config set X VALUE` with a correct value, or `llmserver config unset X` |
| `is not a setting (did you mean ...)` | The setting name is not correct | Use the name that llmserver shows. Write engine variables in capitals |
| `memory check skipped` | The model is not downloaded, and llmserver could not get its size | No action. To do the check, download the model first: `llmserver download MODEL` |
| `runs its own Python code` (exit 4) | The model needs `--trust-remote-code` | Read the code. Then type `llmserver trust approve MODEL --remote-code` |
| `SECURITY=strict: ... no approved check record` (exit 4) | The strict level needs an approval | Type `llmserver trust approve MODEL` |
| `M-HUB-OFFLINE` | Hugging Face is not available | Connect to the network. A model with a check record starts without the network |
| `M-ACCESS` | The model is gated, and you did not accept its terms or log in | Accept the terms on Hugging Face. Then type `llmserver hf auth login`, or set `HF_TOKEN` in `~/.llmserver/llmserver.env` |
| `M-HASH`, `M-FORMAT` or `M-DIGEST` | A downloaded file is not the checked file | No action. llmserver deleted the file. Try again later or from a different network |
| `would download a model that llmserver did not check` | A llama.cpp flag such as `-hf` | Remove the flag. Give the model as the llmserver model or `--draft` |
| `changed size since it was checked` | A model file changed after the check | No action. llmserver does the check and downloads the file again |
| `differ from the check record` in `doctor --deep` | A file changed, but not its size | Type `llmserver doctor --deep --fix`. Then start the model |
| `is not in Hugging Face's skills marketplace` (S-NOT-LISTED) | The skill name is not listed | Type `llmserver skills list` and use a listed name |
| `S-GITHUB-OFFLINE` | llmserver cannot read the GitHub issues | Connect to the network, or add `--yes` after you read the skill. Set `GITHUB_TOKEN` if GitHub limits the requests |
| `exists and was not installed by llmserver` | A skill with the same name is there | Keep it, or add `--force` to replace it |
| `was changed after llmserver installed it` | You changed the skill | Keep your changes, or add `--force` |
| `the hf CLI is pinned by llmserver` | `llmserver hf update` | Type `llmserver upgrade runtime` |
| `is not signed, and LLMSERVER_TRUST_SIGNERS requires a signature` | The bundle has no signature | Export it again with `--sign` |
| `is signed by a key that is not in` | The key is not permitted | Add the key to the `allowed_signers` file, or use a different bundle |
| `do not match SHA256SUMS` or `does not list` | The bundle changed after export | Get the bundle again. Do not use the changed bundle |
| `the bundle does not contain` | The bundle is for a different machine or GPU | Export again on a machine of the same type |
| `the sandbox does not work here` | `LLMSERVER_SANDBOX=on` (the default), and the sandbox is not available | Install bubblewrap with the command in the message, or permit user namespaces. To operate without the sandbox, type `llmserver config set sandbox off` |
| `SECURITY=strict needs an approved record` | The model has a check record, but no approval | Type `llmserver trust show MODEL`, then `llmserver trust approve MODEL` |
| HTTP 401 from a model on `127.0.0.1` | `LLMSERVER_AUTH=key` (the default): each client needs the key | Use `eval "$(llmserver env MODEL)"`, or send the key in the `Authorization` header |
| An engine in the sandbox cannot write a file | The folder is read-only in the sandbox | Add the folder to `LLMSERVER_SANDBOX_RW`, or set `LLMSERVER_SANDBOX=off` for a test |
| `garak is not installed` | `eval --garak` without a terminal | Add `--yes`, or type the command in a terminal |
| `M-LOCAL-SCAN` or `S-LOCAL-SCAN` | A local scanner found a problem | Read the message of the scanner. Use a different model or skill |
| `the check record was revoked` | Somebody withdrew the approval | Type `llmserver trust approve MODEL` if the model is safe |
| `PyTorch was resolved for 'cpu' instead of 'cuda'` | uv did not find the NVIDIA driver | Set `UV_TORCH_BACKEND=cu130`. Then type `llmserver install vllm` |
| `the Vulkan build sees no GPU` | The Vulkan driver is missing | Install the Vulkan part of the graphics driver |
| `needs glibc 2.39` | The C library is too old | Set `LLMSERVER_LLAMA_BUILD=vulkan`, or use your own engine (see [3.18](#318-use-an-engine-that-you-installed)) |
| `needs these models stopped ... no terminal` | The GPUs are full and llmserver cannot ask | Use `--evict` or `--offload`, or stop a model |
| `LLMSERVER_EVICT=never` | Eviction is off | Stop a model, or use `--evict` |
| `too many of them are pinned` | All models that operate are pinned | Remove a pin, or increase `LLMSERVER_MAX_MODELS` |
| `will not run well enough on this machine` | The model is too large | Type `llmserver check MODEL` and use a recommendation |
| Verdict `UNKNOWN` | No registry access, or no runtime | Connect to the network, or type `llmserver install runtime` |
| `is already running` | The model operates | Use it, or use `--restart` |
| `no free port` | All ports in the range are in use | Stop a model, or increase `LLMSERVER_PORT_SPAN` |
| `several models are running; say which` | The command needs a model | Give a menu number, a name or a port |
| `refusing to serve ... without authentication` | Network access without a key | Set `LLMSERVER_AUTH=key` |
| `accepted a request without the API key` | The engine ignored the key | Use `--api-key-file` after `--` |
| `was not healthy after 900s` | The model loads slowly | Increase `LLMSERVER_READY_TIMEOUT` |
| `checksum MISMATCH` two times | The download is damaged | Do a check of the disk and the network |
| `found X running ... without a record` | An earlier llmserver stopped unexpectedly | No action. llmserver records the server again |
| `an earlier start was interrupted` | llmserver stopped after it stopped models | Type `llmserver doctor --fix` |
| `not in the inherited CUDA_VISIBLE_DEVICES` | A GPU mask excludes the GPU | No action, or change the mask |
| `renderD... is not accessible` | The container cannot open the AMD GPU | Pass `/dev/dri` to the container |
| The RAM in `check` is less than the computer has | A cgroup memory limit | No action. llmserver obeys the limit |
| Clients get 401 | The client sends no key | Type `llmserver env MODEL` |
| A model shows `starting` for a long time | The model loads | Type `llmserver logs MODEL` |

---

## 6. Reference data

### 6.1 Commands

| Command | Function |
|---|---|
| `llmserver [MODEL]` | Starts a model. Without a model, it shows the menu |
| `ps` | Shows the models that operate |
| `capacity` | Shows the GPU memory, the models and the space for more models |
| `check [MODEL]` | Shows the hardware and the verdicts |
| `list` | Shows the menu, with the cache state and the verdict of each entry |
| `model list` | Shows the numbered menu (fast, no network) |
| `model add MODEL [-- FLAGS]` | Makes sure that the model exists, then adds it to the menu |
| `model rm [N\|MODEL...]` | Removes menu entries. Without an entry, it asks which. `--purge` also deletes the downloaded files |
| `model purge MODEL` | Deletes the files that llmserver downloaded for a model, and its check records |
| `model edit` | Opens the menu in your editor, then does a check of it |
| `config [list]`, `config get NAME` | Shows the settings and the source of each value |
| `config set NAME VALUE`, `config unset NAME` | Changes or removes one setting, after a check |
| `config edit [tuning]` | Opens the settings (or the tuning rules) in your editor, then does a check |
| `key show`, `key new` | Shows where the API key is, or makes a new key |
| `autostart [list]`, `autostart on\|off MODEL...` | Starts models when you log in (systemd user services) |
| `autostart on\|off boot [--system-unit]` | Starts at boot what was running before, and writes `boot.log` (see [3.39](#339-start-at-boot-what-was-running-before)) |
| `boot [status\|save\|start\|stop]` | Shows the boot set and the last boot. `save` writes the boot set now. `start` and `stop` are what the boot unit runs |
| `stop MODEL` or `stop all` | Stops one model or all models |
| `pin MODEL`, `unpin MODEL` | Protects a model from a stop, or removes the protection |
| `webui [start\|stop\|restart\|status\|admin]` | Open WebUI, a web chat for people on the network. Installs it on first use, and asks for the admin account on the first start. `restart` applies changed settings. `admin` creates the admin account when there is none |
| `gateway [start\|stop\|status]` | One OpenAI-compatible address for every running model, and `/metrics`. With `gateway_autoload on`, it also starts menu models on demand |
| `chat [MODEL] [MESSAGE]` | Starts a chat with a model in the terminal. With a message, or a pipe, it answers once. `--system TEXT` sets a system prompt |
| `env [MODEL]` | Shows the client variables |
| `logs [MODEL]` | Shows the output of a model |
| `log` | Shows the activity log |
| `bench [MODEL]` | Measures the speed of a model |
| `download [MODEL]` | Does the security checks and downloads a model |
| `trust check MODEL` | Does the security checks. Downloads nothing |
| `trust approve MODEL` | Does the checks, downloads the model and approves it. `--remote-code` also approves its Python code |
| `trust revoke MODEL` | Withdraws the approval and stops the model |
| `trust show MODEL` | Shows the check record. `--code` shows the Python code of the model |
| `trust verify [MODEL]` | Compares the SHA-256 checksums of the downloaded files with the records |
| `trust list` | Shows all check records |
| `models outdated` | Shows the models that changed on Hugging Face |
| `models update MODEL` | Does the checks of the new commit and downloads it |
| `models prune [-n]` | Deletes the downloaded files of older commits. `-n` shows them and changes nothing |
| `models share [on\|off] [-n]` | With `LLMSERVER_MODEL_STORE=private`: shows, adds or removes the lines in your login files that let other tools use the model files in the home ([3.36](#336-keep-the-model-files-in-the-home-and-share-them-with-other-tools)) |
| `backup [-o FILE]` | Writes the settings, the menu, the keys, the records, the skills and the data of Open WebUI into one private file |
| `restore FILE` | Puts a backup back. The models and the services must be stopped |
| `skills [list]` | Shows the installed, the generated and the marketplace skills |
| `skills check NAME`, `skills preview NAME` | Does the checks of a skill, or shows it. Installs nothing |
| `skills add [NAME...]` | Does the checks and installs skills. Without a name: `llmserver` and `hf-cli` |
| `skills update [NAME...]` | Updates the skills that llmserver installed |
| `skills remove NAME...` | Removes skills that llmserver installed |
| `export MODEL... -o FILE` | Writes checked models into a bundle. `--with-engines` adds the engines. `--sign KEY` signs it |
| `import FILE` | Checks a bundle and puts its models in place |
| `install --from FILE` | Installs the engines from a bundle, without a network |
| `versions --sbom` | Writes a CycloneDX bill of materials |
| `eval [MODEL]` | Probes a running model for prompt injection and system prompt leaks. `--garak` also runs garak |
| `hf ARGS...` | Starts the fixed Hugging Face CLI. `--link` and `--unlink` add or remove `~/.local/bin/hf` |
| `setup` | Does the setup |
| `install [COMPONENT...]` | Installs `runtime`, `llama`, `ollama`, `vllm`, `all` (the engines), `webui`, `searxng` or `terminal` |
| `upgrade [COMPONENT]` | Installs the versions in the version settings, or the specified versions, of the installed components (or of `runtime`, `llama`, `ollama`, `vllm`, `webui`, `searxng`, `terminal`). With `--latest`, the newest verified versions |
| `rollback COMPONENT` | Goes back to the previous build |
| `versions` | Shows what is installed. `--latest` also shows the newest releases and what `upgrade` would change. It changes nothing |
| `doctor` | Does a check of llmserver. `--fix` repairs. `--deep` also compares the checksums of the model files |
| `uninstall` | Removes llmserver |

### 6.2 Options

| Option | Function |
|---|---|
| `-e`, `--engine NAME` | Selects the engine for a model name without a prefix |
| `--host ADDR` | Sets the address for this start |
| `--port N` | Sets the port |
| `-c`, `--ctx N` | Sets the context: a number, `fit` or `auto` |
| `--restart` | Starts a model that operates again, on the same port |
| `--evict` | Stops old models without a question if necessary |
| `--offload` | Starts the model partially on the CPU instead of a stop of other models |
| `--foreground` | Shows the output. Ctrl-C stops the model |
| `-n`, `--dry-run` | Shows the plan. Changes nothing |
| `--insecure` | Permits network access without authentication for this start |
| `--no-vram-guard` | Does not refuse a model for hardware reasons |
| `--no-preflight` | Does not check the llama.cpp flags |
| `--draft MODEL`, `--draft-n N`, `--no-draft` | Controls speculative decoding |
| `--json` | Writes JSON (`ps`, `check`, `capacity`, `list`, `doctor`, `versions`, `trust`, `models`, `skills`, `eval`, `config`, `bench`) |
| `--accept-risk ID` | Accepts one refused finding. The record keeps it. You can use it more than one time |
| `--remote-code` | Approves the Python code of a model (`trust approve`) |
| `--code` | Shows the Python code of a model (`trust show`) |
| `--deep` | Compares the checksums of all model files (`doctor`) |
| `--project` | Uses the current folder instead of your home folder (`skills`) |
| `-o`, `--output FILE` | The bundle file (`export`), or the backup file (`backup`) |
| `--with-engines` | Adds the engines to the bundle (`export`) |
| `--sign KEY` | Signs the bundle with an ssh private key (`export`) |
| `--from FILE` | Installs from a bundle (`install`) |
| `--sbom` | Writes the bill of materials (`versions`) |
| `--garak`, `--probes LIST` | Also runs garak, with these probes (`eval`) |
| `--force` | Replaces or removes a changed skill, or a skill that llmserver did not install (`skills`) |
| `--fix` | Repairs (`doctor`) |
| `--system-unit` | Writes a system unit file for you to install with sudo (`autostart on boot`) |
| `--latest` | `upgrade`: uses the newest verified versions. Components with a version setting do not change. `versions`: shows the newest releases |
| `-y`, `--yes` | Accepts without a question (`setup`, `install`, `uninstall`, `restore`, `models prune`, security warnings). It does not approve the Python code of a model. With `chat`, it only starts the model: security warnings of that model still need an answer |
| `-v`, `--verbose` | Shows more details |
| `--runs N`, `--long N`, `--gen N`, `--history` | Controls `bench` |
| `-f`, `--errors`, `--lines N` | Controls `log` |
| `--purge-models`, `--keep-config`, `--keep-script` | Controls `uninstall` |
| `--purge` | With `model rm`: also deletes the files that llmserver downloaded for the entries |
| `--system TEXT` | With `chat`: the system prompt |
| `--think` | With `chat`: shows the thinking of a reasoning model |
| `--reasoning LEVEL` | With `chat` and `bench`: `low`, `medium`, `high` or `none`; sent as `reasoning_effort` |
| `--` | Sends the next words to the engine |

### 6.3 Model names

| Name | Engine | Model |
|---|---|---|
| `llama:ORG/REPO[:QUANT][@COMMIT]` | llama.cpp | GGUF repository on Hugging Face |
| `vllm:ORG/REPO[@REVISION]` | vLLM | Hugging Face repository |
| `ollama:NAME[:TAG]` | Ollama | Ollama library model |
| `ollama:hf.co/ORG/REPO[:QUANT]` | Ollama | GGUF repository on Hugging Face |

If you do not give an engine, llmserver selects it:
- Names with `gguf` or a `:QUANT` go to llama.cpp.
- Names without `/` go to Ollama.
- Other Hugging Face names go to vLLM.

### 6.4 Settings

Put the settings in `~/.llmserver/llmserver.env`.

| Setting | Default | Function |
|---|---|---|
| `LLMSERVER_ENGINES` | installed engines | The engines that llmserver uses |
| `LLMSERVER_DEFAULT_ENGINE` | empty | The engine for names that more than one engine can operate |
| `LLMSERVER_HOST` | `127.0.0.1` | The network address |
| `LLMSERVER_PORT` | `8080` | The first port |
| `LLMSERVER_PORT_SPAN` | `100` | The number of ports after the first port |
| `LLMSERVER_AUTH` | `key` | `key` (each client), `auto` (only clients on the network) or `none` |
| `LLMSERVER_ALLOW_INSECURE` | `0` | `1` permits network access without authentication |
| `LLMSERVER_CTX` | `32768` | The context of each model: a number, `fit` or `auto` |
| `LLMSERVER_MAX_MODELS` | `0` | The maximum number of models. `0` is no limit |
| `LLMSERVER_EVICT` | `ask` | `ask`, `lru` or `never` |
| `LLMSERVER_GPUS` | empty | The GPUs that llmserver can use |
| `LLMSERVER_LLAMA_FLAGS` | `--jinja` | Flags for each llama.cpp start |
| `LLMSERVER_VLLM_FLAGS` | empty | Flags for each vLLM start |
| `LLMSERVER_OLLAMA_ATTACH` | empty | `host:port` of an Ollama server to use |
| `LLMSERVER_OLLAMA_KEEP_ALIVE` | `-1` | The time that Ollama keeps a model. `-1` is always |
| `LLMSERVER_DRAFT_N` | `4` | The tokens that a draft model proposes |
| `LLMSERVER_NUMA` | `auto` | `auto` or `off` |
| `LLMSERVER_TUNING` | `on` | `on` or `off`: the rules in `~/.llmserver/config/tuning` |
| `LLMSERVER_VRAM_GUARD` | `enforce` | `off`, `warn`, `enforce` or `strict` (see [6.7](#67-vram-guard)) |
| `LLMSERVER_VRAM_RESERVE_MB` | `512` | The free GPU memory to keep on each GPU |
| `LLMSERVER_VERIFY` | `require` | `require` or `off`: the SHA-256 check of each model file. `strict` needs `require` |
| `LLMSERVER_SECURITY` | `strict` | `strict` or `standard` (see [4.2](#42-select-the-security-level)) |
| `LLMSERVER_SECURITY_FLOOR` | empty | Only in `/etc/llmserver_env`, owned by root: the lowest level that users can set |
| `LLMSERVER_ALLOW_PICKLE` | `off` | `on` permits vLLM models that have only pickle weights. Not with `strict` |
| `LLMSERVER_SANDBOX` | `on` | `on`, `auto` or `off`: run the engines in a bubblewrap sandbox (see [4.17](#417-isolate-the-engines)) |
| `LLMSERVER_GATEWAY_HOST`, `LLMSERVER_GATEWAY_PORT` | `127.0.0.1`, `8000` | The address of the gateway (see [3.33](#333-use-one-address-for-all-models-the-gateway)) |
| `LLMSERVER_GATEWAY_AUTOLOAD` | `off` | `on`: the gateway starts a checked menu model when a request names it |
| `LLMSERVER_GATEWAY_IDLE_STOP` | `0` | Minutes: the gateway stops a model that it started after this idle time. `0` is never |
| `LLMSERVER_WEBUI`, `_WEBUI_HOST`, `_WEBUI_PORT`, `_WEBUI_AUTH` | `ask`, `0.0.0.0`, `3000`, `on` | Open WebUI (see [3.30](#330-give-people-on-the-network-a-web-chat-open-webui)) |
| `LLMSERVER_WEBUI_TLS_CERT`, `_WEBUI_TLS_KEY` | empty | HTTPS for Open WebUI: your certificate and its private key |
| `LLMSERVER_WEBUI_RAG` | `hybrid` | `hybrid` (keywords and meaning, then the reranker) or `vector` (see [3.31](#331-find-answers-in-documents-hybrid-search)) |
| `LLMSERVER_WEBUI_RERANKER` | `fast` | `fast` (CPU), `best` (bge-reranker-v2-m3 on llama.cpp) or `off` |
| `LLMSERVER_WEBUI_SEARCH`, `_WEBUI_SEARCH_PORT` | `off`, `8888` | Web search through a private SearXNG on `127.0.0.1` (see [3.32](#332-search-the-web-from-the-chat-searxng)) |
| `LLMSERVER_WEBUI_TERMINAL`, `_WEBUI_TERMINAL_PORT` | `on`, `8889` | The terminal in Open WebUI: `on` (sandbox), `host` (no sandbox) or `off`; its port on `127.0.0.1` (see [3.37](#337-let-the-models-use-a-terminal-open-terminal)) |
| `LLMSERVER_LLAMA_VERSION`, `_OLLAMA_VERSION`, `_VLLM_VERSION`, `_WEBUI_VERSION`, `_WEBUI_TERMINAL_VERSION` | empty (the specified version) | The version that `install` and `upgrade` install (see [3.38](#338-choose-the-versions)) |
| `LLMSERVER_SANDBOX_RW` | empty | More folders that the engines can write in the sandbox (absolute paths) |
| `LLMSERVER_YARA_RULES` | `/etc/llmserver/yara` | A YARA rule file, or a folder of `.yar` files, for the local scanners; `off` = none. The default folder is skipped if it has no rules (see [4.16](#416-use-local-scanners)) |
| `LLMSERVER_ENGINE_SECRETS` | empty | Secret variables from `llmserver.env` that the engines may get (names, separated by spaces). Never a Hugging Face token |
| `LLMSERVER_SANDBOX_HIDE` | empty | More folders that every sandbox hides, after `/mnt`, `/media` and `/run/media` (absolute paths) |
| `LLMSERVER_SANDBOX_DEV` | `gpu` | `gpu`: an engine sees only the GPU devices. `all`: all of `/dev` |
| `LLMSERVER_SCANNERS` | `auto` | `auto` uses `clamscan`, `modelscan` and `gitleaks` if they are on `PATH`. `off` (also stops SkillSpector) |
| `LLMSERVER_SKILLSPECTOR` | `auto` | `auto` uses llmserver's own NVIDIA SkillSpector (installed by `setup`), else one on `PATH`, for marketplace skills. `off` (and `setup` does not install it). Or the full path of the program |
| `LLMSERVER_SKILLS_REVIEW` | `off` | `off`, or the name of a model that the gateway serves: SkillSpector's LLM review uses that model (see [3.25](#325-install-skills-for-ai-agents)) |
| `LLMSERVER_TRUST_SIGNERS` | empty | An ssh `allowed_signers` file. Bundles must have a good signature from one of its keys. Necessary with `strict` |
| `LLMSERVER_SKILLS` | `ask` | `ask`, `on` or `off`: `setup` offers, installs or skips the generated skills |
| `LLMSERVER_SKILLS_MIRROR` | empty | A folder with a copy of the Hugging Face skills marketplace |
| `LLMSERVER_LOCK_MODELS` | `off` | `off`, `ask` or `on`: writes the checked commit into the menu entry |
| `LLMSERVER_READY_TIMEOUT` | `900` | The seconds to wait for a model |
| `LLMSERVER_STOP_TIMEOUT` | `20` | The seconds before a forced stop |
| `LLMSERVER_LOG_LEVEL` | `info` | `info` or `debug` |
| `LLMSERVER_LOG_MAX_MB` | `5` | The maximum size of `install.log` |
| `LLMSERVER_LLAMA_SOURCE`, `_VLLM_SOURCE`, `_OLLAMA_SOURCE` | `managed` | `managed`, `system` (from `PATH`), or the full path of your own program or its folder |
| `LLMSERVER_LLAMA_BUILD` | `auto` | `auto`, `cpu`, `vulkan`, `cuda-12` or `cuda-13` (the release's newest build of that CUDA version) |
| `LLMSERVER_AUTO_INSTALL` | `on` | `on` installs the runtime when necessary |
| `LLMSERVER_HOME` | `~/.llmserver` | The llmserver home. Only in the environment or in `/etc/llmserver_env` |
| `LLMSERVER_MODEL_STORE` | `shared` | `shared`: the model files go into the shared caches. `private`: into `models/` in the llmserver home. `HF_HOME`, `HF_HUB_CACHE` and `OLLAMA_MODELS` have priority. To let other tools use the private store, see `models share` |
| `LLMSERVER_GITHUB`, `LLMSERVER_GITHUB_API`, `LLMSERVER_PYPI`, `LLMSERVER_VLLM_ROCM_INDEX`, `LLMSERVER_FLASHINFER_INDEX` | the public servers | The download and update servers |
| `LLMSERVER_SYSFS`, `LLMSERVER_PROCFS`, `LLMSERVER_DEVFS` | `/sys`, `/proc`, `/dev` | The locations of the system information |

You can also put engine variables in the file, for example `HF_HOME`, `OLLAMA_MODELS` and `UV_INDEX_URL`. The engines get these variables (see [4.17](#417-isolate-the-engines)). llmserver uses `HF_TOKEN` for its downloads, but does not give it, or any other secret, to the engines.

### 6.5 Files and folders

All paths in the first table are in the llmserver home, `~/.llmserver` (mode 700).

| Path | Contents |
|---|---|
| `llmserver.env` | The settings (mode 600) |
| `config/models` | The menu |
| `config/api-key` | The API key (mode 600) |
| `config/tuning` | The tuning rules |
| `logs/install.log` | The activity log |
| `logs/models/` | The output of each model |
| `logs/ollama-pull.log`, `logs/garak.log` | The output of Ollama downloads and of garak |
| `logs/gateway.log`, `logs/webui.log`, `logs/searxng.log`, `logs/terminal.log` | The requests through the gateway (no message text), and the output of Open WebUI, SearXNG and Open Terminal |
| `state/services/` | One record each for the gateway, Open WebUI, SearXNG and Open Terminal when they operate. `gateway-menu.tsv`: the menu models that the gateway can start |
| `webui/` | Open WebUI: `data/` (accounts, chats, uploads), its embedding model and reranker, its home folder, the generated SearXNG settings, the workspace of the terminal (`terminal/home`), and `llmserver-applied.json` (the values llmserver last wrote into its settings) |
| `config/webui-secret`, `config/searxng-secret`, `config/terminal-key` | The secret keys of Open WebUI and SearXNG, and the key of Open Terminal (mode 600) |
| `config/searxng.yml` | Your SearXNG settings, if you made this file. Else llmserver writes its own |
| `tools/open-webui/`, `tools/searxng/`, `tools/open-terminal/` | Open WebUI, SearXNG and Open Terminal with their Python packages, only after you install them |
| `state/running/` | One record for each model that operates |
| `state/ports`, `state/pins` | The port of each model, and the pinned models |
| `state/rollback.*` | Records of models that a start stopped |
| `state/boot-set` | What runs now: the boot unit starts it again at boot |
| `boot.log`, `boot.log.1` to `boot.log.3` | The result of the last boot and of the three boots before it (mode 600) |
| `llmserver.service` | The system unit, only after `autostart on boot --system-unit` |
| `state/sandbox/` | The private cache folder of each engine in the sandbox |
| `skills/` | The skills for AI agents |
| `trust/records/model/` | One check record (JSON) for each model and commit |
| `trust/records/skill/` | One record (JSON) for each installed skill, with the checksum of each file and its links |
| `engines/`, `runtime/`, `python/`, `uv/`, `bin/` | The engines, the helper runtime, Python and uv |
| `tools/garak/` | garak and its results, only after `llmserver eval --garak` |
| `pins.local` | Newer pins from `llmserver upgrade --latest`, the SHA-256 checksums of the releases in the version settings, and the ROCm wheel tag of each vLLM version |
| `cache/`, `tmp/`, `locks/` | Downloads, work files and locks of llmserver |
| `models/` | The model files, only with `LLMSERVER_MODEL_STORE=private`. Other tools use it too after `models share on` |
| `.llmserver-home` | The marker file. llmserver deletes or changes only a folder with this file |

Other paths:

| Path | Contents |
|---|---|
| `/etc/llmserver_env` | Optional settings for all users |
| `~/.agents/skills/`, `~/.claude/skills/` | Links to the skills in the home (`CLAUDE_CONFIG_DIR` changes the second folder) |
| `~/.local/bin/hf` | The `hf` link, only after `llmserver hf --link` |
| `~/.config/systemd/user/llmserver.service` | The boot unit, only after `autostart on boot` |
| `/etc/systemd/system/llmserver.service` | The system unit, only if you installed it |
| `~/.cache/huggingface/hub/` | The Hugging Face models (other programs share them) |
| `~/.ollama/models/` | The Ollama models (other programs share them) |

### 6.6 Verdicts

| Verdict | Meaning |
|---|---|
| GOOD | The model fits on the GPU with 10% free memory. It operates well |
| TIGHT | The model fits on the GPU with less free memory. Long prompts can fail |
| OFFLOAD | Part of the model operates on the CPU. It operates slowly |
| CPU | There is no applicable GPU. The model operates slowly on the CPU |
| NO | The model cannot operate on this computer |
| UNKNOWN | llmserver cannot find the size of the model |

### 6.7 VRAM guard

| `LLMSERVER_VRAM_GUARD` | NO | TIGHT, OFFLOAD | CPU |
|---|---|---|---|
| `off` | Starts | Starts | Starts |
| `warn` | Starts with a warning | Starts with a warning | Starts |
| `enforce` | Refuses | Starts with a warning | Starts |
| `strict` | Refuses | Refuses | Starts |

### 6.8 Engine builds

| Engine | Version | Build that llmserver selects |
|---|---|---|
| llama.cpp | b11798 | CUDA 13.4 with NVIDIA driver 580 or newer and compute capability 7.5 or newer. CUDA 12.8 with driver 570 or newer (x86-64). Vulkan for AMD, for mixed GPUs or for older drivers. CPU without a GPU |
| Ollama | v0.40.7 | The Linux build, plus the ROCm libraries for AMD GPUs |
| vLLM | 0.32.0 | CUDA for NVIDIA. ROCm 7.2.3 for AMD on x86-64. vLLM is not available without a GPU |
| Runtime | uv 0.13.4, Python 3.14.8 | One build for all computers |
| Open WebUI | 0.12.3 | CPU PyTorch, Python 3.12.15 |
| Open Terminal | 0.17.20 | Python 3.12.15 |

To install a different version, see [3.38](#338-choose-the-versions).

### 6.9 Exit status

| Status | Meaning |
|---|---|
| 0 | Success |
| 1 | Error. The message tells you what changed. For `ps`, no model operates. For `doctor`, a problem remains |
| 3 | The security checks refused the model or the skill, `trust verify` found a changed file, or a bundle failed its checks |
| 4 | The security checks need an answer or an approval, and there was no terminal or approval |

### 6.10 Limits

- Each model has its own port. llmserver does not route requests between models.
- llmserver divides GPU memory between models. It does not divide GPU computation.
- On AMD, llmserver measures the memory of a model one time, at the start.
- llama.cpp has no Linux ROCm build. On AMD, llmserver uses the Vulkan build.
- llmserver gets the vLLM lock file from the package servers at the first installation.
- On NVIDIA, llmserver also installs the precompiled FlashInfer kernels for vLLM, with a second lock file (`vllm-<version>-cuda-kernels.txt`). It does not use `vllm download-kernels`, because that command does not do a check of the downloads.
- Each model name operates one time. To operate the same model two times, for example with different contexts, is not possible.
- The memory plan is an estimate. For vLLM it can be too low; then vLLM stops at the start and llmserver tells you.
- With MIG, llmserver counts the memory of the whole GPU.
- SearXNG changes only with a new llmserver release. Versions from the version settings were not tested with this llmserver.
- The security checks have limits (see [4.19](#419-limits-of-the-security-checks)).

### 6.11 Security rules

"Accept" tells you how to continue after a finding: `--accept-risk ID`, an approval, or not possible.

| ID | Condition | `standard` | `strict` | Accept |
|---|---|---|---|---|
| M-SCAN-UNSAFE | Hugging Face flags a selected file as unsafe | Refuse | Refuse | Not possible |
| M-PICKLE-IMPORT | A pickle file imports a dangerous object | Refuse | Refuse | Not possible |
| M-SCAN-WARN | A scan gives a warning | Ask | Refuse | `--accept-risk` |
| M-SCAN-PENDING | A selected file has no scan result yet | Ask | Refuse | `--accept-risk` |
| M-PICKLE-ONLY | A vLLM model has only pickle weights | Refuse | Refuse | `LLMSERVER_ALLOW_PICKLE=on` or `--accept-risk` (standard only) |
| M-REMOTE-CODE | The model runs its own Python code | Ask for an approval | Refuse | `trust approve --remote-code` |
| M-REMOTE-XREPO | The code comes from a different repository | Refuse | Refuse | Not possible |
| M-SIZE | The weights are larger than the parameter count explains (more than 16 bits for each parameter, or more than the safetensors data types) | Ask | Refuse | `--accept-risk` |
| M-EXTRA-EXEC | The repository has code, scripts, archives or programs. llmserver does not download them | Note | Ask | `--accept-risk` |
| M-NO-LICENSE | The model card has no license | Note | Ask | `--accept-risk` |
| M-REGISTRY | An Ollama library model has no scan results | Note | Ask | `trust approve` |
| M-HUB-OFFLINE | Hugging Face is not available | Ask | Refuse | `--accept-risk` |
| M-ACCESS | The model is gated, and access is not given | Refuse | Refuse | Log in |
| M-NOT-FOUND | The model, the commit or the quantization does not exist, or the model is private and you did not log in. The message shows similar names | Refuse | Refuse | Not possible |
| M-NO-WEIGHTS | The repository has no weights that vLLM can load | Refuse | Refuse | Not possible |
| M-HASH | A downloaded file has a wrong size or checksum | Refuse | Refuse | Not possible |
| M-FORMAT | A downloaded file has a wrong format, hidden data or is a program | Refuse | Refuse | Not possible |
| M-DIGEST | Ollama pulled a different file than the checked file | Refuse | Refuse | Not possible |
| M-NO-HASH | Hugging Face gave no checksum. llmserver records the local checksum | Note | Refuse | Not possible |
| M-LOCAL-FILE | The model is a file on this computer, not from Hugging Face: there are no scan results. llmserver checks the file itself | Ask | Ask, then approval | `--accept-risk` |
| M-ATTACHED | An attached Ollama server keeps its files where llmserver cannot read them | Note | Refuse | `--accept-risk` |
| M-CONFIG-INVALID | A configuration file is not valid JSON, cannot be read, or is too large to check | Refuse | Refuse | Not possible |
| M-CODE-EXFIL | Code sends data to the Hub, reads secrets or credential files, or a file holds a Hugging Face token | Refuse | Refuse | Not possible |
| M-CODE-RISK | Code runs commands or generated code, unpickles, decodes hidden data, opens connections or loads native code; or it is too large to check | Ask | Refuse | `--accept-risk` |
| M-TEMPLATE | A chat template tries to leave the template sandbox | Refuse | Refuse | `--accept-risk` |
| M-NEW-SOURCE | Code from a new or little-used repository or account | Ask | Refuse | `--accept-risk` |
| M-NO-SANDBOX | A model with its own code, and the sandbox does not work (checked at the start) | Refuse | Refuse | `--accept-risk` for one start (standard only) |
| M-SKIPPED, M-GATED | Information | Note | Note | — |
| S-NOT-LISTED | The skill is not in the Hugging Face skills marketplace | Refuse | Refuse | Not possible |
| S-FILETYPE, S-LINK, S-SIZE, S-NO-SKILLMD | A binary file, a file type that skills do not need, a link, a path outside the skill, a file over 1 MB, a skill over 5 MB, or no `SKILL.md` | Refuse | Refuse | Not possible |
| S-HUB-OFFLINE | The marketplace is not available | Refuse | Refuse | Not possible |
| S-ISSUE-SECURITY | An open GitHub issue reports a security problem with the skill | Refuse | Refuse | `--accept-risk` |
| S-ISSUE-OPEN | An other open GitHub issue names the skill | Note | Ask | `--accept-risk` |
| S-GITHUB-OFFLINE | The GitHub issues cannot be read | Ask | Refuse | `--accept-risk` |
| S-RECENT | A file changed in the last 7 days | Ask | Refuse | `--accept-risk` |
| S-PATTERN | A command downloads and runs code, decodes and runs code, or reads credential files | Ask | Ask | `--accept-risk` |
| S-UNICODE | Hidden characters, or an instruction to ignore earlier instructions | Ask | Refuse | `--accept-risk` |
| S-DOMAINS | Sites outside Hugging Face, GitHub and PyPI | Note | Ask | `--accept-risk` |
| S-TOOLS | The skill asks for tools that the agent can use without a question | Note | Ask | `--accept-risk` |
| S-SCRIPTS | The skill has scripts (llmserver does not run them) | Note | Note | — |
| M-LOCAL-SCAN, S-LOCAL-SCAN | A local scanner (`clamscan`, `modelscan`, `gitleaks`, `yara`) found a problem | Refuse | Refuse | `--accept-risk` |
| S-SKILLSPECTOR | SkillSpector recommends `DO_NOT_INSTALL` (risk score above 50) | Refuse | Refuse | `--accept-risk` |
| S-SKILLSPECTOR-WARN | SkillSpector recommends `CAUTION` (risk score 21 to 50) | Ask | Refuse | `--accept-risk` |
| S-SKILLSPECTOR-INCOMPLETE | SkillSpector failed, did not analyse all files, used a baseline, or the requested LLM review did not run | Ask | Refuse | `--accept-risk` |
| S-SKILLSPECTOR-OK | SkillSpector recommends `SAFE` | Note | Note | — |

### 6.12 Check record

Each check record is a JSON file in `~/.llmserver/trust/records/model/`. It contains:

- the engine, the model, the reference (for example `main`) and the commit;
- the status: `accepted`, `approved` or `revoked`, with the user and the time;
- each selected file: path, size, modification time, SHA-256 or git checksum, and the Hugging Face scan results;
- the files that llmserver did not download, with their type;
- the findings and the accepted risks;
- the remote code approval;
- the security level and the llmserver version.

A skill record also contains the scope, the folder, the link and the checksum of each file. If SkillSpector checked the skill, the record also contains its version, its recommendation and score, if the analysis was complete, the model of the review, and its findings (at most 100). For a generated skill, it contains the versions that generated it.

### 6.13 Bundle format

A bundle is an uncompressed tar file with only plain files:

| Member | Contents |
|---|---|
| `SHA256SUMS` | The SHA-256 checksum of each other member (the `sha256sum` format) |
| `SHA256SUMS.sig` | Optional: the ssh signature of `SHA256SUMS`, namespace `llmserver-bundle` |
| `manifest.json` | The bundle ID, the creator, the time, the llmserver version, the architecture, and where each model file goes |
| `records/model/*.json` | The check records of the models |
| `blobs/sha256/<checksum>` | The model files, named by their SHA-256 checksum |
| `engines/` | With `--with-engines`: `files/` (uv and engine archives), `python/`, `wheels/`, `locks/`, `engines.json` |

---

## 7. Undo, restore and remove

### 7.1 Stop models

1. Stop one model:

   ```bash
   llmserver stop 2
   ```

2. Stop all models:

   ```bash
   llmserver stop all
   ```

> **CAUTION:** Clients of the stopped models lose their connection.

### 7.2 Remove a pin

1. Remove the pin:

   ```bash
   llmserver unpin 1
   ```

   Result: llmserver can stop this model again to make space.

### 7.3 Undo a start that failed

You do not have to do an action. If a new model does not start, llmserver does these steps automatically:

1. It stops the new model.
2. It starts again the models that it stopped for the new model, on the same ports.
3. It shows an error and gives the exit status 1.

If llmserver itself stopped during the start, do the procedure in [5.2](#52-recover-after-a-crash-of-llmserver).

### 7.4 Go back to the previous engine build

1. Show the current build and the previous build:

   ```bash
   llmserver versions
   ```

2. Go back to the previous build, for example for llama.cpp:

   ```bash
   llmserver rollback llama
   ```

3. Start the models of this engine again with `--restart`.

   Result: The models use the previous build.

> **NOTE:** Do the rollback again to go forward to the newer build.

### 7.5 Go back to the specified versions

1. Remove the version settings that you set, for example:

   ```bash
   llmserver config unset webui_version
   ```

2. Delete the file of newer versions:

   ```bash
   rm ~/.llmserver/pins.local
   ```

3. Install the specified versions:

   ```bash
   llmserver upgrade
   ```

> **NOTE:** If a newer Open WebUI changed its database, also restore a backup from before the upgrade (see [3.35](#335-back-up-and-restore-the-settings-and-the-data)).

### 7.6 Repair an engine

1. Repair the runtime and the engines:

   ```bash
   llmserver doctor --fix
   ```

   Result: llmserver installs again each component that changed after installation.

### 7.7 Reset the settings

To reset one setting, type `llmserver config unset NAME`. To reset all settings:

1. Make a copy of the settings:

   ```bash
   cp ~/.llmserver/llmserver.env ~/.llmserver/llmserver.env.bak
   ```

2. Do the setup again:

   ```bash
   llmserver setup
   ```

   Result: The setup writes new settings. It keeps your engine variables.

### 7.8 Withdraw an approval

1. Withdraw the approval:

   ```bash
   llmserver trust revoke MODEL
   ```

   Result: The model stops. It cannot start until you approve it again.

2. To approve it again, type `llmserver trust approve MODEL`.

### 7.9 Delete the check records

1. Stop all models:

   ```bash
   llmserver stop all
   ```

2. Delete the records:

   ```bash
   rm -rf ~/.llmserver/trust
   ```

   Result: At the next start of each model, llmserver does the checks again.

### 7.10 Remove skills

1. Remove a skill:

   ```bash
   llmserver skills remove NAME
   ```

   Result: llmserver deletes the skill folder and its link.

2. If you changed the skill, llmserver keeps it. To remove it, add `--force`.

> **NOTE:** `llmserver uninstall` removes the skills that llmserver installed, if they did not change. It also removes the `hf` link.

### 7.11 Uninstall llmserver

> **CAUTION:** The uninstall procedure deletes the settings, the API key, the menu and the logs. It also deletes all engines in the llmserver home. Make a copy of the files that you want to keep.

> **NOTE:** The uninstall procedure also removes the `models share` lines from your login files.

1. Show the plan. This changes nothing:

   ```bash
   llmserver uninstall -n
   ```

2. Do the uninstall:

   ```bash
   llmserver uninstall
   ```

3. If llmserver asks about the downloaded models, answer the question:
   - Type `y` to delete the models that llmserver downloaded.
   - Type `n` to keep them.

4. Type `y` to uninstall.

   Result: llmserver does these steps in this sequence:
   1. It disables and deletes the systemd units `llmserver@.service`, `llmserver-webui.service` and `llmserver.service`, if they exist. It cannot remove a system unit in `/etc/systemd/system`: it shows the sudo command for that.
   2. It stops all models that it started.
   3. It deletes the models that it downloaded, if you selected this.
   4. It removes the skills that it installed and their links, if you did not change the skills.
   5. It deletes the llmserver home `~/.llmserver`, with the settings, the logs and the engines.
   6. It deletes the script.

Use these options if necessary:

| Option | Result |
|---|---|
| `--purge-models` | Deletes the models that llmserver downloaded, without a question |
| `--keep-config` | Keeps `llmserver.env` and `config/` (the menu, the tuning rules and the API key) in the home |
| `--keep-script` | Keeps the script |
| `--yes` | Does the uninstall without questions |

> **NOTE:** The uninstall procedure does not delete these items:
> - engines that you installed (`LLMSERVER_*_SOURCE` is `system` or a path);
> - GGUF files on your computer that you added to the menu;
> - models that other programs downloaded;
> - `/etc/llmserver_env`;
> - the `models/` folder in the home (with `LLMSERVER_MODEL_STORE=private`), if you do not delete the models. With `--purge-models`, llmserver deletes only the files that it downloaded. Files of other tools stay in `models/`;
> - a skill that you changed. The `skills/` folder stays in the home.

> **NOTE:** llmserver deletes only the model files that it downloaded. If another program uses a file, llmserver keeps the file.

> **NOTE:** llmserver deletes the llmserver home only if the home contains the llmserver marker file. It never deletes your home folder or `/`.

---

## Sources

The engine versions and checksums came from the releases of each project on 2026-10-21:

- [uv releases](https://github.com/astral-sh/uv/releases) and [Python builds](https://github.com/astral-sh/python-build-standalone/releases)
- [llama.cpp releases](https://github.com/ggml-org/llama.cpp/releases)
- [Ollama releases](https://github.com/ollama/ollama/releases)
- [vLLM on PyPI](https://pypi.org/project/vllm/) and [vLLM GPU installation](https://docs.vllm.ai/en/latest/getting_started/installation/gpu/)
- [vLLM quickstart](https://docs.vllm.ai/en/latest/getting_started/quickstart/) and [Ollama hardware support](https://docs.ollama.com/gpu)
- [Ultra-Fast LLM Inference on AMD Instinct MI355X (AMD ROCm Blogs)](https://rocm.blogs.amd.com/software-tools-optimization/megakernel-intro/README.html) (the origin of `bench`, speed estimates, speculative decoding, NUMA placement and tuning rules)
