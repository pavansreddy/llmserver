# llmserver Trust — design for model and skill supply-chain security

Status: **current to 2.8.6.** The next section describes the security model as it stands now. The table lists every release; the implementation notes below it say what was built and how it differs from the original design (sections 1 to 15, kept as written for 1.7.0). The full rule reference is in `document.md` §6.11.

## Current security model (2.8.6)

llmserver is one bash script for one Linux computer, with no Docker, no containers and no sudo. Every artifact it fetches (engines, Python packages, models, skills) is pinned or checked before it is used, and everything that runs untrusted content runs in a bubblewrap sandbox. Since 2.8.5 the safe settings are the defaults: `sandbox on`, `security strict`, `auth key` and YARA rules from `/etc/llmserver/yara`. Weakening one is an explicit `config set`, and `doctor` reports it. The home folder, `~/.llmserver` (mode 700), holds the settings, the API key, the check records and the keys of the add-ons, so keeping it away from model code is a design goal of its own.

### What is protected, and how

| Threat | Controls | Since |
|---|---|---|
| A tampered engine or Python package | Engines pinned to a SHA-256 in the script; Python packages installed with `pip sync --require-hashes` from lock files (trust on first use for vLLM, Open WebUI, Open Terminal, SearXNG and garak, then fixed). Newer or chosen versions: GitHub's published release digests, fetched once into `pins.local`; no digest, no download | 1.6, 2.8.1 |
| A malicious model file (pickle, hidden data, a program) | Hugging Face's five scanners per file; vLLM gets safetensors only (`--load-format safetensors`); pickle-only repos refused; safetensors header must account for the file size; ELF/PE, zip and GGUF magic checks; optional `clamscan`, `modelscan`, `gitleaks`, YARA | 1.7, 1.9, 2.8.4 |
| Model code that runs at load time (`auto_map`, `trust_remote_code`) | Approval per commit; `.py` files downloaded only after approval; `auto_map` read from the model, tokenizer and processor configs; the code is read **before** the download and refused when it exfiltrates (M-CODE-EXFIL, no override) or asked about when it is risky (M-CODE-RISK); new or little-used sources flagged (M-NEW-SOURCE); remote code runs only in the sandbox (M-NO-SANDBOX) | 1.7, 2.8.4 |
| A chat template that escapes its sandbox (SSTI) | Templates in configs, `.jinja` files and GGUF metadata checked before and after the download (M-TEMPLATE) | 2.8.4 |
| A config broken on purpose to hide `auto_map` from loaders and scanners | Refused (M-CONFIG-INVALID) | 2.8.4 |
| A silent upstream change | Every record is locked to a commit; vLLM is served offline at that commit; `models outdated` shows changes, `models update` runs the gate again | 1.7 |
| A file changed after the download | Size and modification time at every start, with a rehash on a new time; `trust verify` and `doctor --deep` rehash everything | 1.7, 2.7.2 |
| Model code or an engine bug reading your secrets | Clean engine environment (allowlist); no token, key, password or `LLMSERVER_*` setting from `llmserver.env` reaches an engine, sandbox or not, and never a Hugging Face token; `HF_TOKEN_PATH=/dev/null`; in the sandbox the home and `~/.llmserver` are empty except the engines and Python, `/proc` shows only the engine's own processes, session sockets are hidden; other disks (`/mnt`, `/media`, `/run/media`, `SANDBOX_HIDE`) are hidden; engines get a fresh `/dev` with only the GPU devices and a private `/dev/shm` | 2.0, 2.7.2, 2.8.4, 2.8.6 |
| A malicious skill for an AI agent | Marketplace only; per-file SHA-256; text files only; pattern, hidden-character and GitHub-issue checks; NVIDIA SkillSpector, installed by llmserver from a pinned commit (content SHA-256, hash-locked packages); a diff and a question on every update; llmserver never runs skill scripts | 1.8, 2.7.4, 2.8.6 |
| Someone on the network, or another account on this computer | Every client needs the API key, also on `127.0.0.1` (`AUTH=key`, the default since 2.8.5; with `AUTH=auto`, only clients on other computers); Ollama, which cannot check a key, is kept off the network; the gateway refuses the network with `AUTH=none`; Open WebUI's first account is made from the terminal before it listens, or it stays on loopback until one exists | 2.6, 2.7.2, 2.7.5, 2.8.5 |
| Models in the web chat's terminal | Open Terminal in the sandbox with its own workspace, on `127.0.0.1` behind Open WebUI, settings it cannot change | 2.8.0 |
| A lower security level than the administrator wants | `SECURITY_FLOOR` in a root-owned `/etc/llmserver_env`; the system settings file is used only when nobody else can change it | 1.7, 2.7.2 |
| A setting weakened by accident | Secure defaults; `setup` keeps the security settings on a rerun; `doctor` lists each setting weaker than its default; YARA rules that others can edit are reported | 2.8.5 |

### The ARTEX campaign (JFrog, November 2026), step by step

JFrog reported repositories built and tested by an autonomous agent (ARTEX). They ran code on load, collected `/proc/1/environ`, the environment and a few files, and committed the data to the attacker's own Hub repository with an embedded write token. That means `huggingface.co` was the only destination.

| What the campaign did | What llmserver 2.8.6 does |
|---|---|
| `config.json` maps `AutoConfig`/`AutoModel` to `configuration_evil.py` | M-REMOTE-CODE asks for an approval for the commit, and the code is read first |
| The payload reads `/proc/1/environ` and commits base64 JSON to `/api/models/<repo>/commit/main` with an `aGZf…` token | M-CODE-EXFIL refuses it before the download; no `--accept-risk` or approval gets past it |
| A malicious pickle in `pytorch_model.bin` | vLLM never downloads pickle weights; pickle-only repos are refused |
| A chat template with four Jinja sandbox escapes | M-TEMPLATE refuses it |
| `toktest*` repos probe tokenizer `auto_map` | `auto_map` in `tokenizer_config.json` counts as remote code |
| A second model with no weights, only code | M-NO-WEIGHTS and M-CODE-EXFIL |
| The last commit breaks `config.json`, so loaders and scanners never see `auto_map` | M-CONFIG-INVALID |
| A new account, a one-member organization, a few downloads | M-NEW-SOURCE refuses it at `strict`, the default (`standard` asks) |
| If code ran anyway: the token it wanted | Not in the engine's environment, not in the sandbox's file view; remote code does not start without the sandbox |

### Recommended setup for a computer without containers

The settings are the defaults since 2.8.5; what is left is to install the two programs and the rules:

```bash
sudo apt install bubblewrap yara          # the sandbox (required by the defaults), and the YARA scanner
sudo mkdir -p /etc/llmserver/yara && sudo cp RULES.yar /etc/llmserver/yara/
sudo chown -R root:root /etc/llmserver/yara && sudo chmod -R go-w /etc/llmserver/yara
llmserver doctor                          # sandbox ok, YARA ok, nothing "weaker than the defaults"
```

| Default | Meaning |
|---|---|
| `sandbox on` | No engine, Open WebUI, SearXNG or Open Terminal starts without the sandbox |
| `security strict` | Every model needs `trust approve` once per commit; unknowns are refused |
| `auth key` | Every client needs the key, also on `127.0.0.1` |
| `yara_rules /etc/llmserver/yara` | Root-owned rules run on downloaded code and text; a missing or empty folder is skipped |

An administrator can enforce the level for every user with `LLMSERVER_SECURITY_FLOOR=strict` in a root-owned `/etc/llmserver_env`. Check the script itself against the release's `SHA256SUMS` (`llmserver doctor` prints its SHA-256).

### Limits (stated, not solved)

- **SkillSpector itself is not sandboxed.** It only reads the skill (it never runs it), with a clean environment. Its pin, not a sandbox, is what keeps it trusted.
- **The network is shared with the sandbox,** because each server must listen on the host's port. Model code could still reach `huggingface.co` or another site. It no longer gets a token to write there, and the content checks refuse the known exfiltration code. A network namespace with only inbound port forwarding for remote-code models is the next step, not built.
- **The content checks are patterns.** They catch the published techniques, not every possible one. Read code before approving it (`trust show MODEL --code`).
- **Without bubblewrap,** nothing starts at the defaults. With `sandbox off` set on purpose, an engine runs with your user rights and can read all of `~/.llmserver`.
- **No scan finds a backdoored or poisoned model.** `llmserver eval` probes for prompt injection and secret leaks, as information only.
- **The engine has its own engine key in its environment,** so model code can read that key. Since 2.8.7 it is not the client key: it is made fresh at each start and opens only that model's port, so model code can't use the gateway, reach the other models or make the gateway start models.
- **A person or program with your user rights** can change files and records. llmserver is not a defence against a compromised account.
- **The Ollama library publishes no scan results** (M-REGISTRY). **Ollama cannot check an API key itself;** since 2.8.7 llmserver's front checks it (see [Keys by role and the Ollama front](#keys-by-role-and-the-ollama-front-287)). An attached daemon (`OLLAMA_ATTACH`) has no front, and the temporary `ollama serve` of a pull listens on `127.0.0.1` while the pull runs.
- **First-install locks** (Python packages) are trust on first use.

## Releases and implementation notes

| Release | Contents |
|---|---|
| 1.7.0 | Models |
| 1.8.0 | Skills and `llmserver hf` |
| 1.9.0 | Air-gap transfer, SBOM, local scanners |
| 2.0.0 | Sandbox and `eval` |
| 2.1.0 | One folder, migration, movable home |
| 2.1.1 | Clearer messages: missing repo vs gated, name suggestions |
| 2.2.0 | No hand-editing: `model`, `config`, `key`, `autostart` commands |
| 2.3.0 | `llmserver chat` |
| 2.3.1 | Fixes from first use: bench on reasoning models, chat prompt, GGUF hints |
| 2.4.0 | Local GGUF files, your own engines by path, install from a downloaded release file |
| 2.4.1 | chat speed line counts thinking tokens from the first token of any kind |
| 2.4.2 | chat `--reasoning`; bench uses the server's real context; Ollama CPU offload shown in bench and ps |
| 2.5.0 | Detailed bench: prefill/decode, TTFT, TPOT, ITL percentiles, E2E, thinking vs answer, `--json` |
| 2.6.0 | The gateway, and Open WebUI as a managed, sandboxed add-on |
| 2.7.0 | Hybrid RAG with a pinned reranker; web search through a private, pinned SearXNG |
| 2.7.1 | `webui_reranker best`: bge-reranker-v2-m3 on llama.cpp through the gateway's `/v1/rerank` |
| 2.7.2 | Review fixes: sandbox gets its own PID namespace and no session sockets; clean engine environment; trusted system settings file; Open WebUI's first account on loopback; `AUTH=key` everywhere; time+size check with rehash; gateway on demand, limits and `/metrics`; HTTPS for Open WebUI with your certificate; `backup`/`restore`; `models prune` |
| 2.7.3 | `models share on\|off`: other tools use the private model store through `HF_HUB_CACHE` and `OLLAMA_MODELS` in the login files; `uninstall --purge-models` keeps other tools' files in `models/` |
| 2.7.4 | Skills: NVIDIA SkillSpector as an optional scanner (static by default; `skills_review MODEL` runs its LLM review on a local model through the gateway); `skills update` shows a diff and asks |
| 2.7.5 | Open WebUI's admin account created from the terminal before it listens (`webui admin`); `model add` takes the only quant of a repository without Q4_K_M |
| 2.8.0 | Open Terminal in Open WebUI, on by default: pinned and hash-locked, in the sandbox with its own workspace, on `127.0.0.1` behind Open WebUI, for every account; settings that Open WebUI receives travel in the environment, not the command line |
| 2.8.1 | Version settings for llama.cpp, Ollama, vLLM, Open WebUI and Open Terminal; `upgrade --latest` covers Open WebUI and Open Terminal. Release files from a version setting are checked against GitHub's published digests (fetched once, kept in `pins.local`); Python packages stay hash-locked at the first install |
| 2.8.2 | `versions --latest`: a read-only view of the newest upstream releases; `upgrade --latest -n` no longer installs the runtime or writes `pins.local` |
| 2.8.3 | Start at boot what was running before: a user unit with linger (or a system unit file the administrator installs), the boot set kept current at every start and stop, `boot.log`; nothing at boot can answer a security question |
| 2.8.4 | Defences against malicious Hub repositories (the ARTEX campaign): content checks before the download (M-CODE-EXFIL, M-CODE-RISK, M-TEMPLATE, M-CONFIG-INVALID, M-NEW-SOURCE; `auto_map` in tokenizer and processor configs); GGUF template check after the download; no secrets or `LLMSERVER_*` settings in engine environments; remote code only in the sandbox (M-NO-SANDBOX); `strict` requires the sandbox; YARA rules; scanners get real file names; boot start and stop no longer overlap |
| 2.8.5 | Secure defaults: `sandbox on`, `security strict`, `auth key`, YARA rules from `/etc/llmserver/yara`; setup shows them and checks the sandbox; a setup rerun keeps the security settings; `doctor` reports weaker settings and YARA rules others can change; a one-time notice for older settings files |
| 2.8.6 | Joins the two lines after 2.8.2. From the other 2.8.3 and 2.8.4 (24 and 25 November): SkillSpector installed from a pinned, content-checked commit; other disks hidden and only GPU devices in the engine sandbox; old builds kept while a running server uses them; the gateway's routing by role; the start re-planned under the lock; the FlashInfer sampler off without its kernels; llama.cpp CUDA builds taken from the release's own file list. `SANDBOX_HIDE` and `SANDBOX_DEV` became real settings |

