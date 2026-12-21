# llmserver 2.8.7: keys by role, and Ollama behind a front

## Why

- **One shared API key.** Up to 2.8.6, every engine, the gateway and Open WebUI used the same key. Code running inside a model could read it from its environment, call every other model and the gateway, and start models through the gateway.
- **Ollama had no authentication.** Any program on the computer could use a running `ollama serve` to pull a model past the trust checks, or delete models.

## What changed

- **Keys are split by role.**
  - The **client key** (`config/api-key`) is for you, your programs and Open WebUI, at the gateway. Nothing changes in how you use it.
  - Each engine gets its **own engine key**, made fresh at every start. It is kept in `state/running/keys/PORT.key` (mode 600, outside every sandbox), and only llmserver and the gateway read it.
  - The gateway accepts only the client key and forwards each request with that engine's key. Code inside a model never sees the client key, so it can't reach the gateway or the other models.
  - `llmserver env gateway` is new: it prints the gateway address and the client key. `llmserver env MODEL` now prints that model's own key, and says that it changes at each restart.
  - `llmserver key new` replaces only the client key. The models need no restart.
- **Ollama runs behind a front.**
  - A small proxy (`runtime/ollama-front.py`) listens on the model's port. It checks the engine key and passes on only inference routes. It refuses `pull`, `push`, `create`, `copy`, `delete` and blob uploads with 403, and refuses requests for any other model than the one that was checked.
  - In the sandbox, `ollama serve` runs in its own network namespace, reachable only through a Unix socket in `state/sock/PORT/` (mode 700).
  - Without the sandbox, the daemon listens on a random port on `127.0.0.1` behind the front, and llmserver warns about it.
  - Pulls always go through llmserver's temporary `ollama serve`, after the trust checks; a running model's server is never used for them.
  - Since the front checks the key, an Ollama model can now be bound to the network like the other engines (`allow_insecure` is no longer needed for it).
- **README:** a new "Security highlights" section, and a "Keys and access to the models" section under Security.

## Fixed while testing on a GPU server

- **Ollama's one-model limit:** the front now refuses a request that writes the name as `Model` or `MODEL`, or names a model twice. Ollama reads those too, so they reached other downloaded models. `/api/show` is limited to the served model as well.
- **Ollama's model store** is read-only in the sandbox. Pulls use llmserver's own temporary server.
- **Ollama and `LLMSERVER_GPUS`:** Ollama could load a model through Vulkan on an NVIDIA GPU that llmserver had not chosen. Vulkan is now off for Ollama on NVIDIA GPUs.
- **`--draft` with llama.cpp** works again: b11798 replaced `--draft-max` with `--spec-draft-n-max`.
- **`autostart`** with `LLMSERVER_HOME` set wrote a unit file with two settings on one line, so it could not start.
- **`webui start`** no longer stops with "unbound variable" when a model is still starting.
- **`doctor`** no longer reports Hugging Face's `.refs` files as a problem that keeps engines from starting.
- **`config set gateway_...`** now says how to apply the change when Open WebUI uses a gateway you started yourself.

## Upgrading

- Models started by 2.8.6 or older keep working with the shared key until they restart. They then get their own engine key.
- If you call a model's port directly with the old key, switch to the gateway (`eval "$(llmserver env gateway)"`), or read the model's new key with `llmserver env MODEL`.
- **Ollama with `auth key` (the default):** an Ollama port now needs a key, like the other engines. Clients that called it directly without a key must use the gateway or `llmserver env MODEL`.
- An attached Ollama daemon (`ollama_attach`) is yours and has no front.

## Tested

On CPU with bubblewrap, through the real start path: llama.cpp b11798 with a tiny GGUF, and a fake Ollama binary with a fake registry.

- The engine refused the client key (401) and accepted its engine key. The gateway refused the engine key (401), accepted the client key and reached both engines. The client key was in no engine's environment.
- A restart made a new engine key, and the gateway used it. A stop removed the key file. `key new` worked without restarting the models.
- The Ollama front refused pull, delete, create and blob uploads (403) even with the key. It refused requests without the key (401) and requests for another model (404). Port 11434 could not be reached from the host.
- `ps`, `env`, `env gateway`, `chat`, `eval`, `stop`, `doctor` and the sandbox-off fallback worked.
- **Lint:** shellcheck shows the same notes as 2.8.6. pyflakes passes on the front and the shim.

Then on a server with an RTX A4000 and an RTX A2000 (used: the A2000), with real Ollama v0.40.7, llama.cpp b11798, vLLM 0.32.0 and Open WebUI 0.12.3. Not tested: starting at login or boot through systemd, `restore`, `models prune` and `model rm --purge`.
