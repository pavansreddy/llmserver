# llmserver 2.8.5: secure settings by default

2.8.5 makes the safe settings the defaults. A new installation now runs as if you had typed:

```bash
llmserver config set sandbox on
llmserver config set security strict
llmserver config set auth key
llmserver config set yara_rules /etc/llmserver/yara
```

`README.md` and `document.md` in this folder already contain these changes (manual sections 1.4, 1.6, 2.1, 2.3, 2.4, 3.16, 4.2, 4.5, 4.16, 4.17, the new 4.21, 5.3 and 6.4).

## What changed

### New defaults

| Setting | Was | Now | Effect |
|---|---|---|---|
| `sandbox` | `auto` | `on` | Engines, Open WebUI, SearXNG and Open Terminal start only in bubblewrap. Without it, nothing starts, and the message gives the install command for this distribution (`apt`, `dnf`, `pacman`, `zypper`) |
| `security` | `standard` | `strict` | Every model needs `trust approve` once per commit; unscanned files and the other "ask" findings are refused |
| `auth` | `auto` | `key` | Every client needs the API key, also on `127.0.0.1`. Ollama still cannot check a key |
| `yara_rules` | empty | `/etc/llmserver/yara` | The `.yar`/`.yara` files there run on downloaded code and text. A missing or empty default folder is skipped quietly; a path you set yourself must exist; `off` turns YARA off |

### Setup

- **Security step:** before the install plan, setup shows the four settings and what each one means.
- **No sandbox here:** if the sandbox does not work, setup says why and how to fix it, then asks. You can keep the sandbox, so nothing starts until bubblewrap works (the default, also with `--yes`). Or you can run without it, which sets `sandbox off` and `security standard`.
- **A rerun keeps your security settings.** Before 2.8.5, `setup` rewrote `llmserver.env` without these settings: `SECURITY`, `SANDBOX`, `SCANNERS`, `ALLOW_PICKLE`, `LOCK_MODELS`, `TRUST_SIGNERS`, the skill settings, and path settings such as `YARA_RULES` and `ENGINE_SECRETS`. So a rerun quietly reset `security strict` to the default. The file now has a "Security checks and the sandbox" section, and path settings you added are kept under "Set by you".
- **`auth` on a rerun:** setup starts from your current `auth` (with `none` turned back into `key`), not from `auto`.

### Doctor and config

- **Weaker settings:** `doctor` lists each security setting weaker than its default, with the `config set` command that restores it.
- **YARA:** `doctor` reports whether the rules run, and gives the install command when `yara` is missing. It also warns when the rules can be changed by others: group- or world-writable, or not owned by root under `/etc`. Someone who can edit the rules can remove the one that would catch them.
- **`config list`:** shows `LLMSERVER_YARA_RULES` with its default even when the file does not set it, and says when the default folder holds no rules.
- **Approval message:** the refusal "SECURITY=strict needs an approved record" now names the `trust show` and `trust approve` commands.

## Upgrading from 2.8.4 or earlier

- **The new defaults apply to you.** Settings files written by an older setup never contained `SANDBOX` or `SECURITY`, so they move to `sandbox on` and `security strict`.
- **One notice:** the first command after the upgrade says so once. It lists how many checked models need `trust approve`, warns if the sandbox does not work here, and prints the two commands for the old behaviour.
- **`auth` does not change.** Older setups wrote `LLMSERVER_AUTH=auto` into the file, so that value stays. `doctor` suggests `config set auth key`.
- **Boot:** until a model is approved, a boot start refuses it and writes the reason to `boot.log`. Approve the models in your boot set before the next reboot.

## Tested

With the real runtime, a real llama.cpp and Qwen2.5-0.5B-Instruct (Q2_K, CPU):

- **A fresh home without a settings file:** `config list` and `doctor` showed the new defaults.
- **A 2.8.4 home without `SANDBOX` or `SECURITY` in its settings file:**
  - The notice appeared once and counted 2 models.
  - The previously checked model was refused with the new message. After `trust approve`, it started in the sandbox.
  - A request without the key on `127.0.0.1` got 401; with the key, 200.
- **A computer without bubblewrap:** start, `doctor` and `setup --yes` gave the `apt install bubblewrap` hint. Setup kept the sandbox on.
- **YARA folder:** tested empty, with a rule, world-writable (`doctor` warned), set to `off`, and with a missing path (refused by `config set`).
- **A second `setup --yes`:** kept `security standard`, `trust_signers` and `yara_rules` that were set with `config set`.
- **Lint:** shellcheck shows the same 3 notes as 2.8.4.