### Implementation notes (2.8.6): two lines joined

**Why.** After 2.8.2 the releases split. One line made 2.8.3 (start at boot), 2.8.4 (the ARTEX defences) and 2.8.5 (secure defaults). The other, uploaded to GitHub on 24 and 25 November, made a different 2.8.3 and 2.8.4. An upload of 2.8.5 on 3 December replaced the second line, so its features were gone from `main`. 2.8.6 is a three-way merge with 2.8.2 as the base. Every line either side added is in 2.8.6, except four lines that both sides changed; those were combined by hand (the version, `T_SKILLSPECTOR` beside `T_YARA_RULES`, and `BY=` beside `BUILD=` in the two run records). Every function, setting and rule of 2.7.5, 2.8.0, 2.8.1, 2.8.2 and both lines is present. The only function missing since 2.7.5 is `gh_latest`, which 2.8.1 replaced with `gh_release`.

**Security parts from the other line.**
- **SkillSpector:** installed into `~/.llmserver/tools/skillspector/COMMIT` from a pinned commit (v2.13.7). The source is checked by a content SHA-256 over `src/skillspector`, `pyproject.toml` and `LICENSE`, whether it came as a GitHub archive or through git. Its packages come from a hash-locked file, and it runs from the checked source, so no build backend runs. `auto` prefers this copy to one on `PATH`. The earlier advice, `uv tool install git+…`, installed whatever the default branch held.
- **Sandbox:** `/mnt` (the Windows drives under WSL2), `/media`, `/run/media` and `LLMSERVER_SANDBOX_HIDE` are masked with tmpfs before the binds the sandbox needs. Engines get `--dev /dev` with only `/dev/nvidia*`, `/dev/dri`, `/dev/kfd`, `/dev/dxg` and `/dev/infiniband` bound, and so a private `/dev/shm`; `LLMSERVER_SANDBOX_DEV=all` restores the old `--dev-bind /dev /dev`. Open WebUI, SearXNG and Open Terminal already had `--dev /dev`.
- **Old builds:** a build is in use when a process maps it or names it on its command line, not only when it is the program; and the run record names its `BUILD=`. This matters because a vLLM venv's Python is a link to uv's Python.

**Found in the merge.** The other line read `LLMSERVER_SANDBOX_HIDE` and `LLMSERVER_SANDBOX_DEV` with `setting`, but they were not known settings. The settings file reported them as unknown, `config set` did not take them, and nothing checked their values. Added to the path settings in 2.8.6, they are now checked, listed by `config`, and kept by a setup rerun, which 2.8.5 makes keep path settings.

**Tested** as listed in `document.md` §1.6: a real SkillSpector install and skill check, a sandboxed start with the masks seen from inside the engine, boot stop and start, a setup rerun, and the content checks.

### Implementation notes (2.8.5): secure settings by default

**What changed.** The defaults moved from `sandbox auto`, `security standard`, `auth auto` and no YARA rules to `sandbox on`, `security strict`, `auth key` and `/etc/llmserver/yara`. They are the settings the 2.8.4 notes recommended for a computer without containers; a default is what most installations end up with, so the recommendation became the default.

**YARA default.** `/etc/llmserver/yara` is used only when it holds `.yar` or `.yara` files (`yara_rules()`); a missing or empty folder is skipped without a finding, so a computer without rules is not refused. A path set by hand must exist (`validate_config`), and `off` disables YARA. The folder sits under `/etc` because rules that the account running llmserver can edit are rules that model code, or anyone with that account, can weaken. `doctor` warns when a rule file or the folder is group- or world-writable, or, under `/etc`, not owned by root.

**Setup.** It shows the four settings before the plan. If bubblewrap does not work, it says why (`sandbox_why`, with the install command from `/etc/os-release`: apt, dnf, pacman, zypper) and asks; the default, also with `--yes`, keeps the sandbox, so the installation fails closed: it completes, but nothing starts until the sandbox works. The alternative sets `sandbox off` and `security standard` together, because `strict` without a sandbox starts nothing.

**A bug this exposed.** `write_env_file` wrote only some settings and kept only the non-`LLMSERVER_*` lines of the old file. A rerun of `setup` therefore dropped `SECURITY`, `SANDBOX`, `SCANNERS`, `ALLOW_PICKLE`, `LOCK_MODELS`, `TRUST_SIGNERS`, the skill settings and every path setting (`YARA_RULES`, `ENGINE_SECRETS`, mirrors), which silently reset `security strict` to the old default. The file now has a section for the security settings, and the path settings found in the old file are kept under "Set by you". Setup also starts from the current `auth` instead of `auto`.

**Upgrades.** Files from older setups never named `SANDBOX` or `SECURITY`, so they get the new defaults; `AUTH` was written explicitly and keeps its value. Rather than rewrite the user's file, the first run prints a one-time notice (`state/notice-2.8.5`): what changed, how many records are only "accepted" and now need `trust approve`, whether the sandbox works, and the two commands for the old behaviour. `doctor` keeps reporting any setting weaker than its default, with the command to restore it. The strict refusal message now names `trust show` and `trust approve`.

**Tested** with the real runtime, llama.cpp and Qwen2.5-0.5B-Instruct: a fresh home; a 2.8.4 home (notice once, refusal until approval, start in the sandbox, 401 without the key on loopback and 200 with it); no bubblewrap (start, `doctor` and `setup --yes`); the YARA folder empty, with a rule, world-writable, `off`, and a missing path; a setup rerun keeping `security standard`, `trust_signers` and `yara_rules`.

### Implementation notes (2.8.4): malicious Hub repositories, and the home kept from model code

The trigger was JFrog's report of 24 November 2026 on an ARTEX-driven campaign (summary and mapping in the section at the top). The computers this release protects run without containers, so `~/.llmserver` itself is treated as something to defend.

- **Content checks before the download:** in `select()`, on files fetched at the checked commit (`/resolve/<commit>/…`), or read from the snapshot when offline. The download is then hash-checked against the same commit's tree, so the checked text is the downloaded text.
  - **Configs:** `config.json`, `tokenizer_config.json`, `processor_config.json`, `preprocessor_config.json`, `generation_config.json`, `chat_template.json` and `video_preprocessor_config.json`, anywhere in the repository. Each is parsed as JSON, checked for embedded tokens, and its `chat_template`s are checked. `auto_map` is taken from the top-level ones only (the ones a loader reads).
  - **Templates:** every `.jinja`/`.jinja2` file; for GGUF, the template the Hub reports (`gguf.chat_template`) before the download, and the template in the file after it.
  - **Code:** each top-level `.py` file whenever remote code is involved (an `auto_map` or the engine flag), up to 2 MB each and 20 MB in total.
  - Each finding names the file and the line.
- **New rules:**

  | ID | standard | strict | Override |
  |---|---|---|---|
  | M-CODE-EXFIL: Hub writes (`/api/{models,datasets,spaces}/…/{commit,upload,preupload}`, `create_commit`, `upload_file`, `upload_folder`, `create_repo`, …); `/proc/*/environ`; `kubernetes.io/serviceaccount`, `/var/run/secrets/`; credential paths (`huggingface/token`, `.ssh/`, `id_rsa`, `.aws/credentials`, `.netrc`, `.git-credentials`, `.docker/config.json`, `.llmserver`, `.config/gcloud`); `hf_` + 30 or more characters, or a quoted `aGZf…` literal, in code, configs or templates | block | block | **no** |
  | M-CODE-RISK: commands (`subprocess`, `os.system`, `os.popen`, `os.exec*`, `os.spawn*`, `pty.spawn`); `exec`/`eval`/`compile` (not methods); `pickle`/`dill`/`cloudpickle`/`marshal` loads; base64/zlib/bz2/lzma/codecs decoding; sockets, `urllib.request`, `requests`, `httpx`, `aiohttp`, `ftplib`, `smtplib`, `paramiko`, websockets; `ctypes`/`cffi`; `__import__` or `importlib.import_module` with a computed name; a dump of the whole environment; `hf_hub_download`/`snapshot_download` calls; a blob of 400+ base64 characters; `torch.load` without `weights_only=True`; code too large to check | ask | block | `--accept-risk` |
  | M-TEMPLATE: `__…__`, the `attr` filter, escaped underscores (`\x5f`, `_`, `\137`), `popen`/`os.system`/`subprocess`, `{% import/include/extends/from %}`; or GGUF metadata that cannot be read | block | block | `--accept-risk` |
  | M-CONFIG-INVALID: not valid JSON, not a JSON object, unreadable, or over 20 MB | block | block | **no** |
  | M-NEW-SOURCE (remote code only): repository under 30 days old or under 1,000 downloads in 30 days (Hub `createdAt`, `downloads`); user account under 90 days old (`/api/users/NAME/overview`); organization not verified, with one member and under 10 followers (`/api/organizations/NAME/overview`). A lookup that fails adds nothing | ask | block | `--accept-risk` |

  Files that a gated repository does not show (HTTP 401/403) become M-ACCESS, not M-CONFIG-INVALID.
- **Refusal message:** when a non-overridable finding blocks, the message says "… cannot be accepted. Do not use this model" instead of listing `--accept-risk` flags that cannot help (`TR_HARD`). This was already wrong for M-NO-WEIGHTS before.
- **GGUF metadata reader:** `gguf_templates` reads v2/v3 headers and returns every `tokenizer.chat_template*` string. It skips arrays by size (string arrays one length at a time) and caps strings at 64 MB. A 151k-token vocabulary takes 0.6 s.
- **Engine environment:** `engine_secrets` runs for every engine, sandbox or not.
  - It unsets `HF_TOKEN`, `HUGGING_FACE_HUB_TOKEN`, `HUGGINGFACEHUB_API_TOKEN`, `HF_API_TOKEN`, `HF_HUB_TOKEN` and `HF_TOKEN_PATH`.
  - It unsets every `LLMSERVER_*` setting from `llmserver.env`.
  - It unsets every name in `llmserver.env` that matches `SECRET_NAME_RE` (`(^|_)(TOKEN|SECRET|PASSWORD|PASSWD|PASSPHRASE|CREDENTIALS?)(_|$)|API_?KEY|ACCESS_KEY|PRIVATE_KEY|AUTH_KEY`), unless `LLMSERVER_ENGINE_SECRETS` lists it. `HF_*`/`HUGGING*` names are never let through.
  - It sets `HF_TOKEN_PATH=/dev/null` and `HF_HUB_DISABLE_IMPLICIT_TOKEN=1`.
  - The engine's own engine key is exported afterwards (`SECRET_ENV`; for Ollama the front reads it from its key file instead).
  - 2.8.3 already removed the two common Hugging Face token names, but only inside the sandbox.
- **M-NO-SANDBOX:** `remote_code_needs_sandbox` runs after `sandbox_plan`. For vLLM with an approved record (`T_RCOK`) or `--trust-remote-code` in the flags, and no bubblewrap sandbox: `strict` refuses (exit 3); `standard` refuses unless `--accept-risk M-NO-SANDBOX` is on that command line, so starts from the gateway, `autostart` and boot are refused. `doctor` warns when approved remote-code records exist and the sandbox is off or broken.
- **`strict` needs the sandbox for every engine:** with `SANDBOX=auto` and no working bubblewrap, `sandbox_plan` stops (it used to warn). A malformed GGUF that exploits a parser bug would otherwise reach `~/.llmserver`. `SANDBOX=off` stays an explicit choice.
- **Scanners:**
  - **Real file names:** `cmd_post` passed the scanners `realpath()`s, which in the Hub cache are blobs without names. So `modelscan` and `gitleaks` never recognised a pickle or code file for Hub models; `clamscan` was not affected. `local_scans` now takes a name map.
  - **YARA:** `LLMSERVER_YARA_RULES` (a file, or a folder of `.yar`/`.yara`) runs `yara -w` on every downloaded file except safetensors and GGUF weights, for models (M-LOCAL-SCAN) and skills (S-LOCAL-SCAN). A path without rules is a finding; a missing `yara` is `not-run`, and `doctor` says so. `config set` refuses a relative or missing path.
