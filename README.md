# llmserver

**Run local LLMs on Linux with one command. Every download is checked, every engine is sandboxed, and each model gets its own OpenAI-compatible endpoint.**

![version](https://img.shields.io/badge/version-2.8.7-blue) ![platform](https://img.shields.io/badge/platform-Linux%20x86--64%20%7C%20ARM64-lightgrey) ![license](https://img.shields.io/badge/license-Apache--2.0-green)

llmserver is a single bash script. It installs and runs **llama.cpp**, **vLLM** and **Ollama** for you. Before a model starts, llmserver:

- checks that the model fits your GPUs;
- picks the GPU and port;
- checks every file against Hugging Face's scans and SHA-256 checksums.

Optional add-ons:

- a web chat for your team (**Open WebUI**), with document search;
- a terminal in that chat where models run commands and edit files (**Open Terminal**), in the sandbox;
- private web search (**SearXNG**);
- one gateway address for all your models.

Its design rules:

- **One script.** No Docker, no sudo, no system packages, no system Python.
- **Everything pinned and checked.** Each download is checked against a fixed SHA-256, and Python packages come from hash-locked lists. You can choose other versions; they are checked the same way.
- **Safe by default.** The engines run in a sandbox with a clean environment. Models must pass security checks before they start.
- **Self-contained.** Everything lives in `~/.llmserver`. `llmserver uninstall` removes it.

> The full operator manual is [`document.md`](document.md). This README is the short version.

## Security highlights

- **Every download is checked.** Engines and Python packages are pinned by SHA-256. Each model is resolved to an exact commit, checked against Hugging Face's scans, read for malicious code and templates, and hashed again after the download. In `strict` mode (the default) you approve it before its first start.
- **Every engine runs in a sandbox.** It gets a read-only system, an empty home, no other disks, only the GPU devices, its own processes and a clean environment. It never sees your tokens, cloud keys, `~/.llmserver` or your files.
- **Keys are split by role (new in 2.8.7).** You use one **client key** for the gateway. Each engine gets its **own internal key**, made fresh at every start, which only llmserver and the gateway can read. Code inside a model can therefore reach only its own port: never the gateway, never the other models, and it can't start models through the gateway.
- **Ollama is never exposed directly (new in 2.8.7).** Ollama has no keys, so llmserver runs each Ollama server behind a small proxy of its own, the front. It checks the key and passes on only inference requests for that one model. It refuses `pull`, `push`, `create`, `copy`, `delete` and blob uploads. Inside the sandbox the daemon runs in its own network namespace, reachable only through a private Unix socket. Models are pulled only by llmserver, after the trust checks.
- **Secure defaults.** `sandbox on`, `security strict` and `auth key` come without any `config set`. `llmserver doctor` reports anything weaker, with the command that restores it.

For you, the workflow stays the same: one key and one address (`eval "$(llmserver env gateway)"`). See [Security](#security) for the details and the [limits](#limits).

---

## Contents

1. [Security highlights](#security-highlights)
2. [Quick start](#quick-start)
3. [Web chat for your team (Open WebUI)](#web-chat-for-your-team-open-webui)
   - [A terminal for the models](#a-terminal-for-the-models-on-by-default)
4. [One address for all models (gateway)](#one-address-for-all-models-gateway)
5. [Everyday commands](#everyday-commands)
6. [Manage models](#manage-models)
7. [Several models on your GPUs](#several-models-on-your-gpus)
8. [Share models on the network](#share-models-on-the-network)
9. [Documents and web search in the chat](#documents-and-web-search-in-the-chat)
10. [Speed: benchmark and speculative decoding](#speed-benchmark-and-speculative-decoding)
11. [Security](#security)
12. [Computers without internet](#computers-without-internet)
13. [Automation, scripts and AI agents](#automation-scripts-and-ai-agents)
    - [Start at boot](#start-at-boot)
14. [Engines: install, upgrade, roll back](#engines-install-upgrade-roll-back)
    - [Choose versions](#choose-versions)
15. [Settings](#settings)
16. [Back up, restore and move](#back-up-restore-and-move)
17. [Troubleshooting](#troubleshooting)
18. [Uninstall](#uninstall)
19. [Reference](#reference)
20. [License](#license)

---

## Quick start

### Requirements

| Item | Requirement |
|---|---|
| System | Linux x86-64 or ARM64. WSL2 and containers work |
| Shell and tools | bash 4.4+, curl, tar, gzip, coreutils, findutils, grep, sed, awk |
| C library | glibc 2.35+. glibc 2.39+ for the CUDA llama.cpp builds and for vLLM on AMD |
| GPU (optional) | NVIDIA driver with `nvidia-smi`, or the AMD `amdgpu` driver (vLLM and Ollama on AMD also need `amdkfd`). No GPU: llama.cpp on the CPU |
| Sandbox | `bubblewrap`, needed by the default settings (`sudo apt install bubblewrap`). Without it, nothing starts until you install it or turn the sandbox off |
| Recommended | `yara`, `ss` or `lsof`, `flock`, `setsid`, `timeout` |
| Disk | About 200 MB for the runtime, plus 25–800 MB for llama.cpp, 1.5–2.6 GB for Ollama and 10.5–14 GB for vLLM, plus the size of each model and 10% |

You do not need Python. llmserver installs its own.

### Install

Download `llmserver` and `SHA256SUMS` for a release tag, check, and install:

```bash
V=2.8.7                                                   # the release you want (see the Releases page)
curl -fsSLO "https://raw.githubusercontent.com/pavansreddy/llmserver/$V/llmserver"
curl -fsSLO "https://raw.githubusercontent.com/pavansreddy/llmserver/$V/SHA256SUMS"
sha256sum -c --ignore-missing SHA256SUMS                  # must show: llmserver: OK
chmod +x llmserver && mkdir -p ~/.local/bin && mv llmserver ~/.local/bin/
llmserver --version                                       # llmserver 2.8.7
```

These URLs read the files committed at the release tag, so they work whether or not the release has files attached. When a release does list `llmserver` and `SHA256SUMS` under *Assets*, downloading those is the same thing.

### Set up

```bash
llmserver setup
```

The setup finds your GPUs and asks a few questions: which engines to use, local or network access, the first port, the context size, and your first models. Press Enter to accept a default. It then shows the security settings and checks that the sandbox works. It shows the install plan and its size, and installs after you type `y`. At the end, it offers to install Open WebUI.

### Secure by default

Since 2.8.5, a new installation uses these settings without any `config set`:

| Setting | Default | Effect |
|---|---|---|
| `sandbox` | `on` | Engines, Open WebUI, SearXNG and Open Terminal run only in the bubblewrap sandbox. No sandbox, no start |
| `security` | `strict` | Each model is checked, then needs `llmserver trust approve MODEL` before its first download. Unknowns are refused |
| `auth` | `key` | Every client needs a key, also on this computer: the client key at the gateway, and each engine's own key at its port (Ollama too, through its front) |
| `yara_rules` | `/etc/llmserver/yara` | YARA rules in that folder run on downloaded code and text. An empty or missing folder is skipped |

`llmserver doctor` reports each setting that is weaker than its default, with the command that restores it.

**Upgrading from a version before 2.8.5** (also the 2.8.3 and 2.8.4 of 24 and 25 November, which 2.8.6 includes): the settings file of an older setup does not name `sandbox` and `security`, so the new defaults apply to it. The first run says so once and shows the way back. Models that you checked before need `llmserver trust approve MODEL` once. `auth` stays as your setup wrote it; `doctor` shows `llmserver config set auth key` if it is not `key`. Running `llmserver setup` again now keeps your security settings.

### Run your first model

```bash
llmserver check llama:ORG/REPO-GGUF:Q4_K_M          # will it fit? (no download)
llmserver trust approve llama:ORG/REPO-GGUF:Q4_K_M  # check, download, approve (shows the findings)
llmserver llama:ORG/REPO-GGUF:Q4_K_M                # start
llmserver ps                                        # running models, ports, state
```

### Use it

```bash
llmserver chat                               # chat in the terminal
llmserver gateway start                      # one address for every model
eval "$(llmserver env gateway)"              # sets OPENAI_BASE_URL and OPENAI_API_KEY (the client key)
curl -s "$OPENAI_BASE_URL/chat/completions" \
  -H "Authorization: Bearer $OPENAI_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model":"MODEL-ID","messages":[{"role":"user","content":"hello"}]}'   # an id from /v1/models
llmserver stop 1                             # stop it
```

Any OpenAI-compatible client works with the gateway, or with one model's own `http://HOST:PORT/v1`. `eval "$(llmserver env 1)"` gives that model's port and its own engine key. That key opens only that port, and it changes every time the model restarts, so the gateway is the better choice for programs.

### Which engine?

| Engine | Models | Best for |
|---|---|---|
| **llama.cpp** | GGUF repos on Hugging Face, or a GGUF file on your disk | NVIDIA, AMD or CPU. Can split a model between GPU and CPU |
| **vLLM** | Hugging Face repos (safetensors, AWQ, GPTQ, FP8) | Highest throughput. Can split a model across GPUs. Needs the whole model on the GPU |
| **Ollama** | The Ollama library, or `hf.co/...` GGUF repos | Simple model management. Splits between GPU and CPU automatically |

If you leave out the engine, llmserver picks one: a name with `gguf` or `:QUANT` goes to llama.cpp, a name without `/` goes to Ollama, and other Hugging Face names go to vLLM.

---

## Web chat for your team (Open WebUI)

```bash
llmserver webui
```

The first run installs Open WebUI 0.12.3 (about 2.5 GB) and starts it with the gateway. Then:

1. **Create the admin account.** The first start asks for it in the terminal (email, name, password) and creates it before Open WebUI listens, so it opens on `0.0.0.0:3000` right away. If other computers cannot connect, open the port in the firewall.
   - Skipped it, or started without a terminal? Open WebUI stays on `127.0.0.1:3000` until the account exists, so nobody on the network can take it first. Run `llmserver webui admin`, or create it in the browser on the server and run `llmserver webui restart`.
2. **Add people** in *Admin Panel → Users*, or turn on sign-ups (new accounts wait for your approval).
3. **Start models** with `llmserver MODEL`. Open WebUI shows every running model at once.

| Task | Command |
|---|---|
| Status / stop | `llmserver webui status` · `llmserver webui stop` |
| Create the admin account (no accounts yet) | `llmserver webui admin` |
| Apply changed `webui_*` settings | `llmserver webui restart` |
| This computer only | `llmserver config set webui_host 127.0.0.1` |
| Another port | `llmserver config set webui_port 8443` |
| HTTPS with your certificate | `llmserver config set webui_tls_cert /path/cert.pem` and `webui_tls_key /path/key.pem` (mode 600), then restart |
| Start at login | `llmserver autostart on webui` |

How llmserver sets up Open WebUI:

- Everyone needs an account.
- It connects only through the gateway.
- It is offline at run time. Its embedding and reranker models are pinned and checked.
- Community sharing and update checks are off.
- It runs in the sandbox and can write only to `~/.llmserver/webui`.
- It gets none of your tokens.
- It cannot fetch pages on your private network.
- It comes with a terminal for the models (Open Terminal), in the sandbox, in its own workspace. Every account can use it. `llmserver config set webui_terminal off` removes it.

To run a different Open WebUI version, see [Choose versions](#choose-versions).

> Open WebUI has its own license. Keep its branding if more than 50 people use it in 30 days, unless you have an enterprise license.

### A terminal for the models (on by default)

Open WebUI comes with Open Terminal: models run commands and edit files, and people see the files beside the chat. Choose it with the terminal button in a chat. The model needs tool calling and a context of 16k or more.

It runs in the sandbox: a read-only system, a workspace in `~/.llmserver/webui/terminal/home` as its home, no view of your files or llmserver's settings, network access for `pip` and `git`. It listens on `127.0.0.1:8889`; people reach it through Open WebUI.

| Setting | Effect |
|---|---|
| `webui_terminal on` (default) | In the sandbox. Without bubblewrap, Open WebUI starts without a terminal |
| `webui_terminal host` | No sandbox: models get your full user rights |
| `webui_terminal off` | No terminal |

> Every account shares one workspace. Limit who can use it in *Settings → Admin → Integrations → Open Terminal*. A model in the terminal does what the chat, or a document it reads, tells it to: keep secrets out of the workspace.

---

## One address for all models (gateway)

Each model has its own port. The gateway puts all of them behind `http://127.0.0.1:8000/v1`. Clients choose a model by name, as `GET /v1/models` lists it.

```bash
llmserver gateway start          # Open WebUI starts it for you
```

**Start models on demand.** The gateway can start a menu model when a request names it, and stop it again when it is idle:

```bash
llmserver config set gateway_autoload on
llmserver config set gateway_idle_stop 30      # minutes; 0 = never
llmserver gateway stop && llmserver gateway start
```

The gateway starts only models that already passed the security checks on this computer. It never downloads a model or answers a security question, so start a new model once yourself.

| Topic | Details |
|---|---|
| Network | `llmserver config set gateway_host 0.0.0.0`. Clients on the network must send the client key |
| Keys | Clients send the client key (`config/api-key`, `llmserver env gateway`). The gateway forwards each request with that engine's own key, so a model never sees the client key |
| Limits | 64 requests at once (more get 503). A client that sends nothing for 60 s is disconnected |
| Monitoring | `curl -s http://127.0.0.1:8000/metrics` (Prometheus): requests, in flight, models running, models started by the gateway |
| Log | `~/.llmserver/logs/gateway.log`: one line per request, never the message text |

---

## Everyday commands

| Command | What it does |
|---|---|
| `llmserver` | Shows the menu and starts the model you pick |
| `llmserver MODEL` | Starts a model (menu number or name) |
| `llmserver ps` | Running models |
| `llmserver stop MODEL` · `stop all` | Stops models |
| `llmserver chat [MODEL] ["question"]` | Chats in the terminal. With a question or a pipe, it prints only the answer |
| `llmserver env [MODEL]` | Prints the client variables |
| `llmserver logs MODEL` · `llmserver log` | Model output · llmserver activity (`--errors` for problems only) |
| `llmserver check [MODEL]` | Hardware and a fit verdict, without a download |
| `llmserver capacity` | GPU memory, what is on each GPU, what still fits |
| `llmserver doctor [--fix]` | Health check and repair |

Useful start options:

| Option | Effect |
|---|---|
| `--ctx N` · `--ctx fit` | Context size, or the largest context that fits in free GPU memory |
| `--port N` | A fixed port (a model keeps its port anyway) |
| `--restart` | Restarts a running model with new options |
| `--foreground` | Shows the server output. Ctrl-C stops it |
| `-n` | Shows the plan and changes nothing |
| `-- FLAGS` | Passes flags to the engine |

Chat commands: `/think` (show reasoning), `/reasoning low|medium|high|none`, `/system TEXT`, `/clear`, `/retry`, `/save FILE`, `"""` for multi-line messages, `/exit`.

---

## Manage models

### The menu

```bash
llmserver model add vllm:Qwen/Qwen3-8B                        # checks that the name exists
llmserver model add llama:ORG/REPO-GGUF:Q4_K_M -- -c 65536    # with engine flags
llmserver model add llama:google/gemma-4-E4B-it-qat-q4_0-gguf  # no Q4_K_M, only Q4_0: added as ...:Q4_0
llmserver model list
llmserver model rm 4 [--purge]                                # --purge also deletes its files
llmserver model edit                                          # edit in $EDITOR, then validated
```

The menu is `~/.llmserver/config/models`, with one model per line. After the model name, a line can hold:

- engine flags;
- `port=N`;
- `draft=MODEL` and `draft-n=N`.

Quote values that have spaces. A model you start by name is added to the menu automatically.

### Model names

| Name | Engine |
|---|---|
| `llama:ORG/REPO[:QUANT][@COMMIT]` | llama.cpp (Q4_K_M by default; `model add` uses the only quant of a repo without Q4_K_M) |
| `vllm:ORG/REPO[@REVISION]` | vLLM |
| `ollama:NAME[:TAG]` · `ollama:hf.co/ORG/REPO[:QUANT]` | Ollama |
| `~/models/file.gguf` | llama.cpp, from your disk |

### A GGUF file on your disk

```bash
llmserver model add ~/models/MyModel-Q8_0.gguf
llmserver 3
```

On the first start, llmserver:

- checks that the file is a real GGUF file;
- records its SHA-256;
- runs the local scanners, if they are installed.

It never copies, moves or deletes your file. Split files (`-00001-of-0000N`) and a vision projector (`mmproj-*.gguf`) in the same folder are found automatically.

### Download, update and clean up

```bash
llmserver download MODEL        # check and download now; running models keep running
llmserver models outdated       # which models changed upstream
llmserver models update MODEL   # check and download the new commit
llmserver MODEL --restart       # use it
llmserver models prune -n       # show the files of older commits
llmserver models prune          # delete them (files still in use are kept)
```

A model never moves to a new commit by itself. To pin a menu entry to a commit, add `@COMMIT` to it, or run `llmserver config set lock_models on`.

### Where model files live

By default, model files go to the standard caches (`~/.cache/huggingface/hub` and `~/.ollama/models`), so other tools can use them too.

To keep them in `~/.llmserver/models` and still let other tools find them:

```bash
llmserver config set model_store private
llmserver models share on -n     # show the plan
llmserver models share on        # adds HF_HUB_CACHE and OLLAMA_MODELS to ~/.profile (and bash/zsh files)
. ~/.profile                     # or log in again
llmserver models share           # status
```

`models share off` removes these lines, and `uninstall` removes them too. Each line applies only while its folder exists. Models in the old caches are not moved; each one downloads again on its next start. systemd services and the fish shell don't read these files: give a service `Environment=` in `systemctl --user edit`, and in fish use `set -Ux`.

---

## Several models on your GPUs

llmserver plans GPU memory for you. It places each new model on the GPU with room for it, next to the models that are already running.

```bash
llmserver 1 && llmserver 2    # each model gets the next free port and the best GPU
llmserver capacity            # per-GPU memory and what fits ("fits now", "fits after stopping", "never fits")
```

**When the GPUs are full,** llmserver follows `evict`:

| `llmserver config set evict …` | In a terminal | Without a terminal |
|---|---|---|
| `ask` (default) | Shows which models must stop, and asks | Refuses |
| `lru` | Stops the least recently used models | Same |
| `never` | Refuses | Same |

For a single start, you can override this:

- `--evict`: stop models without asking.
- `--offload`: put part of the model on the CPU instead of stopping anything.

If a new model fails to start, llmserver restarts the models it stopped, on the same ports.

| Task | Command |
|---|---|
| Protect a model from eviction | `llmserver pin 1` · `llmserver unpin 1` |
| One model at a time | `llmserver config set max_models 1` and `evict lru` |
| Use only some GPUs | `llmserver config set gpus 0,2` (masks such as `CUDA_VISIBLE_DEVICES` are also obeyed) |

**Verdicts:**

| Verdict | Meaning |
|---|---|
| `GOOD` | Fits on the GPU with 10% to spare |
| `TIGHT` | Fits, but long prompts may fail |
| `OFFLOAD` | Part runs on the CPU (slow) |
| `CPU` | No usable GPU (slow) |
| `NO` | Will not run on this computer |
| `UNKNOWN` | Size unknown |

`vram_guard` (`off`, `warn`, `enforce`, `strict`) decides which verdicts are refused.

---

## Share models on the network

```bash
llmserver config set host 0.0.0.0
llmserver MODEL --restart
llmserver gateway start       # with gateway_host 0.0.0.0: one address and key for every model
llmserver env gateway         # clients need OPENAI_API_KEY (the client key)
```

Then open the ports in your firewall.

| Topic | Details |
|---|---|
| API key | Required for every client (`auth key`, the default). `llmserver key show` shows where the client key is. `llmserver key new` replaces it, and the gateway uses the new one at once. The engines keep their own keys |
| Shared computer | `llmserver config set auth key`: every client needs the key, also on `127.0.0.1`. `doctor` warns when other accounts can log in |
| Ollama | Ollama can't check a key, but llmserver's front for it can: an Ollama model on the network needs its key like any other, and model management is refused there. An attached Ollama daemon (`ollama_attach`) is yours and is not protected by llmserver |
| Encryption | The key does not encrypt traffic. On untrusted networks, put a TLS proxy in front |

---

## Documents and web search in the chat

### Hybrid document search (on by default)

Open WebUI finds passages in your documents in three steps:

1. A keyword search (BM25) and a meaning search each find 20 passages.
2. The two lists are merged.
3. A reranker scores each passage, and the best 6 go to the model.

| `llmserver config set webui_reranker …` | Reranker | Use it for |
|---|---|---|
| `fast` (default) | ms-marco-MiniLM-L6-v2 on the CPU (91 MB) | English. About 1.5 s for 20 passages |
| `best` | bge-reranker-v2-m3 on llama.cpp (0.6 GB), pinned and checked | Many languages and the best order. Use a GPU |
| `off` | None | Very little memory |

Apply the change with `llmserver webui restart`. With `best`, the reranker shows up in `llmserver ps` as `rerank`. Set `webui_rag vector` to use only the meaning search.

### Web search (off by default)

```bash
llmserver config set webui_search on
llmserver webui restart
```

The first run installs a private SearXNG (about 150 MB), pinned to a checked commit. It runs on `127.0.0.1:8888`, in the sandbox, and only Open WebUI can use it. In a chat, click **Web Search**.

> Search questions go to public search engines, and Open WebUI reads the result pages. Turn this on only if your users are allowed to do that.

To choose the search engines, copy `~/.llmserver/webui/searxng/settings.yml` to `~/.llmserver/config/searxng.yml` and edit the copy.

---

## Speed: benchmark and speculative decoding

```bash
llmserver bench 1                 # TTFT, prompt and decode speed, TPOT, ITL p50/p90/p99, E2E, plus one real question
llmserver bench 1 --reasoning low # measure the real question at a reasoning level
llmserver bench --history         # compare runs
```

After one benchmark, `check` and `list` estimate the speed of your other models.

**Speculative decoding** uses a small draft model from the same family:

```bash
llmserver llama:ORG/BIG-GGUF:Q4_K_M --draft llama:ORG/SMALL-GGUF:Q4_K_M
llmserver vllm:ORG/REPO --draft ngram        # vLLM prompt lookup, no draft model
```

Compare with `--no-draft`. Ollama has no speculative decoding.

---

## Security

### What happens before every download

1. llmserver resolves the exact commit on Hugging Face.
2. It reads each file's size, SHA-256 and scan results (ClamAV, pickle scan, Protect AI, JFrog, VirusTotal).
3. It selects only the files the engine needs. For vLLM that means safetensors and config files: no pickle files, code or archives.
4. It reads the config files, chat templates and, for a model with its own code, that code, **before** downloading anything (see [content checks](#content-checks-against-malicious-repositories)).
5. It applies the [rules](#security-rules) and decides: **pass**, **ask** or **refuse**.
6. It downloads at that commit and checks size, format and SHA-256 again. For GGUF files it also checks the chat template inside the file.
7. It writes a **check record**. Later starts use the record, with no network needed.

<a name="content-checks"></a>
### Content checks (against malicious repositories)

These catch what malicious Hugging Face repositories have used, such as the ARTEX-built ones JFrog reported in November 2026: code that runs at load time, harvests the environment and commits it to the attacker's own Hub repository.

| Finding | Rule | `standard` | `strict` |
|---|---|---|---|
| Code that uploads to the Hub, reads `/proc/*/environ`, a service-account token or credential files (`~/.ssh`, the HF token, `~/.llmserver`), or embeds an `hf_…` / base64 `aGZf…` token | M-CODE-EXFIL | Refuse, no override | Refuse |
| Code that runs commands, `exec`/`eval`, unpickles, decodes hidden blobs, opens connections or loads native code | M-CODE-RISK | Ask (lines shown) | Refuse |
| A chat template with sandbox escapes (`__globals__`, `attr`, `popen`, …), in configs, `.jinja` files or GGUF metadata | M-TEMPLATE | Refuse | Refuse |
| A config file that is not valid JSON (it hides `auto_map` from loaders and scanners) | M-CONFIG-INVALID | Refuse, no override | Refuse |
| Code from a repo under 30 days old or with under 1,000 downloads, an account under 90 days old, or a one-member unverified org | M-NEW-SOURCE | Ask | Refuse |
| `auto_map` in the tokenizer or processor config, not only `config.json` | M-REMOTE-CODE | Approval | Refuse |

Each finding names the file and line. The checks look for known tricks, so read code before you approve it: `llmserver trust show MODEL --code`.

At each start, llmserver compares each file's size and modification time with the record. If only the time changed, it hashes the file again.

### Keys and access to the models

llmserver splits the key by role, so that a model that runs bad code can't use it to reach anything else:

| Key | Who has it | What it opens |
|---|---|---|
| **Client key** (`~/.llmserver/config/api-key`) | You, your programs, Open WebUI | The gateway, and through it every model. `llmserver env gateway` prints it, `llmserver key new` replaces it |
| **Engine key** (one per running model) | That engine, plus llmserver and the gateway, which read it from `state/running/keys/PORT.key` (mode 600, outside every sandbox) | Only that model's own port. A new one is made at every start |

Code inside a model can read its own engine's key, because it is in that engine's environment. That key opens only the port the code already runs behind. It never sees the client key, so it can't call the gateway, reach the other models, or make the gateway start models (`gateway_autoload`). Starting, stopping, pulling and deleting models are commands of the `llmserver` CLI only. Neither the gateway nor the engines offer them.

**Ollama.** Ollama has no API keys, and any client of `ollama serve` can pull, create, copy or delete models. So llmserver never exposes `ollama serve`:

- **A front on the model's port.** It checks the engine key and passes on only inference routes: `/api/chat`, `/api/generate`, `/api/embed`, `/api/embeddings`, `/api/show`, `/api/tags`, `/api/ps` and `/v1/*`. It refuses `/api/pull`, `/api/push`, `/api/create`, `/api/copy`, `/api/delete` and `/api/blobs` with 403. It also refuses a request that names another model from the store, so each server serves only the model that passed the checks.
- **A private daemon.** In the sandbox, `ollama serve` runs in its own network namespace, which only has its own loopback. The front reaches it through a Unix socket in `state/sock/PORT/`, a folder only you can open. No other program on this computer can connect to it, and the daemon can't reach the network.
- **Pulls go through llmserver.** `llmserver` runs the trust checks first, then pulls through a temporary `ollama serve` of its own. It then checks the pulled files against the manifest.

Without the sandbox (`sandbox off`), the daemon listens on a random port on `127.0.0.1` behind the front. llmserver warns that other programs on this computer can reach that port.

### Security levels

| | `standard` | `strict` (default) |
|---|---|---|
| File flagged unsafe | Refused | Refused |
| File not scanned yet | Asks | Refused |
| Model runs its own Python code | Asks for approval | Refused without approval |
| Start needs | A check record | An **approved** check record |

```bash
llmserver config set security standard   # only if you need it; strict is the default
```

An administrator can enforce a minimum level for all users with `LLMSERVER_SECURITY_FLOOR=strict` in a root-owned `/etc/llmserver_env`.

### Commands

| Command | What it does |
|---|---|
| `llmserver trust check MODEL` | Runs the checks without downloading |
| `llmserver trust approve MODEL [--remote-code]` | Approves a model, and optionally its Python code (for one commit) |
| `llmserver trust show MODEL [--code]` | Shows the record: files, hashes, scans, findings. `--code` shows the Python code |
| `llmserver trust verify` | Hashes all downloaded files again (exit 3 if one changed) |
| `llmserver trust revoke MODEL` | Withdraws the approval and stops the model |
| `--accept-risk ID` | Accepts one refusable finding. It stays in the record |

Without a terminal, a warning ends with exit status 4. Add `--yes` to accept warnings. It never approves model code.

### Sandbox

Install bubblewrap (`sudo apt install bubblewrap`) and run `llmserver doctor` to confirm it works. Each engine, Open WebUI, SearXNG and Open Terminal then run in a sandbox with:

- a read-only system;
- an empty home: no SSH keys, cloud credentials or your files;
- no other disks: `/mnt` (under WSL, your Windows drives), `/media` and `/run/media` are hidden. `LLMSERVER_SANDBOX_HIDE="/data /srv"` hides more folders. The model store and engines are shown again, read-only, wherever they live;
- engines see only the GPU devices (`/dev/nvidia*`, `/dev/dri`, `/dev/kfd`, `/dev/dxg` on WSL2, `/dev/infiniband`), with a private `/dev/shm`. If an engine needs a device this misses, `LLMSERVER_SANDBOX_DEV=all` gives it all of `/dev`, as before 2.8.6;
- read-only model files;
- no view of `~/.llmserver`: settings, API key, check records, logs;
- their own process namespace;
- no session sockets (D-Bus, SSH agent, keyring);
- a private `/tmp`.

With or without the sandbox, engines get a **clean environment**: only `PATH`, locale and GPU/engine variables, plus what is in `llmserver.env`. Cloud keys and tokens in your shell never reach an engine. From `llmserver.env`, no token, key, password or secret reaches an engine either (names with `TOKEN`, `SECRET`, `PASSWORD`, `API_KEY`, …), nor llmserver's own `LLMSERVER_*` settings; `engine_secrets NAME …` lets a named one through, but never a Hugging Face token.

`LLMSERVER_SANDBOX` takes `on` (default: refuse to start without the sandbox), `auto` (use it when it works) or `off`.

- **Model code needs the sandbox.** A model that runs its own Python code (vLLM `--trust-remote-code`) is refused without a working sandbox (M-NO-SANDBOX). In `standard`, `--accept-risk M-NO-SANDBOX` allows one start from a terminal; in `strict`, never.
- **`strict` needs the sandbox for every engine.** Without bubblewrap, nothing starts (or set `sandbox off` on purpose).
- **No containers?** Then the sandbox is what keeps model code and engine bugs away from `~/.llmserver` and your files. Keep it `on`.

### More tools

| Tool | Command |
|---|---|
| Probe a model for prompt injection and system-prompt leaks | `llmserver eval MODEL` (9 built-in probes) · `--garak` for more |
| Software bill of materials (CycloneDX 1.6) | `llmserver versions --sbom > sbom.json` |
| Local scanners | `clamscan`, `modelscan` and `gitleaks` run automatically if they are on `PATH`. A missing scanner is recorded as `not-run` |
| YARA rules | Put `.yar` files in `/etc/llmserver/yara` (owned by root) and install `yara`: they run on downloaded code, text and pickle files. Another file or folder: `config set yara_rules PATH`; none: `config set yara_rules off`. `doctor` warns if others can change the rules |
| Check the script | `llmserver doctor` prints the script's SHA-256 |

### Limits

The checks cannot find:

- a model trained to misbehave (a backdoor);
- a brand-new attack;
- harmful plain-language text in a skill.

The content checks find known tricks, not every one. The Ollama library publishes no scan results. The sandbox does not block the network for llama.cpp and vLLM: model code could still reach `huggingface.co`, though it no longer gets a token to write there. An engine can read its own engine key, which opens only its own port. Without the sandbox, model code runs with your user rights and can read `~/.llmserver`, the client key included. Anyone with your user rights can change files and records. A model in the terminal can reach the services on `127.0.0.1`; with `auth key` (the default) it needs a key for each of them, Ollama included. While llmserver pulls an Ollama model, its temporary `ollama serve` listens on a random port on `127.0.0.1` for the length of the pull. An attached Ollama daemon (`ollama_attach`) has no front. Versions you choose yourself were not tested with this llmserver.

---

## Computers without internet

**Move checked models** from computer A (online) to computer B (offline). Both must run the same llmserver version.

```bash
# On A
llmserver export MODEL1 MODEL2 -o models.tar --sign ~/.ssh/id_ed25519
# On B
llmserver import models.tar
```

**Install the engines offline.** Computer A must have the same CPU architecture and GPU type as B.

```bash
# On A
llmserver export -o engines.tar --with-engines
# On B
llmserver install --from engines.tar
```

The bundle carries the versions from your version settings, so B installs the same ones. A bundle is refused if any file is changed, missing or extra. To require signatures, set `LLMSERVER_TRUST_SIGNERS` to an ssh `allowed_signers` file (with namespace `llmserver-bundle`). With `strict`, signatures are required.

**Behind a firewall,** use a mirror. Every file is still checked against its checksum.

| Setting | For |
|---|---|
| `LLMSERVER_GITHUB` | GitHub release files |
| `UV_INDEX_URL` | Python packages |
| `UV_PYTHON_INSTALL_MIRROR` | Python builds |
| `HTTPS_PROXY`, `SSL_CERT_FILE` | A proxy and its certificate |

**Engine file you downloaded yourself:** `llmserver install llama --from ~/Downloads/llama-…tar.gz`. The file is accepted only if its SHA-256 matches the pinned release.

---

## Automation, scripts and AI agents

| Task | How |
|---|---|
| JSON output | Add `--json` to `ps`, `check`, `capacity`, `list`, `doctor`, `versions` (also `versions --latest`), `trust`, `models`, `skills`, `eval`, `config` or `bench`. JSON goes to stdout, messages to stderr |
| Health check | `llmserver doctor` exits with 1 while a problem remains |
| Start at boot | `llmserver autostart on boot`: starts again what was running before, and writes `~/.llmserver/boot.log` ([details](#start-at-boot)) |
| Start models at login | `llmserver autostart on 1 2` (systemd user services). Add `loginctl enable-linger $USER` to start at boot |
| One-shot answers | `llmserver chat 2 "question"` or `cat notes.txt \| llmserver chat 2` |
| Hugging Face CLI | `llmserver hf auth login`, or any other `hf` command. `llmserver hf --link` adds `~/.local/bin/hf` |

### Start at boot

One systemd unit starts again, at boot, the models, the gateway and Open WebUI that were running before, and writes the result to `~/.llmserver/boot.log`.

```bash
llmserver 1 && llmserver webui      # run what you want back after a reboot
llmserver autostart on boot         # user unit + linger (no sudo for llmserver)
llmserver boot status               # what will start, and the last boot's result
cat ~/.llmserver/boot.log           # after a reboot
```

- **What starts:** llmserver keeps a list of what runs (`state/boot-set`) and rewrites it at every start and stop, so it is right after a crash or a power cut too. Models a service started for itself (the gateway's autoload, Open WebUI's reranker) are left out; the service starts them again.
- **At boot:** the unit waits up to 120 s for the GPUs, starts the models in their old order (same context and draft), then the gateway and Open WebUI. There is no terminal, so a model that needs an answer does not start; `boot.log` says why.
- **At shutdown:** it stops everything and keeps the list. `systemctl --user stop llmserver` does the same.
- **boot.log:** one `[ ok ]` or `[ FAILED ]` line per item with the reason, then `ps` and `webui status`. The three boots before are in `boot.log.1`–`.3`. `llmserver doctor` warns about failures and about missing linger.
- **System unit instead:** `llmserver autostart on boot --system-unit` writes `~/.llmserver/llmserver.service` (runs as you) and prints the three `sudo` commands to install it. Use one or the other, not both.
- `llmserver autostart off boot` turns it off; running models keep running.

**Exit status:**

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Error |
| `3` | Refused by security checks, a changed file, or a bad bundle |
| `4` | Needs an answer or an approval |

### Skills for AI agents

Skills teach agents such as Claude Code how to use llmserver. llmserver keeps them in `~/.llmserver/skills`, and links them from `~/.agents/skills` and `~/.claude/skills`.

```bash
llmserver skills add                 # the generated llmserver and hf-cli skills
llmserver skills check NAME          # check a Hugging Face marketplace skill (and what an update would change)
llmserver skills preview NAME        # read it
llmserver skills add NAME [--project]
llmserver skills update | remove NAME
```

Marketplace skills pass up to three layers of checks before install. llmserver never runs skill scripts, and a skill is placed only after every layer has passed:

| Layer | What it checks | When |
|---|---|---|
| **llmserver's own checks** | Only text files, with size limits. No open security issues on GitHub. No download-and-run commands, credential reads, hidden characters or injected instructions. Every file is hashed | Always |
| **NVIDIA SkillSpector, static** | 71 patterns in 17 categories: code analysis, data-flow tracking, YARA signatures, dependency vulnerabilities (OSV.dev), prompt injection, exfiltration, excessive agency, MCP tool poisoning | Always, unless `skillspector off` (installed by `setup`) |
| **SkillSpector, LLM review** | The intent behind the text, which patterns cannot see. It runs on **your own model, through the gateway**, so the skill never leaves this computer | When you set `skills_review` |

SkillSpector's verdict decides as follows:

| SkillSpector says | `standard` | `strict` |
|---|---|---|
| `SAFE` | Passes (shown as a note) | Passes |
| `CAUTION` | Asks | Refused |
| `DO_NOT_INSTALL` | Refused (`--accept-risk S-SKILLSPECTOR` overrides it) | Refused |
| Incomplete analysis, an error, or a review that did not run | Asks | Refused |

SkillSpector is part of llmserver's install. `setup` and `install all` install it, and the first marketplace skill check installs it if it's missing (with `auto_install on`). It comes from a pinned commit (v2.13.7), checked by content SHA-256, with hash-locked packages, in `~/.llmserver/tools/skillspector`. llmserver runs it from that checked source and never builds it.

```bash
llmserver install skillspector                   # install it now (about 250 MB)
llmserver doctor                                 # shows whether SkillSpector is used
llmserver config set skills_review MODEL         # optional: the LLM review on a running model
llmserver config set skillspector off            # skip it; or a full path to use your own copy
```

SkillSpector gets a clean environment: no cloud keys, and never a hosted model. Its dependency check sends package names (not file contents) to OSV.dev.

**Updates show what changed.** `skills update NAME` shows a diff from the installed copy to the new one, checks it again, and asks before it replaces anything. Without a terminal, it needs `--yes`. `skills check NAME` shows the same diff without changing anything.

---

## Engines: install, upgrade, roll back

```bash
llmserver install all -n          # show the plan
llmserver install llama ollama    # or: vllm, runtime, webui, searxng, terminal, skillspector
llmserver versions                # what is installed
llmserver versions --latest       # also the newest upstream releases, and what upgrade would change (changes nothing)
llmserver upgrade                 # your chosen versions, else the pinned ones, of everything installed
llmserver upgrade llama --latest  # newest release, only if it publishes SHA-256 sums
llmserver upgrade --latest -n     # the plan with the newest versions; installs and records nothing
llmserver upgrade webui --latest  # newest Open WebUI on PyPI (back up first)
llmserver rollback llama          # previous build (run again to go forward)
```

Running models keep their engine until you restart them. `--latest` covers uv, llama.cpp, Ollama, vLLM, Open WebUI and Open Terminal; SearXNG stays at its pinned commit.

| Engine | Pinned version | Build |
|---|---|---|
| llama.cpp | b11798 | CUDA 13.4 (driver 580+, compute capability 7.5+), CUDA 12.8 (driver 570+), Vulkan (AMD, mixed GPUs, older drivers), CPU |
| Ollama | v0.40.7 | Linux, plus ROCm libraries for AMD |
| vLLM | 0.32.0 | CUDA (NVIDIA), ROCm 7.2.3 (AMD x86-64). Needs a GPU |
| Runtime | uv 0.13.4, Python 3.14.8 | One build for all |
| Open WebUI | 0.12.3 | CPU PyTorch |
| Open Terminal | 0.17.20 | — |
| NVIDIA SkillSpector | v2.13.7 (commit `c323ad4c43e3`) | Python 3.12. Stays at its pinned commit, like SearXNG |

### Choose versions

llmserver pins every version. To use another one, set it and upgrade:

```bash
llmserver backup                              # before a new Open WebUI: its database upgrade cannot be undone
llmserver config set webui_version 0.13.4     # also: llama_version, ollama_version, vllm_version, webui_terminal_version
llmserver upgrade webui
llmserver webui restart
```

| Setting | Example | Source |
|---|---|---|
| `llama_version` | `b11798` | GitHub release |
| `ollama_version` | `v0.40.7` | GitHub release |
| `vllm_version` · `webui_version` · `webui_terminal_version` | `0.32.0` · `0.13.4` · `0.17.20` | PyPI |

- A version setting wins over `--latest` and over the pin. `llmserver config unset webui_version` goes back to the pin.
- For llama.cpp and Ollama, llmserver fetches the release's SHA-256 digests from GitHub once and keeps them in `pins.local`. A release without digests is refused.
- Python packages are hash-locked at the first install of each version, as before.
- `llmserver versions` lists the version settings in use. uv and SearXNG have no version setting.

**Use your own engine:** `llmserver config set llama_source /opt/llama.cpp/build/bin`. The value can be `system` (the copy in `PATH`), a folder or a program. `vllm_source` and `ollama_source` work the same way. llmserver never changes your engine.

**In a container:** pass the GPUs (NVIDIA container toolkit, or `--device /dev/kfd --device /dev/dri`) and mount `/sys` read-only. llmserver follows the container's memory limit and GPU masks.

---

## Settings

```bash
llmserver config                  # every setting and where its value comes from
llmserver config set port 9000    # validated before it is saved; names are case-insensitive, without LLMSERVER_
llmserver config set HF_TOKEN hf_...   # for llmserver's own downloads; never given to an engine
llmserver config set OMP_NUM_THREADS 8 # other engine variables in capitals reach every engine
llmserver config unset port
llmserver config edit
```

Values are read in this order; later ones win: `/etc/llmserver_env` → `~/.llmserver/llmserver.env` (mode 600) → environment → command options. llmserver uses `/etc/llmserver_env` only if it belongs to root (or you) and nobody else can change it.

<details>
<summary><b>Most used settings</b></summary>

| Setting | Default | Meaning |
|---|---|---|
| `host` · `port` · `port_span` | `127.0.0.1` · `8080` · `100` | Model address and port range |
| `auth` | `key` | `key` (always), `auto` (key off this computer) or `none` |
| `ctx` | `32768` | Context: a number, `fit` or `auto` |
| `max_models` · `evict` | `0` · `ask` | Model limit (`0` = no limit), and what to do when the GPUs are full |
| `gpus` | all | GPUs llmserver may use |
| `engines` · `default_engine` | installed | Enabled engines, and the engine for names that more than one engine can run |
| `llama_flags` · `vllm_flags` | `--jinja` · empty | Flags for every start |
| `vram_guard` · `vram_reserve_mb` | `enforce` · `512` | Fit enforcement, and memory kept free on each GPU |
| `security` · `sandbox` · `scanners` | `strict` · `on` · `auto` | Security level, bubblewrap, local scanners |
| `sandbox_hide` · `sandbox_dev` | empty · `gpu` | More folders that every sandbox hides (after `/mnt`, `/media`, `/run/media`); which devices engines see (`gpu` or `all`) |
| `lock_models` | `off` | Write the checked commit into the menu |
| `skillspector` · `skills_review` | `auto` · `off` | Check marketplace skills with NVIDIA SkillSpector (`auto`: llmserver's own copy, else one on `PATH`; `off`; or its path), and run its LLM review on a model the gateway serves |
| `model_store` | `shared` | `shared` caches or `private` (`~/.llmserver/models`) |
| `gateway_host` · `gateway_port` | `127.0.0.1` · `8000` | Gateway address |
| `gateway_autoload` · `gateway_idle_stop` | `off` · `0` | Start models on demand, and the idle stop in minutes |
| `webui_host` · `webui_port` · `webui_auth` | `0.0.0.0` · `3000` · `on` | Open WebUI |
| `webui_tls_cert` · `webui_tls_key` | empty | HTTPS for Open WebUI |
| `webui_rag` · `webui_reranker` | `hybrid` · `fast` | Document search |
| `webui_search` · `webui_search_port` | `off` · `8888` | SearXNG web search |
| `webui_terminal` · `webui_terminal_port` | `on` · `8889` | Open Terminal in Open WebUI: `on` (sandbox), `host` or `off` |
| `yara_rules` | `/etc/llmserver/yara` | YARA rules (file or folder) for the local scanners; `off` = none |
| `engine_secrets` | empty | Secret variables from `llmserver.env` that engines may get (never a Hugging Face token) |
| `llama_version` · `ollama_version` · `vllm_version` · `webui_version` · `webui_terminal_version` | empty (pinned) | The version to install ([Choose versions](#choose-versions)) |
| `llama_source` · `vllm_source` · `ollama_source` | `managed` | Use your own engine |
| `llama_build` | `auto` | `cpu`, `vulkan`, `cuda-12`, `cuda-13` |
| `ready_timeout` · `stop_timeout` | `900` · `20` | Seconds |
| `auto_install` | `on` | Install the runtime when needed |

The full list is in [`document.md` §6.4](document.md#64-settings). `LLMSERVER_HOME` can be set only in the environment or in `/etc/llmserver_env`.

</details>

---

## Back up, restore and move

```bash
llmserver backup -o ~/llmserver-backup.tar.gz     # mode 600; holds your keys, so keep it safe
llmserver stop all && llmserver webui stop && llmserver gateway stop
llmserver restore ~/llmserver-backup.tar.gz
```

A backup holds the settings, menu, keys, check records, ports, pins and skills, plus Open WebUI's accounts, chats and uploads. It does not hold engines or models; these download again. It does not hold the terminal's workspace (`~/.llmserver/webui/terminal/home`): copy it yourself if you need it.

**Move the home** to another disk:

```bash
llmserver stop all
mv ~/.llmserver /data/llmserver
export LLMSERVER_HOME=/data/llmserver    # in your shell profile, or in /etc/llmserver_env
llmserver list                           # adjusts paths and links
llmserver models share on                # only if you share the model store
```

---

## Troubleshooting

Start with `llmserver doctor`, then `llmserver doctor --fix`. After a crash or power loss, `doctor --fix` takes back running servers, finishes interrupted starts and restarts models that a start had stopped.

| Symptom | Fix |
|---|---|
| Open WebUI only on `127.0.0.1` | No admin account yet: `llmserver webui admin`. Also check `llmserver config get webui_host` |
| Network clients can't connect | Open the port in the firewall. Check `host` (models), `webui_host` and `gateway_host` |
| Clients get 401 | Send the key: `llmserver env MODEL` |
| `security warning … no terminal` (exit 4) | Run it in a terminal, or add `--yes` |
| `failed the security check` (exit 3) | Read the `[ID]`. Use another model, or `--accept-risk ID` if it is offered |
| `runs its own Python code` | Read it with `trust show MODEL --code`, then `trust approve MODEL --remote-code` |
| `M-ACCESS` (gated model) | Accept the terms on Hugging Face, then `llmserver hf auth login` |
| `needs these models stopped … no terminal` | Use `--evict` or `--offload`, or stop a model |
| `will not run well enough` | `llmserver check MODEL`, then use a recommended quant or context |
| vLLM: too little memory for the KV cache | Use a smaller `--ctx`, or add `-- --gpu-memory-utilization 0.9` |
| vLLM: `No such file or directory: 'ninja'` | FlashInfer's kernels are missing and can't be compiled here. Since 2.8.6 llmserver turns the FlashInfer sampler off by itself; if you set `VLLM_USE_FLASHINFER_SAMPLER` yourself, unset it, or install `ninja` and a CUDA toolkit |
| `no Q4_K_M GGUF in ...` | Use the name shown, for example `llama:ORG/REPO-GGUF:Q4_0`; `model add` picks the quant itself when the repo has only one |
| `N%-on-cpu` in `ps` (Ollama) | Stop other models, then `llmserver MODEL --restart` |
| `needs glibc 2.39` | `llmserver config set llama_build vulkan`, or use your own engine |
| `the sandbox does not work here` | Install bubblewrap (the message shows the command), or allow user namespaces. To run without it: `config set sandbox off` |
| Documents fail in Open WebUI | The best reranker stopped: `llmserver webui restart` |
| No terminal in Open WebUI | bubblewrap does not work: install it, or `config set webui_terminal host`. Port in use: `config set webui_terminal_port N`. Details in `logs/terminal.log` |
| The model ignores the terminal | Use a model with tool calling and a context of 16k or more |
| `publishes no SHA-256 digest for ...` | The release in `llama_version` or `ollama_version` has no digests on GitHub: choose a newer one, or `config unset` it |
| `could not resolve Open WebUI X` | That version is not on PyPI or needs another Python: choose another, or `config unset webui_version` |
| Other tools don't see the models | `llmserver models share on`, then log in again |
| `writable by your group or other users` | `llmserver doctor --fix` |
| A skill is refused with `S-SKILLSPECTOR` | Read the findings; `skills check NAME --json` has all of them. Accept only with `--accept-risk S-SKILLSPECTOR` |
| `the LLM review … did not run` | Start the model first, and set `skills_review` to the name that `GET /v1/models` lists |
| `the skill … changed … no terminal` | Read the diff, then run `skills update NAME --yes` |
| A model stays `starting` | `llmserver logs MODEL`; raise `ready_timeout` for slow loads |
| Nothing started at boot, only at login | Linger is off: `sudo loginctl enable-linger $USER` |
| `M-CODE-EXFIL ... cannot be accepted` | The model's code sends data out or reads secrets. Do not use it; report it to Hugging Face |
| `[M-NO-SANDBOX]` | A model with its own code needs bubblewrap. Install it, or `--accept-risk M-NO-SANDBOX` for one start |
| `the strict level runs engines only in the sandbox` | Install bubblewrap, or `config set sandbox off` |
| `SECURITY=strict needs an approved record` | `llmserver trust show MODEL`, then `llmserver trust approve MODEL` |
| `401` from a model on `127.0.0.1` | `auth key` is the default: send the key (`eval "$(llmserver env MODEL)"`) |
| `[ FAILED ]` in `boot.log` | Read the reason. Exit 4: start the model once in a terminal and answer. Exit 3: the security checks refused it |

All messages are listed in [`document.md` §5.3](document.md#53-problems-and-corrective-actions).

---

## Uninstall

```bash
llmserver uninstall -n     # show the plan
llmserver uninstall        # asks whether to delete the models it downloaded
```

The uninstall removes:

- the systemd units;
- the models it started (they are stopped);
- the skills and links it installed, if you didn't change them;
- the `models share` lines;
- `~/.llmserver`;
- the script.

| Option | Effect |
|---|---|
| `--purge-models` | Also deletes the models llmserver downloaded (never other tools' files) |
| `--keep-config` | Keeps the settings, the menu, the API key and Open WebUI's data |
| `--keep-script` | Keeps the script |
| `--yes` | No questions |

The uninstall never touches:

- engines you installed;
- your own GGUF files;
- other tools' models;
- `/etc/llmserver_env`;
- skills you changed.

---

## Reference

<details>
<summary><b>All commands</b></summary>

| Command | Function |
|---|---|
| `[MODEL]` | Start a model, or show the menu |
| `ps` · `capacity` · `check [MODEL]` · `list` | State, GPU memory, verdicts, menu |
| `model list\|add\|rm\|purge\|edit` | Manage the menu |
| `stop MODEL\|all` · `pin` · `unpin` | Stop and protect |
| `chat [MODEL] [MESSAGE]` · `env [MODEL]` | Terminal chat · client variables |
| `logs [MODEL]` · `log` | Model output · activity log |
| `bench [MODEL]` | Measure speed |
| `download [MODEL]` | Check and download |
| `webui [start\|stop\|restart\|status]` | Open WebUI |
| `gateway [start\|stop\|status]` | One address for all models |
| `config [list\|get\|set\|unset\|edit]` · `key show\|new` | Settings · API key |
| `autostart [list\|on\|off] MODEL…` | Start at login |
| `autostart on\|off boot [--system-unit]` · `boot [status\|save\|start\|stop]` | Start at boot what was running before; `boot.log` |
| `trust check\|approve\|revoke\|show\|verify\|list` | Security records |
| `models outdated\|update\|prune\|share` | Upstream changes, cleanup, store sharing |
| `backup [-o FILE]` · `restore FILE` | Back up and restore |
| `skills list\|check\|preview\|add\|update\|remove` | AI-agent skills (checked by llmserver and, when installed, NVIDIA SkillSpector) |
| `export` · `import` · `install --from` | Offline bundles |
| `eval [MODEL]` · `versions [--latest\|--sbom]` | Probes · versions, newest upstream releases, and SBOM |
| `hf ARGS…` | The pinned Hugging Face CLI |
| `setup` · `install` · `upgrade [--latest]` · `rollback` · `doctor` · `uninstall` | Life cycle (components: runtime, llama, ollama, vllm, webui, searxng, terminal) |

</details>

<details>
<summary><b>Files in <code>~/.llmserver</code> (mode 700)</b></summary>

| Path | Contents |
|---|---|
| `llmserver.env` | Settings (mode 600) |
| `config/models` · `config/api-key` · `config/tuning` | Menu · API key (mode 600) · tuning rules |
| `logs/` | `install.log`, `models/`, `gateway.log`, `webui.log`, `searxng.log`, `terminal.log`, `garak.log` |
| `boot.log` | The result of the last boot (`boot.log.1`–`.3`: the ones before), with `autostart on boot` |
| `state/` | Running records, ports, pins, rollback records, sandbox caches, chat history |
| `trust/records/` | Check records of models and skills |
| `engines/` · `runtime/` · `python/` · `uv/` · `tools/` | Installed software |
| `webui/` | Open WebUI data (accounts, chats, uploads), and the terminal's workspace in `webui/terminal/home` |
| `pins.local` | Newer pins from `upgrade --latest`, and the digests fetched for your version settings |
| `skills/` | Agent skills |
| `models/` | Model files, with `model_store private` only |

Outside the home, llmserver writes only when you ask:

| What | Command |
|---|---|
| `~/.agents/skills` and `~/.claude/skills` links | `skills add` |
| `~/.config/systemd/user/` units, and linger for your account | `autostart on` (`autostart on boot` turns on linger) |
| `~/.local/bin/hf` | `hf --link` |
| A marked block in `~/.profile` (and bash/zsh files) | `models share on` |

</details>

<a name="security-rules"></a>
<a id="security-rules"></a>

<details>
<summary><b>Security rules</b></summary>

| ID | Condition | standard | strict | How to continue |
|---|---|---|---|---|
| M-SCAN-UNSAFE | A file is flagged unsafe | Refuse | Refuse | Not possible |
| M-PICKLE-IMPORT | A pickle imports a dangerous object | Refuse | Refuse | Not possible |
| M-SCAN-WARN · M-SCAN-PENDING | A scan warning · not scanned yet | Ask | Refuse | `--accept-risk` |
| M-PICKLE-ONLY | vLLM model has only pickle weights | Refuse | Refuse | `allow_pickle on` (standard) |
| M-REMOTE-CODE | The model runs its own Python code | Approval | Refuse | `trust approve --remote-code` |
| M-REMOTE-XREPO | Code from another repository | Refuse | Refuse | Not possible |
| M-CODE-EXFIL | Code sends data to the Hub, reads secrets, or a file embeds a token | Refuse | Refuse | Not possible |
| M-CODE-RISK | Code runs commands, generated code, unpickling, network or native code | Ask | Refuse | `--accept-risk` |
| M-TEMPLATE | A chat template tries to leave the template sandbox | Refuse | Refuse | `--accept-risk` |
| M-CONFIG-INVALID | A config file is not valid JSON, or cannot be checked | Refuse | Refuse | Not possible |
| M-NEW-SOURCE | Model code from a new or little-used repo or account | Ask | Refuse | `--accept-risk` |
| M-NO-SANDBOX | Model code, and the sandbox does not work (at start) | Refuse | Refuse | `--accept-risk` (one start, standard) |
| M-SIZE | Weights larger than the parameter count explains | Ask | Refuse | `--accept-risk` |
| M-EXTRA-EXEC · M-NO-LICENSE | Code in the repo (not downloaded) · no license | Note | Ask | `--accept-risk` |
| M-REGISTRY | Ollama library model (no scans) | Note | Ask | `trust approve` |
| M-HUB-OFFLINE | Hugging Face unreachable | Ask | Refuse | `--accept-risk` |
| M-ACCESS · M-NOT-FOUND · M-NO-WEIGHTS | Gated · not found · nothing vLLM can load | Refuse | Refuse | Log in · fix the name |
| M-HASH · M-FORMAT · M-DIGEST | Downloaded file differs from the checked file | Refuse | Refuse | Not possible |
| M-LOCAL-FILE | GGUF file on your disk | Ask | Approval | `--accept-risk` |
| M-LOCAL-SCAN · S-LOCAL-SCAN | A local scanner (`clamscan`, `modelscan`, `gitleaks`, `yara`) found a problem | Refuse | Refuse | `--accept-risk` |
| S-SKILLSPECTOR | SkillSpector says `DO_NOT_INSTALL` | Refuse | Refuse | `--accept-risk` |
| S-SKILLSPECTOR-WARN | SkillSpector says `CAUTION` | Ask | Refuse | `--accept-risk` |
| S-SKILLSPECTOR-INCOMPLETE | SkillSpector could not finish, analyse everything, or run the requested review | Ask | Refuse | `--accept-risk` |
| S-* | Skill rules (listing, file types, GitHub issues, patterns, hidden text) | see manual | | |

Every rule is described in [`document.md` §6.11](document.md#611-security-rules).

</details>

---

## License

llmserver is licensed under **Apache-2.0**.

llmserver does not include the programs it installs. It downloads them on your computer, and each keeps its own license:

- **Open WebUI:** BSD-3-Clause with a branding clause. Keep the "Open WebUI" branding if more than 50 people use it in 30 days, unless you have an enterprise license.
- **SearXNG:** AGPL-3.0. It is installed from its pinned source with its license; llmserver adds only a version file.
- **Open Terminal** (MIT).
- **llama.cpp** (MIT), **vLLM** (Apache-2.0), **Ollama** (MIT), **uv** (Apache-2.0 or MIT).
- **NVIDIA SkillSpector** (Apache-2.0). llmserver installs it from its pinned source, with its license.
- **Each model** has its own license. `llmserver trust show MODEL` shows it.