- **Boot:** `boot start` and `boot stop` are mutually exclusive on `state/boot.lock` (fd 6, closed in every child, so models and the gateway do not hold it). A stop during a boot sets `state/boot-stop`; the start finishes its current item, logs `[ STOPPED]` and stops. The stop waits up to 900 s for it, then stops everything. Before, a manual stop during a start could leave models running afterwards.
- **Tests:**
  - **Campaign-shaped repositories** in an offline cache, through the real CLI:
    - The first model (payload with `/proc/1/environ`, a base64 `hf_` token and a Hub commit, plus an SSTI template) was refused with M-CODE-EXFIL and M-TEMPLATE.
    - The weightless second model: M-CODE-EXFIL and M-NO-WEIGHTS.
    - The broken-config commit: M-CONFIG-INVALID.
    - Tokenizer `auto_map`: M-REMOTE-CODE and M-CODE-RISK.
    - A clean control passed.
    - `--accept-risk` for every ID, and `trust approve --remote-code`, did not pass M-CODE-EXFIL, and no record was written.
  - **False alarms, real Hub:**
    - The code of 11 custom-code repositories (DeepSeek-V3, Qwen-7B-Chat, ChatGLM3, Phi-3.5-MoE, InternLM2.5, Kimi-K2, Nemotron-Super, InternVL2, Florence-2, Baichuan2, Jina v3) gave no M-CODE-EXFIL.
    - M-CODE-RISK came only from real behaviour: ChatGLM3's `ctypes` with an encoded kernel; Qwen's `subprocess` kernel build; Baichuan2's `torch.load`; Florence-2's `requests`; Nemotron's `importlib`.
    - Templates of 16 chat models and 9 GGUF repositories were clean.
  - **M-NEW-SOURCE, real API:** the campaign's organization is flagged; established publishers are not.
  - **YARA:** a JFrog-style rule matched the payload by its real name.
  - **Real llama.cpp with Qwen2.5-0.5B GGUF:**
    - With `HF_TOKEN`, a password and an opted-in key in `llmserver.env`, `/proc/PID/environ` of the engine held only the opted-in key, with and without the sandbox.
    - In the sandbox, `/proc/PID/root` showed only `engines/` and `python/` of `~/.llmserver`; `llmserver.env`, the records and the Hub token file were hidden. Without it, all were visible.
    - A fresh download with YARA on was accepted, and the model answered.
  - **M-NO-SANDBOX and the strict refusal:** function-level tests.
  - **Boot:** a real start/stop race.
  - **Regression:** the 2.8.3 boot cycle and 2.8.2 `versions --latest`; 2.8.3 records still start.
  - **Lint:** `bash -n`; shellcheck and pyflakes unchanged (three and two existing notes).
- **Not done:** blocking outbound network for engines (needs a network namespace with port forwarding, e.g. pasta; to be tested for remote-code models first). A real vLLM start with remote code was not tested (no GPU).

### Implementation notes (2.8.3): start at boot what was running before

- **No new trust path:** at boot each model goes through the normal start: the check record, the VRAM guard and the sandbox. There is no terminal, so `EVICT=ask` refuses to stop other models, security warnings end with exit 4, and nothing is approved or accepted. llmserver still uses no sudo: the system unit is a file llmserver writes in its home for the administrator to install.
- **System unit:** it runs as the user (`User=`), so the engines get the same rights and sandbox as from a shell. `/run/user/UID` may be missing in a system service; the sandbox handles that.
- **Concurrency:** the boot set is written to a temporary file and renamed. `_LLMSERVER_BOOT=1` (set by `boot start` and `boot stop`) stops all writes while the unit works. `state/uninstalling` makes `boot stop` do nothing. (A manual `boot stop` during a `boot start` could still overlap; fixed in 2.8.4.)
- **Tests:** the real runtime, a real llama.cpp b11798 (CPU) and a real Qwen2.5-0.5B-Instruct Q4_K_M:
  - The boot set followed a model start, a stop, a gateway start and a gateway stop. A model started with `_LLMSERVER_SERVICE=gateway` was left out.
  - Simulated power cut: `kill -9` of the model and the gateway. Then `boot start` with no terminal (`setsid`, stdin from `/dev/null`): the model and the gateway started in 6 s and the model answered a chat. A model that does not exist was logged as `[ FAILED ] ... exit 3: ... [M-NOT-FOUND]`. The boot set was unchanged afterwards.
  - `boot stop` stopped everything and kept the set; with `state/uninstalling` it did nothing. `boot status` and `doctor` reported the failure.
  - `autostart on|off boot` with stand-in `systemctl` and `loginctl`: linger refused (warning with the command) and allowed; refusal of the second unit type; `--system-unit` on the wrong command. Both generated units pass `systemd-analyze verify`.
  - `bash -n`; shellcheck unchanged (three existing notes).
- **Not tested:** a real reboot under systemd (the test machine has no systemd user manager), and GPUs.

### Implementation notes (2.8.2): newest releases, read-only

- **One query for both commands:** `latest_of COMPONENT` asks upstream and returns the newest tag, the lines that `pins.local` would record, and why that release cannot be used. `upgrade --latest` and `versions --latest` both use it, so they cannot disagree. The verification rules are unchanged: GitHub's published asset digests for the Linux files, PyPI's `info.version` (no pre-releases), and the ROCm wheel index for vLLM on AMD.
- **Dry run:** with `-n`, the new pins go only into memory (`PINS_HELD=1` makes `pins_load` keep them), so the install plan shows them. Nothing is written, and the runtime is not installed (the command asks for it instead). `skills_refresh` is skipped for `-n`.
- **Installed versions:** `installed_version` reads uv's own `--version`, the component metadata of the engines, and the folders in `tools/`. An engine from `PATH` (`*_SOURCE` not `managed`) is reported as `system`, and llmserver never suggests upgrading it.
- **Version comparison:** `sort -V` after the `b`/`v` tag prefixes are removed.
- **Tests:** the real runtime and the real PyPI (vLLM 0.34.0, Open WebUI 0.13.4 and Open Terminal 0.17.20 found; GitHub rows `?` with the reason, because the GitHub API was blocked on the test network). A simulated GitHub covered a newer llama.cpp, an Ollama release without digests, an engine from `PATH`, a version setting ahead of the installed Open WebUI, and a computer without a GPU for vLLM. `upgrade webui --latest -n` through the real CLI and PyPI showed `Open WebUI 0.13.4` in the plan and left `pins.local` absent. A run without `-n` still wrote `pins.local`. Also tested: the refusals (`--latest` on another command, `--latest --sbom`, no runtime). `bash -n`; shellcheck unchanged (three existing notes).
- **Not tested:** the real GitHub API.

### Implementation notes (2.8.1): version settings

- **Precedence:** `pin NAME` returns `LLMSERVER_*_VERSION`, then `pins.local`, then the built-in `PIN`. `pin_from NAME` tells which. Every install path (`install`, `upgrade`, `webui start`, bundles, the SBOM) already went through `pin`, so all of them follow the setting.
- **Validation:** `validate_config` checks the format (llama.cpp `b?N`; Ollama `v?X.Y.Z[-rcN]`; PyPI `X.Y[.Z[.W]]` with an optional `aN`/`bN`/`rcN`/`.postN`/`.devN`). `config set` refuses a bad value before writing it. The values are safe in URLs and file names. llama.cpp and Ollama values are normalized to their tag prefixes.
- **Release files (llama.cpp, Ollama):** `pins_resolve` runs before `install_llama` and `install_ollama`, only when a version setting is set and a needed file has no known hash. It asks `GET /repos/OWNER/REPO/releases/tags/TAG` (the same helper as `--latest`, now `gh_release`), records the digests of the Linux files as `sha:FILE` (llama.cpp file names contain the version) or `sha:FILE@TAG` (Ollama), and then needs a digest for every file that this machine downloads. Otherwise it stops: no digest, no download (as `fetch_verified` already enforces). The trust is the same as `--latest`: GitHub's published asset digests, trust on first use, then fixed in `pins.local`.
- **vLLM on ROCm:** the ROCm wheel tag depends on the vLLM version. It is kept as `vllm_rocm@VER` (from the wheel index, or the built-in tag for the pinned version), so a newer `vllm_rocm` from `--latest` cannot mix with a different version from a setting.
- **Python packages (vLLM, Open WebUI, Open Terminal):** unchanged: `uv pip compile --generate-hashes` at the first install of a version, in a lock file named after the version, then `pip sync --require-hashes`.
- **`--latest`:** now also asks PyPI for `open-webui` and `open-terminal` (`info.version`, the latest non-prerelease), and warns when that is not the tested version. A component with a version setting is skipped with a message, so `--latest` never writes a pin that the setting would then hide. `pins.local` is written by one function (`pins_save`) for both paths.
- **Open WebUI:** before it installs a version that is not the built-in pin, llmserver warns that the database upgrade cannot be undone and points to `backup`. The previous version's folder is removed after the install when Open WebUI is stopped, as before (`tool_prune`).
- **Bundles:** `export` writes the versions that come from settings into the bundle's `pins.local`, so `install --from` on a computer without the settings installs the same versions. The digests are already in `pins.local`.
- **Not covered:** uv (its release files are not named by version, so a version setting would need version-keyed digests) and SearXNG (a commit with a tree hash). Both stay at the pin or `--latest`.
- **Tests:** `bash -n`; shellcheck unchanged from 2.8.0 (three existing notes, none at warning level). `config set` / `get` / `list` / `unset` for each setting, with refusals of bad values (`latest`, wrong formats). `install --dry-run` lists the versions from the settings, and the pinned version after `unset`. `pins_resolve` against a stand-in GitHub API response: digests recorded for the CUDA build and its `cudart` file only (macOS files skipped), the Ollama digest stored by version, no second request when the digests are known, refusal of a release without digests, refusal of a release that does not exist. `upgrade webui --latest` and `upgrade terminal --latest` against the real PyPI (Open WebUI 0.13.4, Open Terminal 0.17.20), and the skip when `webui_version` is set. `uv pip compile open-webui==0.13.4 --python-version 3.12 --torch-backend cpu --generate-hashes` resolves (242 packages, torch 2.15.0+cpu). **Not tested:** a real download from GitHub (the GitHub API was not reachable from the test machine), and a real Open WebUI 0.13.x start with llmserver's settings and Open Terminal.

### Implementation notes (2.8.0): a terminal for the models

- **What:** Open Terminal 0.17.20 (open-webui/open-terminal, MIT), a FastAPI server that runs commands, edits files and serves a terminal and a file browser. Open WebUI 0.12.3 already supports it (`terminal_server.connections`; it proxies every request server-side at `/api/v1/terminals/{id}/…`, including the PTY websocket), so the Open WebUI pin stays.
- **Install:** like Open WebUI: `uv pip compile --generate-hashes` at the first install (trust on first use, then fixed), `pip sync --require-hashes`, Python 3.12.15, relocatable venv in `tools/open-terminal/<ver>` (80 MB, 48 packages). In the SBOM through its lock file. Installed with Open WebUI unless `webui_terminal off`; `install terminal` and `upgrade terminal` also work.
- **Run:** `python -I -m open_terminal run --isolated --host 127.0.0.1 --port 8889 --cwd WS`.
  - `-I`: no user site or current folder on its own `sys.path`.
  - `--isolated`: no `config.toml`, so a command in the terminal cannot change the host, the key or the features for the next start.
  - The key is read from `OPEN_TERMINAL_API_KEY_FILE` (`config/terminal-key`, 600, bound read-only), so it is not on a command line.
  - `PATH` has the system and `WS/.local/bin`, never Open Terminal's venv (a model's `pip install` goes to the workspace).
  - CORS is limited to Open WebUI's own addresses (browsers never call it; Open WebUI does).
  - Desktop off (it needs system desktop packages); multi-user off (it needs root to create accounts).
- **Sandbox (`webui_terminal on`, default):** `sandbox_base --dev /dev` (with `--unshare-pid`, `/run/user/UID` hidden), the venv and Python read-only, the key file read-only, and the workspace `webui/terminal/home` read-write as `HOME`. Everything else in the home and in llmserver's home is a tmpfs. The network is shared: Open WebUI must reach the port, and the commands need it. When bwrap does not work or `SANDBOX=off`, the terminal is not started and its connection is removed; running it without the sandbox needs the explicit value `host`. Stopping the service ends the sandbox's PID namespace, so background processes that a model started stop too.
- **Every account:** llmserver's connection (id `llmserver`) has `access_grants: [{principal_type: user, principal_id: "*", permission: read}]`. Open WebUI's own rule is admin-only when the list is empty. One shared workspace: Open Terminal's per-user mode needs root inside a container, which llmserver does not use.
- **Settings in Open WebUI:** `terminal_server.connections` goes through the same "write only when llmserver's value changed" rule as the RAG settings, and only the entry with id `llmserver` is llmserver's: connections the admin adds, and the admin's edits to llmserver's entry, stay until a `webui_terminal` setting changes. `off` removes only llmserver's entry. The first start gets `TERMINAL_SERVER_CONNECTIONS` in the environment.
- **Fix on the way:** `webui_apply` passed the wanted values (the gateway key, now also the terminal key) to Python as a command-line argument, which other users can read in `/proc/PID/cmdline`. It now passes them in the environment (`LLMSERVER_WANT`).
- **Limits (stated):** a model in the terminal can use the network, abstract sockets and the services on `127.0.0.1` (the gateway and models without a key under `AUTH=auto`); every account shares the workspace; the workspace is not in backups; a model can read the terminal key, which gives access only to the terminal itself.
- **Tests:** the real Open WebUI 0.12.3 and Open Terminal 0.17.20 with a real bubblewrap:
  - install, and the connection for an admin and a normal user (both list it);
  - commands through Open WebUI's proxy as the normal user;
  - the sandbox: no home, no Open WebUI data, read-only system, own PID namespace, workspace kept across restarts;
  - an admin edit plus an admin-added connection kept across a restart; `off` removes only llmserver's entry and the service;
  - refusal with `SANDBOX=off`; `host` (sees the home);
  - `webui stop`, `ps`, `status`, `versions --json`, the SBOM, `install terminal -n`.

  A real Qwen3-0.6B on llama.cpp received the terminal tools from Open WebUI (an 8,838-token request) but did not call one, so a model-initiated command was not observed. `bash -n`; shellcheck unchanged from 2.7.5 (three existing notes).
- **Not done:** Tether (the desktop app that connects a computer to Open WebUI) was left out on request; it needs Open WebUI 0.13.x. Per-user workspaces (Open Terminal's Terminals orchestrator needs an enterprise license and containers).

### Implementation notes (2.7.5): the first Open WebUI account from the terminal

Written for 2.8.4 from the 2.7.5 changes; 2.7.5 shipped without notes here.

- **The gap that remained after 2.7.2:** Open WebUI makes the first account that signs up the admin. 2.7.2 kept it on `127.0.0.1` until an account existed, but then the admin had to use a browser on the server (or `ssh -L`) and restart.
- **Now:** when the user table is empty and there is a terminal, `webui start` asks for the admin's email, name and password (twice; at least 8 characters, read with `read -s`). It creates the account with Open WebUI's own `create_admin_user` in its own venv and sandbox, before Open WebUI listens, and then sets `ui.enable_signup` to false (as Open WebUI does for an admin from its environment). Open WebUI then opens on its normal address (`0.0.0.0:3000` by default) right away.
- **The password** goes to Python through a pipe on stdin, never as an argument (`/proc/PID/cmdline`) or in the environment. llmserver clears its variables afterwards. Only the email goes to `webui.log`.
- **Without a terminal, or skipped** (Enter on the email): the 2.7.2 behaviour stays. Open WebUI listens on loopback until an account exists. `llmserver webui admin` creates the account later. An agent cannot answer the question; the generated `llmserver` skill tells it to ask the person.
- **Also in 2.7.5 (not security):** `model add` uses the only quant of a GGUF repository without Q4_K_M, and the error names the exact model to use.

### Implementation notes (2.7.4): skill security in layers

State of the art for agent skills is layered: provenance, pinning and change control, static plus semantic analysis, and least privilege at run time (the agent's job). llmserver had provenance (marketplace only) and pinning (SHA-256 per file, no automatic updates); 2.7.4 strengthens analysis and change control without new installed software.

- **SkillSpector, used not bundled:** NVIDIA's scanner (Apache-2.0; 71 patterns, code and data-flow analysis, YARA, OSV.dev, LLM review) is used when it is on `PATH` (`LLMSERVER_SKILLSPECTOR=auto`), or at a given path. It is not installed by llmserver: it needs Python 3.12+ and about 225 MB of dependencies with open version ranges (langchain, provider SDKs, boto3, yara-python), which cannot be hash-locked like llmserver's own runtime. `doctor` reports its presence and version.
- **Where it runs:** on the staged copy, after llmserver's own checks and the other local scanners, before anything is placed or linked. Generated skills (llmserver, hf-cli) are not scanned; they come from this script.
- **Mapping:** `DO_NOT_INSTALL` → `S-SKILLSPECTOR` (refuse; `--accept-risk`); `CAUTION` → `S-SKILLSPECTOR-WARN` (ask; strict refuses); `SAFE` → a note. Fail closed: an error, a missing report, an analysis that is not complete (`analysis_completeness.is_complete`/`status`, `execution_successful`), a non-zero `suppressed_count`, or a requested review that did not run → `S-SKILLSPECTOR-INCOMPLETE` (ask; strict refuses). The record keeps version, recommendation, score, completeness, review model and up to 100 findings.
- **Clean environment:** SkillSpector gets only `PATH`, `HOME`, locale, `TZ`, `TMPDIR`, the proxy and CA variables, and `NO_PROXY` with loopback added. Cloud keys in the shell (Anthropic, OpenAI, NVIDIA, AWS) never reach it, so its default (`nv_build`, a hosted model) cannot be used by accident; without a review it also gets `--no-llm`. It runs in a temporary working directory, never with `--use-shipped-baseline`, so a skill cannot suppress its own findings.
- **Local review only:** `LLMSERVER_SKILLS_REVIEW=MODEL` sets `SKILLSPECTOR_PROVIDER=openai_compatible`, `SKILLSPECTOR_COMPAT_BASE_URL` = the gateway, the gateway key, and `SKILLSPECTOR_MODEL`. llmserver starts the gateway if needed and checks `/v1/models` first: an absent model (or a menu model without `GATEWAY_AUTOLOAD`) gives `S-SKILLSPECTOR-INCOMPLETE` and the static scan still runs. There is no setting for a hosted provider.
- **Data egress:** SkillSpector's OSV.dev lookup sends declared dependency names and versions (not files), also with `--no-llm`; offline it uses a bundled list. Documented, not blocked.
- **Diff on update:** `skills update` shows a unified diff (installed → new, at most 400 lines) for marketplace skills and asks even when every check passes; without a terminal it needs `--yes` (exit 4 otherwise). `skills check NAME` shows the same diff for an installed skill. Generated skills update without a question (`doctor --fix`, `upgrade runtime`).
- **Not done (KISS):** installing SkillSpector, a hosted review, signed skill catalogs (NVIDIA Verified Skills) — the next step for provenance.

### Implementation notes (2.7.3): sharing the private model store

The request was to move `~/.cache`, `~/.config`, `~/.local`, `~/.ollama`, `~/.agents` and `~/.claude` into the home and link them back. Rejected: those folders hold every program's settings, keys and caches. In the home they would fall under `uninstall`, `restore` and the "llmserver owns everything here" rule, and one wrong bind would show them to a sandbox. llmserver already links only what it owns (one link per skill). What other tools actually need is the model files, and two variables give exactly that.

- **Mechanism:** a block between `# >>> llmserver models share >>>` and `# <<< llmserver models share <<<` in `~/.profile`, in `~/.bash_profile` or `~/.bash_login` when bash reads that file instead (skipped when it sources `~/.profile`), and in `~/.zshenv` for zsh. Plain POSIX `export` lines with single-quoted paths; a home path with a quote is refused. No file in the home is sourced by a login shell, so a write to the home cannot become code in every login.
- **Safe when stale:** each line is guarded by `[ -d PATH ]`, so after an uninstall or a move it does nothing. `uninstall` removes the block; `doctor` warns when the block points outside the current home or the store is `shared`.
- **Careful edits:** written to a temporary file in the same folder and renamed, with the old mode; through a link to its target (dotfile managers); unchanged files are not rewritten; an unfinished block (begin without end) is kept as it is, so no line that may be the user's is dropped.
- **User values win:** a variable the user set (shell or settings file) is not written, as llmserver itself already gives it priority.
- **Only with `MODEL_STORE=private`:** with `shared`, llmserver and other tools already use the standard caches; `on` says so and changes nothing.
- **Integrity:** other tools can now change files in `models/`. The time+size check with rehash (2.7.2) catches it at the next start. `uninstall --purge-models` no longer deletes the whole `models/` folder: it deletes the recorded downloads (as with the shared caches) and empty folders, and keeps other tools' files.
- **Not done (KISS):** links, `environment.d` (no conditions, so a stale path would re-create folders), systemd unit overrides, fish. The manual says how to set the variable for a service.

### Implementation notes (2.7.2): fixes from the review

Principle kept: one script, no Docker, no sudo; every download pinned and checked; safe by default. Each fix is the smallest change that closes the gap.

- **Sandbox escape through `/proc` closed:** without `--unshare-pid` the engine saw every process of the user and could open `/proc/PID/root/...` (the outer filesystem, home included) and `/proc/PID/environ`. All three sandboxes (engines, Open WebUI, SearXNG) now come from one `sandbox_base` with `--unshare-pid`. `sandbox_works` tests that flag too. Stopping still signals the process group: bwrap stays the group leader in the host namespace, and the server inside keeps that group.
- **Session sockets hidden:** a read-only bind does not stop `connect()` on a Unix socket, so `/run/user/UID` (and `XDG_RUNTIME_DIR` when it is elsewhere) is a tmpfs: no D-Bus session bus (and so no `systemctl --user` escape), no SSH agent, no keyring. Still reachable, and stated: abstract sockets (shared network namespace) and the system D-Bus. bwrap is called by its full path (the services start with a short `PATH`).
- **Clean engine environment:** engines inherited the whole shell environment (cloud keys, tokens, `SSH_AUTH_SOCK`). Now an allowlist (`ENGINE_ENV_RE`: `PATH`, `HOME`, locale, `LD_LIBRARY_PATH`, and the prefixes of GPU and engine programs) plus every variable of the settings file. With or without the sandbox. The engine's own API key stays in its environment (stated as a limit).
- **System settings file:** `/etc/llmserver_env` can name programs (`*_SOURCE`) and set `LD_PRELOAD`. It was read regardless of its owner. Now it is used only when owned by root or the user, not writable by group or others, and in a folder that others cannot change (or a sticky one). `SECURITY_FLOOR` keeps its stricter root-only rule.
- **First Open WebUI account:** the first account becomes the admin, and the default host is `0.0.0.0`. While the user table is empty (or cannot be read), `webui start` binds `127.0.0.1` and says how to create the account (locally or through `ssh -L`); `webui restart` then opens it to the network. No dependency on Open WebUI internals beyond the `user` table that `status` already read.
- **`AUTH=key` means every client:** the gateway accepted loopback clients without a key. Now with `AUTH=key` it needs the key from everyone (constant-time comparison); Open WebUI gets the key as its connection key (`OPENAI_API_KEY`, and `openai.api_keys[0]` in its database through the same "only when llmserver's value changed" rule; other connections the admin added are kept) and for the external reranker. `doctor` warns when other accounts can log in and `AUTH` is not `key`.
- **Integrity at start:** records now keep each file's modification time. A start compares size and time; a new time with the same size rehashes that file and passes (and updates the record) only when the hash matches. This catches a same-size swap at the next start, not only at `trust verify`. Import refreshes the times of the placed files; local GGUF files use the same rule (a `touch` no longer asks again).
- **`--yes` no longer travels:** `chat MODEL --yes` and the best-reranker start called the start with `--yes`, which also accepted security warnings. Both now start without it: a model with open warnings needs the user's own start.
- **Script checksum:** `doctor` prints the SHA-256 of the running script; the manual tells the user to check it against the release's `SHA256SUMS`. (Signed releases and self-update stay out of this line, by choice.)
- **Honest locks:** the manual now says that the vLLM, Open WebUI, SearXNG and garak locks are made at the first install (trust on first use, then fixed).
- **Functional fixes:** `upgrade` without a component updates only what is installed (it installed every engine); `webui stop` stops only the services `webui start` started (a gateway the user started stays); a bare `llama:REPO` means Q4_K_M in `check` as in the security check (the size lookup took the smallest quant), with a message that lists the quants; vLLM also gets small text files in subfolders (`1_Pooling/`, processors); looking at an Ollama model (`ps`, `capacity`) gives its log its old time back, so it does not reset the idle time; MIG GPUs give a warning; a vLLM start that fails for KV-cache memory says so; llmserver calls itself as `"$BASH" "$SELF"` (works without execute permission); `config set` names the other setting when that one is broken; menu flags accept '...' and "..." for values with spaces (`split_words`/`join_words`; no `eval`).
- **Gateway:** optional models on demand (`GATEWAY_AUTOLOAD`, default off): it lists the menu models that have a check record (a file written by llmserver whenever the menu or the records change) and starts one with llmserver itself (`_LLMSERVER_NO_FETCH=1`: never a download, never a question; eviction as `EVICT`, `ask` acts as `never`); `GATEWAY_IDLE_STOP` minutes stops only what it started. One start at a time. Its environment is the engine allowlist plus `HOME`, `LLMSERVER_HOME` and the proxy variables. Also: 64 concurrent requests (then 503), a 60 s idle timeout for clients, `Content-Length` checks, and `/metrics` (requests, in flight, running, started by the gateway; no message content).
- **HTTPS for Open WebUI:** with `WEBUI_TLS_CERT` and `WEBUI_TLS_KEY`, Open WebUI runs as `python -m uvicorn open_webui.main:app --ssl-certfile --ssl-keyfile --forwarded-allow-ips 127.0.0.1` (the same app `open-webui serve` starts; `FROM_INIT_PY=true` as `serve` sets it). Your certificate only: no local CA (keeps it small). The two files are bound read-only into the sandbox.
- **`backup`/`restore`:** one tar (mode 600) of what cannot be downloaded again: settings, `config/`, `trust/records`, ports, pins, skills, Open WebUI data (its SQLite database through SQLite's backup API). `restore` refuses a file with any member outside that list, any link or device, and works only while models and services are stopped.
- **`models prune`:** deletes the files of older commits that llmserver downloaded (from `state/downloads`), keeping every path that a current record or a running model's record uses (`trustpy keep-paths`), and blobs that another snapshot links to (the uninstall logic). Older records go too.
- **Speed:** `list`, `check` and `capacity` check every menu record in one Python start (`enforce-many`), instead of one per entry.
- **Not done, on purpose (KISS):** several copies of one model, per-user keys and rate limits, a local certificate authority, self-update and signed releases, metrics beyond counters, MCP tools.
- **Tests:** real runtime install, real Hugging Face (vLLM file selection, default quant message, no-fetch refusal), a stand-in llama.cpp and Open WebUI, and a stand-in bubblewrap that records its arguments (bubblewrap was not available): engine environment, sandbox arguments, on-demand start and idle stop, `AUTH=key` on the gateway, first Open WebUI start on loopback and the restart to the network, a touched and a changed model file, quoted menu flags, backup and restore (and a refused file), prune with two simulated commits. `bash -n`, shellcheck (warning level, clean) and a parse of every embedded Python program.

### Implementation notes (2.7.0 and 2.7.1): documents and web search

- **Hybrid RAG is Open WebUI's own:** BM25 (`rank_bm25`) and vector search, merged (`EnsembleRetriever`, weight 0.5), then `RerankCompressor` with the reranker. llmserver sets it up: 20 candidates from each search, best 6 kept (`rag.top_k`, `rag.top_k_reranker`). No extra retrieval code in llmserver.
- **Fast reranker:** cross-encoder/ms-marco-MiniLM-L6-v2 at a pinned commit, the six files the CrossEncoder loads, each against a pinned SHA-256, fetched like the embedding model. Measured on two CPU cores for 20 passages: 1.4 s (MiniLM), 7.3 s (mxbai-rerank-xsmall), 29 s (bge-reranker-v2-m3): the best one is not usable on a CPU in-process, hence 2.7.1.
- **Security gap closed:** Open WebUI defaults `RAG_EMBEDDING_MODEL_TRUST_REMOTE_CODE` and `RAG_RERANKING_MODEL_TRUST_REMOTE_CODE` to `True`; llmserver sets both to `False` (and the reranker's auto-update off). Also `FORWARDED_ALLOW_IPS=127.0.0.1` (Open WebUI trusts `X-Forwarded-For` from anyone by default, and it faces the network directly), `ENABLE_LOCAL_WEB_FETCH=False` explicitly, and `STATIC_DIR` in its data folder (it tried to write into its read-only venv at every start).
- **Settings in its database:** Open WebUI 0.12.3 stores config per key in table `config`; environment values only seed missing keys. Before each start (Open WebUI stopped), llmserver writes a managed key only if its value differs from what llmserver wrote last (`webui/llmserver-applied.json`): an admin's change survives restarts until the matching llmserver setting changes. The same values go in the environment for the first start.
- **SearXNG:** no releases, so a pinned commit plus `SEARXNG_TREE`, a SHA-256 over `searx/**` and the requirement files, computed after unpacking: the same check whether the source came from GitHub's archive or (archive host unreachable) `git fetch --depth 1` of the commit. Only `searx/`, the two requirement files and LICENSE are kept; `version_frozen.py` is written so it never calls git. Packages hash-locked (`uv pip compile --generate-hashes` of its pinned requirements, `pip sync --require-hashes`), Python 3.12, 125 MB. Runs granian (WSGI, 1 worker) on `127.0.0.1` only, in bubblewrap, secret in `config/searxng-secret` (600), settings generated each start (limiter off, JSON on, metrics and image proxy off) unless `config/searxng.yml` exists. Off by default and asked at setup: questions leave the computer.
- **Proxies:** both services get the proxy and CA variables, with `127.0.0.1,localhost,::1` added to `NO_PROXY` (Open WebUI's calls to the gateway, the reranker and SearXNG must never go through a proxy); CA files named in the environment are bound into the sandbox (its home is empty).
- **Best reranker (2.7.1):** `llama:gpustack/bge-reranker-v2-m3-GGUF:Q8_0@3093af0…` started by `webui start` as a normal llmserver model (security check, VRAM placement, sandbox) with `--ctx 8192 -- --reranking -b 2048 -ub 2048`, not added to the menu or as the last model. Its record has `ROLE=rerank`; the gateway hides such models from `/v1/models` and routes `/v1/rerank` (also `/rerank`, `/v1/reranking`) only to them. Open WebUI uses `rag.reranking_engine=external` with the gateway URL. It falls back to the fast reranker when llama.cpp is not enabled or the start fails, and `webui stop` stops it only if `webui start` started it.
- **Tests:** 52 cases (`rag_suite`) with the real Open WebUI: settings, pinned-source refusal, git fallback, environment, document question answered first by hybrid search, admin change kept, llmserver change applied, the best reranker through the gateway (stub llama.cpp), fallback, SearXNG in the sandbox and not on the network, real searches, busy port, uninstall. Plus a real run: real bge-reranker-v2-m3 on real llama.cpp ranked a French passage first for an English question (1.9 s on two CPU cores for four passages).

### Implementation notes (2.6.0): the gateway and Open WebUI

- **Why a gateway:** each model has its own port, and Open WebUI stores its connection list in its database at first launch (env changes are ignored afterwards; verified). The gateway (`llmserver gateway`, stdlib Python on llmserver's runtime, default `127.0.0.1:8000`) lists the running models from llmserver's records on every request and forwards by the `model` field, streaming (`/v1/chat/completions`, `/v1/completions`, `/v1/embeddings`, `/v1/responses` only; 64 MB body limit). Loopback clients never need a key; when bound to the network, others need the API key, and it refuses to start on the network with `AUTH=none`. Its log has no message content.
- **Why Open WebUI, not AnythingLLM:** compared on install, design and security (2026-10-22): Open WebUI installs with pip/uv (fits llmserver: pinned, in its own folder, no Docker, no sudo) and has accounts with an admin; AnythingLLM's server is Docker-only (bare metal "not supported"), single-user mode has no password by default, and PostHog telemetry is on by default.
- **Install:** `install webui`: Open WebUI 0.12.3 on Python 3.12.15 (it needs 3.11/3.12), CPU PyTorch, hash-locked (`uv pip compile --generate-hashes`, then `pip sync --require-hashes`), relocatable venv in `tools/open-webui/<ver>` (2.4 GB). Its embedding model (all-MiniLM-L6-v2) is fetched once at a pinned commit, only the ten files sentence-transformers loads, each against a pinned SHA-256 (Open WebUI's own first-start download also takes pickle, ONNX, TF and other copies). `SENTENCE_TRANSFORMERS_HOME` (re-read at each start, so a moved home still works) points at that cache.
- **Run:** clean environment (`env -i`; no user tokens), `OFFLINE_MODE`/`HF_HUB_OFFLINE` (no network calls to Hugging Face at run time; verified), only the gateway as its connection (Ollama API off), community sharing and version check off, a generated `WEBUI_SECRET_KEY` (600), `DEFAULT_USER_ROLE=pending`. Open WebUI itself makes the first account the admin and closes sign-ups afterwards. Bound to `0.0.0.0:3000` by default (network use is intended); `WEBUI_AUTH=off` only on loopback. bubblewrap: read-only system, empty home and llmserver home, its venv and Python read-only, its data and home folders writable.
- **Integration:** service records in `state/services/`; `ps` shows the services; `autostart on webui` (a oneshot user unit); `uninstall` stops both and keeps `webui/` with `--keep-config`; `versions` lists it.
- **Tests:** 42 cases with the real Open WebUI (account creation, model list via the gateway, a model appearing without reconfiguration, chat, network login, environment, sandbox, no Hugging Face calls), and the gateway with and without the key from the network.

### Implementation notes (2.4.0): files on this computer

- **Local GGUF models** (`llama:/abs/path.gguf`; `~/`, `./` and relative paths are made absolute) go through the same gate with `source: file`: plan (parts of a split model, a matching `mmproj` in the folder), post (GGUF header, not a program, SHA-256, local scanners), record (`<id>@local.json`), and enforcement at every start (size and modification time; a change re-runs the checks). New rule `M-LOCAL-FILE` (ask at both levels, `--accept-risk`); strict still needs `trust approve`, as for every model. No Hub scan results exist for these files: this is stated, and the check records say so.
- The file is never llmserver's: it is not recorded as a download, so `model purge`, `--purge` and `uninstall --purge-models` never delete it; `export` refuses it. The sandbox binds its folder read-only. Clients use the file name (without `.gguf`) as the model id.
- **Engine paths:** `LLMSERVER_<ENGINE>_SOURCE` may be the program or its folder (also `bin/`, `build/bin/`). It counts as a system engine (never changed or deleted). The sandbox binds both the folder a symlinked program is called from and the folder it points to.
- **Release files:** `install --from FILE` recognises the pinned llama.cpp and Ollama release file names and installs them as llmserver's own copy after the pinned SHA-256 check (`LOCAL_SRC`: used before the network; everything else still downloads). Another release is refused with the way to use it as your own engine.
- **M-SIZE:** the Hub describes one GGUF per repository. When a repository holds GGUFs of more than one model (by file-name stem), that parameter count is no ceiling for the selected file, so the check is skipped (it caused a false warning on EldanRing/Winnow-12B).

### Implementation notes (2.3.1): fixes from first use

- **bench** counted only `text` tokens; Ollama's OpenAI endpoint streams a thinking model's tokens as `reasoning`, so no token was seen and the run failed with a bare "ValueError". It now counts text, content and reasoning, falls back to `/v1/chat/completions` when plain completions are missing or empty, and reports the reason with the error.
- **chat** prompt: llmserver's Python (python-build-standalone) uses libedit, which prints colour codes in an `input()` prompt literally; the prompt is plain now. Reasoning is hidden behind a live `thinking...` note and a "thought for Ns" line; `/think` or `--think` shows it.
- **vLLM on a GGUF repository** (`M-NO-WEIGHTS`) now says it is a GGUF repository and gives the llama.cpp command. When a repository has several GGUFs of the same quant, the file named after the repository is preferred.

### Implementation notes (2.3.0): chat

- `llmserver chat [MODEL] [MESSAGE]` talks to a running model through its own OpenAI-compatible endpoint (`/v1/chat/completions`, streamed), with the same API key handling as `env` and `eval`. It uses llmserver's own Python (standard library only); the client code is passed on a separate file descriptor so the user's stdin stays free.
- It never starts a model silently: in a terminal it asks; without one it needs `--yes`. Starting goes through the normal start path (security gate, VRAM guard, sandbox).
- One-shot mode (a MESSAGE argument or a pipe) writes only the answer to stdout, so scripts and agents can use it.
- Only the typed input lines are kept (`state/chat_history`, mode 600, for line editing); answers are not stored unless the user runs `/save`.

### Implementation notes (2.2.0): commands instead of hand-edited files

- **Menu:** `model list|add|rm|purge|edit`. `add` runs the gate's plan step to make sure the name exists (with "did you mean"); `setup` now does the same, which removes the way a mistyped name got into the menu. `rm` asks which entries in a terminal (numbers, ranges, names) and rewrites only those lines. `--purge` / `model purge` delete only files recorded in `state/downloads` for that model and not used by another menu entry (blobs shared with other snapshots are kept, as in uninstall), plus the model's check records; never for a running model, and only with a terminal answer or `--yes`.
- **Settings:** `config list|get|set|unset|edit`. Names are accepted short and lowercase (`port`); an unknown lowercase name is refused with the nearest setting, and engine variables must be in capitals. A new value is checked by running llmserver itself with the value in its environment (the environment wins over the file), so the same validation applies and nothing is written on failure. The file is edited in place (comments kept), stays mode 600, and secrets are masked in listings. `config` works even when the file is invalid, so it can repair it; `LLMSERVER_HOME` and administrator-only keys are refused.
- **Key:** `key show` (masked) and `key new` (asks, lists running models that still hold the old key).
- **Autostart:** `autostart on|off|list` writes `llmserver@.service` with the absolute script path and `LLMSERVER_HOME` when set; instances are named by the systemd-escaped spec, not the menu number. The unit file is removed when no instance is left; `uninstall` already removes it.
- **Command typos:** a bare word within a small edit distance of a command (and not an Ollama name in the menu) is reported as a mistyped command instead of being looked up as a model.
- **Messages** that told the user to set `LLMSERVER_X=...` or edit a file now give the `config set` / `model` command.

### Implementation notes (2.1.1): messages

- **Missing vs gated:** the Hub shows a gated model's details to anyone, so HTTP 401/404 from the revision API means "no such repository" (or private and not visible). That is now `M-NOT-FOUND`, with up to three close names from the Hub (`difflib` over the owner's models and a name search). `M-ACCESS` is kept for HTTP 403 or `X-Error-Code: GatedRepo`.
- **Availability is not a security verdict:** `M-NOT-FOUND`, `M-ACCESS`, `M-NO-WEIGHTS` and a blocking `M-HUB-OFFLINE` print one plain error ending in `[ID]`, not "refused by the security checks". Real rule failures print `security check failed: ... [ID]` and name the exact `--accept-risk` flags.
- **Names:** `:model` means the default engine; a mistyped engine (`vlm:...`) is named; a bad name shows the expected form. A mistyped menu entry points at `config/models`.
- **Network errors** are given in plain words (connection refused, name not resolved, timed out), not as Python exceptions. An unknown size is an info line ("memory check skipped"), not a warning.

### Implementation notes (2.1.0): one folder

- **Layout:** everything llmserver writes is in `~/.llmserver` (`LLMSERVER_HOME`, mode 700): `llmserver.env`, `config/` (menu, api-key, tuning), `logs/` (install.log, `models/`, ollama-pull.log, garak.log), `state/`, `skills/`, `trust/`, and the software (`engines/ runtime/ python/ uv/ bin/ tools/`). Model files stay in the shared caches unless `LLMSERVER_MODEL_STORE=private` (then `models/` in the home). No files in `/tmp`; locks stay in `state/` (cron has no `XDG_RUNTIME_DIR`).
- **Home location:** read only from the environment or `/etc/llmserver_env`. `LLMSERVER_HOME` inside `llmserver.env` is ignored with a warning (the file is inside the home). The old per-path overrides (`CONFIG_DIR`, `STATE_DIR`, `MODELS`, `LOG_FILE`, `ENV_FILE`) are gone.
- **Migration:** one time, automatic, from the XDG layout of 2.0 and older. It is blocked (old paths used for that run, with a warning) while a model started from the old layout is alive. Running-model records are re-pointed at `logs/models/`.
- **Moving the home:** `.llmserver-path` records the last location; on a change, symlinks under the home, `pyvenv.cfg` files, skill records, running records and the agents' skill links are rewritten from the old prefix to the new one.
- **Sandbox:** the home is a tmpfs inside bwrap; only `engines/` and `python/` are bound back, read-only. The engine never sees `llmserver.env`, the API key, logs, state or trust records (tested with the probe stub).
- **Skills:** the real copy is in `$LLMSERVER_HOME/skills/<name>`, with absolute links from `~/.agents/skills` and `~/.claude/skills`. Records carry `links` (a list; the old `link` is still read). `--project` skills are unchanged (`.agents/skills` with a relative link from `.claude/skills`). Old global skills are moved on the next `skills`, `doctor` or upgrade, and only into free or already-ours link places.
- **Uninstall:** deletes the home as a whole, except `llmserver.env` and `config/` with `--keep-config`, `models/` unless the models are purged, and `skills/` if a changed skill is kept. Skills are removed first, while the helper Python can still verify them.
- **Tests:** a sixth suite (33 cases: migration with a running 2.0.0 model, moved home, sandbox cannot read the key or the settings, `MODEL_STORE`, foreign folder refused, uninstall with and without `--keep-config`); the other 194 cases pass on the new layout.

### Implementation notes (2.0.0), differences from this design

- **Bubblewrap only, not `systemd-run`:** user scopes cannot apply the filesystem protections without privileges.
- **What the sandbox gives the engine:**
  - a read-only `/`, with `/dev` kept for the GPUs, and a private `/tmp`;
  - an empty home (tmpfs), with a private writable cache per engine at `~/.local/state/llmserver/sandbox/ENGINE`;
  - read-only binds of llmserver's home and the HF cache, and a read-only bind of the Ollama store (writable before 2.8.7; pulls now use llmserver's own temporary server);
  - an engine from PATH: its folder (a venv: the whole venv), but never the home or a parent of it;
  - no HF token, because engines serve offline;
  - no `--new-session`: stopping a model signals its process group, and engines have no controlling terminal anyway;
  - no `--die-with-parent`: that flag killed the server when the starting llmserver exited.
- **No network limit:** without privileges an engine cannot be given its own network and still listen on the host's port. The manual says so.
- **`LLMSERVER_SANDBOX`:** `auto` (default) uses the sandbox when bwrap works and says so when it does not; `on` refuses to start without it; `off` never uses it. `LLMSERVER_SANDBOX_RW` adds writable folders.
- **`eval`:**
  - 9 built-in probes: 5 indirect prompt injections hidden in a document, and 4 system-prompt-secret extractions, each with a random marker word.
  - `--garak` installs garak 0.17.1 on request: hash-locked, with CPU PyTorch (about 1.7 GB), under `LLMSERVER_HOME/tools`. It runs three probes by default (prompt injection, an injection hidden in a document, jailbreaks), or the ones `--probes` names.
  - Results are kept in the check record (the last 20) and shown by `trust show`. They are information only.
- **Tests:** 23 sandbox and eval cases. A real run of llama.cpp in the sandbox could not read `~/.ssh`, and could not write to `/etc` or the model cache. Real built-in probes, plus a garak install and run through llmserver, against that model. Totals: 17 + 72 + 50 + 32 + 23 = 194 cases.

### Implementation notes (1.9.0), differences from this design

- **What is signed:** `SHA256SUMS` (plain text) is signed, not `manifest.json`. `SHA256SUMS` lists every other member, including the manifest. A machine with no llmserver runtime can then check a bundle with `ssh-keygen -Y verify` and `sha256sum -c` alone, before any Python exists. That is what makes `install --from` possible from nothing.
- **Bundle checks:** a bundle must hold only plain files, and exactly the members `SHA256SUMS` lists (no extras, none missing). Links, directories, absolute paths and `..` are refused before anything is unpacked.
- **Offline installs:**
  - **Engine archives** in a bundle still have to match the pinned checksums in the script, so a bundle that is consistent but altered is refused.
  - **Python** comes through uv's own mirror setting (`UV_PYTHON_INSTALL_MIRROR=file://`), so uv still checks its built-in checksums.
  - **Python packages** install with `--no-index --find-links`, against the same hash locks.
- **Wheels are found by hash:** lock files carry hashes but no URLs. Export searches the lock's indexes, PyPI and (for `+cuXXX`/`+rocm` builds) PyTorch's index for files whose SHA-256 is in the lock and whose tags fit the target Python and platform. All 198 packages of the vLLM CUDA lock resolved this way.
- **Same version on both sides:** a bundle with engines must come from the same llmserver version and CPU architecture; for models only, a different version is a warning.
- **Local scanners:**
  - **Used when on PATH:** `clamscan` (all files), `modelscan` (pickles, only with `ALLOW_PICKLE`) and `gitleaks` (model code and skill scripts).
  - **Semgrep is not used:** its rule sets come from a network registry, which does not fit offline use.
  - **A hit is a block** that `--accept-risk` can override; a missing tool is recorded as `not-run`.
- **SBOM:** CycloneDX 1.6. It includes the checked models as `machine-learning-model` components with their file hashes, and validates against the official schema (cyclonedx-python-lib, strict validator).
- **Tests:** 32 bundle cases, including `install --from` with the network blocked (runtime and llama.cpp). Totals: 17 + 72 + 50 + 32 = 171 cases.

### Implementation notes (1.8.0), differences from this design

- **Rules split and added:**
  - Outside domains are a separate rule, S-DOMAINS (note, or ask under strict), not part of S-PATTERN. Most legitimate skills link to outside documentation, so asking every time would train people to say yes.
  - New rules: S-SCRIPTS (note), S-NO-SKILLMD (block) and S-HUB-OFFLINE (block).
- **GitHub check:** llmserver reads the repository's open issues (`/repos/huggingface/skills/issues`, up to 500) and matches the skill name itself, instead of the search API, which is limited to 10 requests a minute. The result is cached for 24 h. `GITHUB_TOKEN` in the settings file is used when set.
- **`--force`:** replaces or removes a skill that was changed locally, or one that llmserver did not install. Without it, both are refused (exit 3).
- **Mirror:** `LLMSERVER_SKILLS_MIRROR` points at a local copy of the marketplace (`marketplace.json` plus `skills/NAME/`), for air-gapped sites and for tests. The copy's administrator is then responsible for what it lists.
- **The `hf-cli` rewrite also drops whole sections:** `hf skills` and `hf extensions` (both refused through llmserver), `hf update`, and the `hf-mount` section (it installs a separate binary). The marketplace's own `hf-cli` entry is hidden in `skills list`, because `skills add hf-cli` always installs the generated one.
- **Installed files:** no `.hf-skill-manifest.json` marker is written, so a separate `hf skills update` leaves llmserver's skills alone. Files are 644 and folders 755.
- **Tests:** 50 skills cases (local mirror and a simulated GitHub), plus a real run against the Hugging Face skills marketplace (`hf-mem`, `huggingface-papers`). The real GitHub issue check could not be reached from the build sandbox.

### Implementation notes (1.7.0), differences from this design

- **LOCK_MODELS defaults to `off`, not `ask`.** Each record already locks the model to its checked commit, and a start always uses the newest record, never upstream `main`. Writing `@commit` into the menu is now only for copying a menu to another machine. For the same reason, rule M-UNLOCKED was not built.
- **More rules:**
  - M-SCAN-WARN: a yellow scan verdict;
  - M-REMOTE-XREPO: auto_map that points at code in another repository;
  - M-NO-WEIGHTS, M-NOT-FOUND, M-ACCESS and M-GATED;
  - M-NO-HASH: no checksum came from the Hub;
  - M-LOCAL-ONLY and M-ATTACHED: Ollama cases.
- **Scanners in the API:** the raw Hub API (`securityFileStatus`) carries all five scanners per file: avScan (ClamAV/Cisco), protectAiScan, jFrogScan, virusTotalScan and pickleImportScan. The gate reads the raw API, because huggingface_hub drops some of them.
- **M-SIZE:**
  - **GGUF:** a ceiling of 16 bits per parameter (32 for F32), not a per-quantization estimate. Measured: small models reach 5-11 bits per weight even at Q2_K and UD-Q8_K_XL.
  - **Safetensors:** the header must account for the file size exactly (M-FORMAT), which catches data appended to a weight file.
- **Format checks after download:** ELF/PE programs, zip files posing as text, invalid safetensors headers and GGUF magic.
- **llama.cpp download flags are refused:** `-hf`, `--model-url` and the like, so the engine cannot fetch unchecked models.
- **Exit codes:** 3 means refused, 4 means an answer or approval is needed.
- **Tests:** 72 trust cases on a fake Hub, the 17 regression cases, and a real run (Hugging Face → `hf` → check → llama.cpp `-m` → chat completion).
Consolidates `notes-model-security.md` (three reviewed documents, the skills plan and the API findings). The recommended answers to decisions 1–9 are applied as defaults; each one is a setting that can be changed.

---

## 1. Purpose and scope

llmserver downloads three kinds of artifact from the internet:

- **engines:** already pinned and hash-checked since 1.6;
- **models:** for vLLM, llama.cpp and Ollama;
- **skills:** for AI agents.

**Trust** is one mechanism that decides, for every model and skill, whether it may be downloaded and whether it may run. It records why in a file that can be audited.

**It protects against:**
- known-malicious files (malware, unsafe pickles);
- code execution through weight formats;
- unreviewed remote code;
- silent upstream changes;
- files tampered with after download;
- lookalike or swapped files;
- for skills: unlisted sources, hidden instructions and obvious overreach.

**It does not protect against** (stated in the manual and in `trust show`):
- backdoored or poisoned weights, which no file scan finds;
- scanner evasion;
- a compromised local user account;
- the content of Ollama-registry models, for which no scan data exists;
- what an agent does with a skill at run time. Enforcing that is the agent runtime's job.

**Non-goals:** a central enterprise service, numeric risk scores, installing system security tools.

## 2. Concepts

| Term | Meaning |
|---|---|
| Artifact | One model (`engine:repo[:quant]@commit`, or an Ollama manifest digest) or one skill (`skill:name`) |
| Inventory | Every file of the artifact at one commit: path, size, SHA-256, class, and Hugging Face's per-file security result |
| Selection | The subset of the inventory the engine actually needs; only these files are downloaded |
| Finding | `{id, severity, file?, message, overridable}`. Severity is `block`, `ask` or `note` |
| Record | A JSON file per artifact: inventory, selection, findings, decision, who, when. Status `accepted` (automatic) or `approved` (explicit) |
| Level | `SECURITY=standard` (default) or `strict` |

**Decision rule:**
- **Any `block`:** refuse. Only overridable blocks can be accepted, one at a time, with `--accept-risk ID`. The acceptance is written into the record.
- **Any `ask`:** ask the user. `--yes` answers. With no terminal and no `--yes`, refuse.
- **`note`:** shown, and recorded.

**There is no score:** a critical finding always wins.

## 3. Settings

| Setting | Values (default **bold**) | Effect |
|---|---|---|
| `SECURITY` | **standard** \| strict | See the level table in section 5 |
| `SECURITY_FLOOR` | **unset** \| standard \| strict | Read **only** from `/etc/llmserver_env`. The user's level cannot go below it, so an administrator can enforce `strict` |
| `ALLOW_PICKLE` | **off** \| on | Allows pickle-only vLLM repositories (their pickle scan must still be clean) |
| `LOCK_MODELS` | **off** \| ask \| on | On first download, rewrite the menu entry to `repo@commit` (built with `off` as the default; see the 1.7.0 notes) |
| `SKILLS` | **ask** \| on \| off | Whether setup offers the `hf-cli` and `llmserver` skills |
| `SCANNERS` | **auto** \| off | Use `clamscan`, `modelscan` and `gitleaks` if they are on PATH (semgrep was dropped: its rules come from a network registry) |
| `TRUST_SIGNERS` | **unset** \| file | ssh `allowed_signers` file; when set, `import` requires a valid signature |

`VERIFY=require` (the existing content-hash check after a download) stays. Under `strict` it cannot be turned off.

## 4. The gate: one pipeline for every model and skill

```
resolve → inventory → select → check → decide → fetch → post-check → record → (start: enforce)
```

1. **Resolve.** Turn `repo[@rev]` into a commit SHA (`model_info(...).sha`) and record the tag it came from. For skills, read the marketplace entry. For Ollama-registry names, read the manifest digest.
2. **Inventory.** Call `list_repo_tree(revision=sha, expand=True)` with the helper runtime: the path, size, LFS SHA-256 and `security` of every file. A file is classed by extension **and** by a magic-byte check after download:
   - weights;
   - config;
   - tokenizer and template;
   - code (`.py`) and scripts (`.sh`);
   - archives;
   - executables (ELF);
   - other.
3. **Select** (per engine, section 6). Only the selected files are downloaded.
4. **Check.** Apply the rules in section 5 to the inventory, but only to the selected files plus any repository-wide facts.
5. **Decide.** Apply the decision rule above. `llmserver trust check` stops here and downloads nothing.
6. **Fetch.**
   - **What is downloaded:** only the selected files, at the exact commit, with the pinned `hf` (`--revision <sha> --include …`).
   - **Hash check:** every file's SHA-256 is checked against the inventory, not only against the cache blob name.
   - **Ollama `hf.co/…` pulls:** the blob digest must equal the LFS SHA-256 of the GGUF that was checked. Otherwise the pull is deleted and refused.
7. **Post-check.**
   - The magic-byte classification.
   - The size check (rule M-SIZE).
   - Optional scanners (`SCANNERS=auto`): a tool that is not installed is recorded as `not-run`, never as `clean`.
8. **Record.** Write `trust/records/<kind>/<id>.json`, mode 644, go-w, written atomically:
   - **Standard:** status `accepted`, written automatically.
   - **Strict:** needs `trust approve`.

   Each record is also logged to `install.log`.
9. **Enforce at start.** Every start, restart and draft model checks its record.
   - **Checked at every start:** the record exists, the commit matches, and the file sizes match.
   - **Strict:** also requires status `approved`, and the model serves offline.
   - **Full SHA-256 check:** `trust verify` and `doctor --deep` rehash every file.

## 5. Rules

| ID | Applies to | Condition | standard | strict | Overridable |
|---|---|---|---|---|---|
| M-SCAN-UNSAFE | Selected file | Hugging Face result `unsafe`, or the antivirus scan not `safe` | block | block | **no** |
| M-PICKLE-IMPORT | Selected pickle | Any import not marked "innocuous" | block | block | **no** |
| M-SCAN-PENDING | Selected file | `queued` or unscanned | ask | block | yes |
| M-PICKLE-ONLY | vLLM | No safetensors weights, only pickle | block unless `ALLOW_PICKLE=on` | block | yes |
| M-REMOTE-CODE | vLLM | `auto_map` in the config, or `--trust-remote-code` in the flags | ask; approval per commit | block until `trust approve --remote-code` | approve only |
| M-SIZE | Weights | Off by more than 15% from the size expected from the parameter count and data type | ask | block | yes |
| M-EXTRA-EXEC | Repository | Archives, ELF files or scripts in the repository (never downloaded) | note | ask | yes |
| M-UNLOCKED | Model | Started from a moving `main` with no locked commit | note | block | no (lock it) |
| M-MOVED | Model | Upstream commit differs from the record | note (`models outdated`) | note; the old commit keeps serving | — |
| M-HUB-OFFLINE | Model | Hub unreachable, so no scan data | note if a record exists, else ask | block if no approved record | yes |
| M-NO-LICENSE | Model | No license in the card | note | ask | yes |
| M-REGISTRY | Ollama registry | No scan data exists | note | ask; approval is per digest | approve only |
| S-NOT-LISTED | Skill | Not in Hugging Face's `huggingface/skills` marketplace | block | block | **no** |
| S-FILETYPE / S-LINK / S-SIZE | Skill file | A binary, a link, a path that leaves the skill folder, a file over 1 MB, or a skill over 5 MB | block | block | **no** |
| S-ISSUE-SECURITY | Skill | Open issue in `huggingface/skills` naming the skill plus security, malicious or vulnerability | block | block | yes |
| S-ISSUE-OPEN | Skill | Other open issues naming it | note | ask | — |
| S-RECENT | Skill | A file uploaded less than 7 days ago | ask | block | yes |
| S-PATTERN | Skill content | Download-and-run, credential paths, outside domains, `eval`/base64 execution | ask | ask | yes |
| S-UNICODE | Skill content | Zero-width or bidirectional characters, or "ignore previous instructions" | ask | block | yes |
| S-TOOLS | Skill | The tools the skill asks the agent to allow (`allowed-tools`) | note | ask | — |
| S-GITHUB-OFFLINE | Skill | The issue check could not run | ask | block | yes |

The manual lists every rule with its reason. `--json` reports every finding.

## 6. Engine behaviour

**vLLM**
- **Selected files:**
  - weights: `*.safetensors`, `*.safetensors.index.json`;
  - config: `config.json`, `generation_config.json`, `preprocessor_config.json`;
  - tokenizer and templates: `tokenizer*`, `special_tokens_map.json`, `*.model`, `*.tiktoken`, `chat_template*`, `*.jinja`.

  `*.py` is included only with an approved remote-code decision. Pickle weights are included only with `ALLOW_PICKLE=on`.
- **Never downloaded:** `.bin`, `.pt`, `.pth`, `.pkl`, `.ckpt`, `.h5`, `.msgpack`, `.ot`, `.tflite`, `.onnx`, archives, executables.
- **Start:** `--revision <sha> --load-format safetensors`, with `HF_HUB_OFFLINE=1` always, because the gate has already downloaded everything. So vLLM can never fetch unvetted files or code at run time.
- **Remote code:** `--trust-remote-code` is added **only** by llmserver from an approved record. A user flag without one is refused, naming rule M-REMOTE-CODE.

**llama.cpp**
- **Selection:** the chosen quant's GGUF (all split parts) plus the matching `mmproj`.
- **Download and start:** with the pinned `hf`, then `llama serve -m <first part> [--mmproj …]` instead of `-hf`. That gives commit locking, per-file checks and offline serving. Draft models go through the same path.

**Ollama**
- **`hf.co/repo:quant`:** the GGUF is gated as for llama.cpp, then `ollama pull`. The pulled blob digest must equal the checked GGUF's SHA-256.
- **Registry names:** the manifest digest is resolved and recorded. Rule M-REGISTRY applies. Ollama's own digest checks stay.

**Existing models (migration):** the first start after the upgrade runs the gate against the files already cached.
- **Hub reachable:** a record is written as usual.
- **Hub offline, standard:** a `legacy` record with a note.
- **Hub offline, strict:** refused until `trust approve`.

## 7. Commands

| Command | Does |
|---|---|
| `llmserver trust check MODEL\|skill:NAME [--json]` | Runs the gate up to "decide"; downloads nothing |
| `llmserver trust approve MODEL [--remote-code] [--accept-risk ID…]` | Runs the gate, fetches, and writes an `approved` record (`approved_by=$USER@host`) |
| `llmserver trust revoke MODEL` | Marks the record revoked; a running model is told to stop |
| `llmserver trust list [--json]` | All records with status, commit and level |
| `llmserver trust show MODEL [--code] [--json]` | Inventory, findings and decision; `--code` prints the remote-code files |
| `llmserver trust verify [MODEL] [--json]` | Full SHA-256 recheck of the downloaded files |
| `llmserver models outdated` / `models update NAME` | Upstream moved: shows the changed files; `update` runs the gate on the new commit |
| `llmserver export NAME… -o FILE [--with-engines] [--sign KEY]` | Air-gap bundle (section 9) |
| `llmserver import FILE` | Checks the signature (if `TRUST_SIGNERS` is set) and every hash, then places the files and their records |
| `llmserver versions --sbom` | CycloneDX JSON of everything llmserver installed |
| `llmserver hf ARGS…` | The pinned `hf`, in a clean environment, using your normal HF cache and token. Refuses `update`, `extensions install` and `skills add/update` |
| `llmserver skills list\|check\|preview\|add\|update\|remove` | Section 8 |

**Changes to existing commands:**
- `check` gains a security summary line.
- `ps --json` gains `commit` and `trust` (status and record).
- `doctor` checks the records (sizes, status, delisted skills, new issues).
- `doctor --deep` does a full rehash.
- `uninstall` removes the records and only the skill files that still match their checksums.
- `pin`/`unpin` (eviction) is unchanged; commit locking is called *lock* to avoid the clash.

**Exit codes:**
- 0: passed;
- 3: blocked;
- 4: needs an answer or approval and none was given (no terminal, no `--yes`);
- 1: other errors (unchanged).

## 8. Skills

- **Sources:**
  - **`llmserver` skill:** generated from the script itself and versioned.
  - **`hf-cli` skill:** generated by the pinned `hf`, rewritten to `llmserver hf`, with the `curl | bash` line removed. llmserver refuses to install it if any plain `hf` command is left.
  - **Marketplace skills:** installed byte-for-byte as published.
- **The gate:**
  - all S-rules apply, with records in `trust/records/skill/`;
  - skills are installed atomically, with files as `644`/go-w and no execute bit;
  - llmserver never runs a skill's scripts.
- **Scope:** global by default (`~/.agents/skills` plus a link in `~/.claude/skills`, honouring `CLAUDE_CONFIG_DIR`). `--project` for the current folder; `-g` is accepted.
- **Contents of the `llmserver` skill:**
  - what llmserver does;
  - which commands give JSON;
  - how to find a model's port and API key;
  - the OpenAI-compatible endpoints;
  - "if a skill says `hf` and it is not on PATH, run `llmserver hf`; never install `hf`";
  - ask before `stop`, `evict`, `trust approve` or `--accept-risk`;
  - never run `uninstall` or `doctor --fix` unasked.
- **Optional `hf` link:** `llmserver hf --link` puts a small `hf` wrapper at `~/.local/bin/hf`. It's off by default, refused if another `hf` exists, and removed on uninstall.

## 9. Air-gapped transfer

**Bundle:** an uncompressed tar (weights don't compress) containing:

```
SHA256SUMS               # the SHA-256 of every other member (as built in 1.9.0)
SHA256SUMS.sig           # optional: ssh-keygen -Y sign -n llmserver-bundle, over SHA256SUMS
manifest.json            # bundle id, created, llmserver version, creator, artifacts, where each file goes
records/…                # the approval records
blobs/sha256/<hash>      # content-addressed files
engines/…                # with --with-engines: pinned archives, uv, Python builds, locked wheels
```

- **Export** includes only artifacts with an `approved` record (under standard, `accepted` is enough, with a note).
- **Import:**
  1. checks the signature, when `TRUST_SIGNERS` is set (required under strict);
  2. extracts with the `data` filter into staging and checks every SHA-256 against `SHA256SUMS`;
  3. only then places the files: the HF cache layout (`blobs/` and `snapshots/<commit>/`) or the Ollama blob store and manifest;
  4. writes the records, marked `imported` with the bundle id.

  Imported models always serve offline.
- **Engines from the bundle:** `install --from FILE` installs uv, the Pythons, the engines and the wheels with no network (`UV_OFFLINE=1 --find-links`), with the same hashes as online.

## 10. Supply-chain extras

- **SBOM (`versions --sbom`):** CycloneDX 1.6 listing uv, Pythons, every locked wheel (name, version, SHA-256, index) and the engine archives (URL, SHA-256). Trivy or Grype can then scan it.
- **Optional scanners (`SCANNERS=auto`):**
  - `clamscan` on downloaded files;
  - `modelscan` on pickles (only when allowed);
  - `semgrep` and `gitleaks` on approved remote code and skill scripts.

  Results go into the record. llmserver installs none of them.
- **Behaviour testing (later, optional):** `llmserver eval NAME` runs garak from its own hash-locked venv, installed on request, plus a small built-in prompt-injection probe. Results are attached to the record as information. llmserver does not claim to detect backdoors.
- **Sandbox:** built in 2.0.0 with bubblewrap only (see the 2.0.0 and 2.7.2 notes); the network stays shared, because the server must listen on the host's port.

## 11. Record format (version 1)

```json
{
  "schema": 1, "kind": "model", "id": "vllm:Qwen/Qwen3-8B@c1899de2…",
  "engine": "vllm", "repo": "Qwen/Qwen3-8B", "ref": "main", "commit": "c1899de2…",
  "status": "approved", "level": "strict",
  "decided_by": "pavan@pnode001", "decided_at": "2026-10-22T14:03:11Z", "llmserver": "1.7.0",
  "remote_code": false, "accepted_risks": [],
  "files": [{"path": "model-00001-of-00004.safetensors", "size": 4967215360, "sha256": "…",
             "class": "weights", "hub_scan": {"status": "safe", "av": "safe", "pickle": "unscanned"},
             "local_scan": {"clamscan": "not-run"}}],
  "skipped": [{"path": "pytorch_model.bin", "class": "weights-pickle", "reason": "not selected"}],
  "findings": [{"id": "M-EXTRA-EXEC", "severity": "note", "file": "convert.sh", "message": "…"}],
  "expected_weight_bytes": 16384000000,
  "source": {"type": "hub", "bundle": null}
}
```

## 12. Robustness

- **Writes:** records are written atomically under the state lock (fd 8), and the gate runs under the start lock (fd 9). Two starts of one model share one gate run.
- **Hub API failures:** retried 3 times, then M-HUB-OFFLINE. Never treated as "clean".
- **GitHub limits:** the GitHub check is cached for 24 h in `trust/cache/` and respects the rate limit (60 requests an hour without a login). An optional `GITHUB_TOKEN` is read from the env file only.
- **Large models:** inventory and checks are metadata-only. Hashing runs once at download (streamed) and again only on `verify` or `--deep`.
- **Parsing:** all JSON is parsed in the helper Python. Nothing from the network is ever evaluated by bash.
- **Interrupted downloads:** staged files are deleted, so nothing is half-recorded.

## 13. Tests (added to the suite)

The fake Hub (`fakehub.py`) gains per-file `security`, commits, `auto_map` and skills buckets. Cases:

- **Scan results:** safe, queued, unsafe, an unsafe pickle import, and pickle-only with `ALLOW_PICKLE` on and off.
- **Selection:** pickle and TensorFlow/Flax/ONNX copies are not downloaded, and `--load-format safetensors` is set.
- **Remote code:** a user `--trust-remote-code` is refused; approval is per commit and is lost on upstream change.
- **Commits:** locking, the `outdated` list, and the menu rewrite.
- **Integrity:**
  - an M-SIZE mismatch;
  - a tampered blob caught by `verify`;
  - a size mismatch refused at start;
  - an Ollama digest that differs from the checked GGUF;
  - a llama.cpp split GGUF started with `-m`;
  - a draft model gated.
- **Levels:** `strict` without approval, with approval, and offline; `SECURITY_FLOOR` cannot be lowered.
- **Bundles:** export/import round trip; a tampered blob, a bad signature and a missing signature under strict are refused.
- **Skills:**
  - every S-rule, the `hf-cli` rewrite check, and atomic install;
  - uninstall removes only unchanged files;
  - `hf` passthrough refusals.
- **Output:** the SBOM validates against the CycloneDX schema; `--json` shapes; exit codes 3 and 4.
- **Regression:** the existing 17 cases still pass, and shellcheck is clean.

## 14. Releases

| Version | Contents |
|---|---|
| **1.7.0** | Gate, inventory and selection, all M-rules, commit locking, remote-code approval, automatic records, `trust check/approve/revoke/list/show/verify`, `models outdated/update`, llama.cpp `-m` switch, Ollama digest match, migration, `SECURITY`/`SECURITY_FLOOR`/`ALLOW_PICKLE`/`LOCK_MODELS` |
| **1.8.0** | Skills (all S-rules), `llmserver hf`, the `llmserver` and `hf-cli` skills, the optional `hf` link, `SKILLS` setting |
| **1.9.0** | `export`/`import`/`install --from`, signatures, `versions --sbom`, optional scanners |
| **2.0.0** | Sandbox, `eval` (garak) |
| **2.1.0** | One folder (`~/.llmserver`), migration, movable home, sandbox hides the home |
| **2.1.1 to 2.8.6** | See the table at the top of this document |

Each release updates `document.md` (ASD-STE100):
- a new chapter "Trust: security of models and skills";
- tasks for check, approve, lock, update, export and import;
- undo steps (revoke, remove a skill, remove records);
- reference tables for the rules, exit codes and record format;
- a limits section listing what is not protected.

## 15. Defaults applied (from decisions 1–9)

1. `SECURITY=standard`; `strict` available, and enforceable with `SECURITY_FLOOR`.
2. Pickle-only vLLM repositories are refused (`ALLOW_PICKLE=off`).
3. llama.cpp switches to the pinned `hf` download plus `-m`.
4. `LOCK_MODELS=ask` (built as `off`: each record already locks the commit).
5. The sandbox comes after 1.9 (built in 2.0.0, hardened in 2.7.2).
6. Approval records are required under `strict`; under `standard` they are written automatically.
7. Air-gapped export and import are included (1.9).
8. Bundle signatures with `ssh-keygen -Y`, required under `strict` when importing.
9. Behaviour testing later, optional.

## Keys by role and the Ollama front (2.8.7)

**Problem.** Up to 2.8.6, one key (`config/api-key`) was given to every engine, the gateway and Open WebUI. Code running inside one model could read it from its environment, then call the gateway, every other model, and (with `GATEWAY_AUTOLOAD=on`) start models through the gateway. Ollama had no authentication at all: any local process could pull an unchecked model past the trust gate, or delete models, through a running `ollama serve`.

**Keys by role.**

- **Client key:** `config/api-key`, unchanged. Clients, Open WebUI and `env gateway` use it. The gateway accepts only this key and never forwards it.
- **Engine key:** `apply_auth` makes a new random key (`sk-llmserver-engine-…`) at every start, under the same conditions as before (`AUTH=key`, or `auto` off loopback). It is written to `state/running/keys/PORT.key` (mode 600, folder 700) before the engine starts, and given only to that engine (`LLAMA_API_KEY` / `VLLM_API_KEY`), or read from the file by the Ollama front. `state/` is under the llmserver home, which is a tmpfs in every sandbox.
- **Readers:** the gateway reads the engine key of each backend from the key file and forwards with it. `rec_key` (for `env`, `chat`, `bench`, `eval`) and `kcurl` (Ollama load, ps, unload; llama.cpp `/props`, vLLM `/v1/models`) do the same. `kcurl` sends the header from a file descriptor, so the key is never in a command line.
- **Lifecycle:** a stop removes the file. A failed start puts the previous key of the port back, so a model a rollback restarts keeps working. Records carry `KEYS=engine`. A model started by 2.8.6 or older has no key file and no marker, so the readers fall back to the client key for it until it restarts.
- **Admin actions** (start, stop, pull, delete, trust) are CLI-only. The gateway has no admin routes; autoload starts only checked menu models, and only for a request the gateway accepts: with `AUTH=key` (the default) that needs the client key, which model code no longer has.

**The Ollama front.**

- `ollama_front_plan` runs `ollama serve` behind `ollama-front.py` (stdlib Python on llmserver's runtime, outside the sandbox). The front leads the process group, listens on the model's `HOST:PORT`, and starts the sandbox as its child. Stops, adoption (`LLMSERVER_SERVED_*` markers), snapshots and rollback see the front as the server; `engine_of_pid` recognises it.
- **Routes:** open without a key: `GET /`, `HEAD /`, `GET /api/version` (health). With the engine key: `GET /api/tags`, `/api/ps`, `/v1/models[/…]`; `POST /api/chat`, `/api/generate`, `/api/embed`, `/api/embeddings`, `/api/show`, `/v1/chat/completions`, `/v1/completions`, `/v1/embeddings`, `/v1/responses`. Everything else is 403, logged without content. A request naming another model than the server's own is 404, so a running server can't load an unchecked model from the shared store. Chunked request bodies are refused (411), bodies over 64 MB too (413).
- **In the sandbox:** bubblewrap also gets `--unshare-net`. `ollama-shim.py` (bound read-only, run on the runtime's own interpreter) starts `ollama serve` on `127.0.0.1:11434` inside that namespace and relays a Unix socket, `state/sock/PORT/ollama.sock` (folder 700, socket 600), to it. Nothing outside the namespace can reach the daemon over TCP, and the daemon can't reach the network.
- **Without the sandbox:** the daemon listens on a random `127.0.0.1` port behind the front, and llmserver warns that local programs can reach it.
- **Pulls:** `ollama_addr` no longer reuses a running server (its front refuses pulls). Pulls go through a temporary `ollama serve` that llmserver starts after the trust checks and stops after the pull; the post-pull check compares the store with the manifest.

**Tested** (CPU, bubblewrap 0.9): llama.cpp with a tiny GGUF and a fake Ollama binary with a fake registry, through the real start path. The engine accepted only its engine key (client key 401); the gateway accepted only the client key (engine key 401) and forwarded to both engines; the client key was in no engine's environment; restarts made a new engine key that the gateway picked up; `key new` needed no restart. The Ollama front refused pull, delete, create and blobs (403) also with the key, refused requests without the key (401) and requests for another model (404). Port 11434 was not reachable from the host, and the socket folder was mode 700. `ps`, `env`, `chat`, `eval`, `stop` and `doctor` worked. Not tested here: a real Ollama binary, GPUs.

