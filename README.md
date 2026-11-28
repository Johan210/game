I'll provision the workspace and download that kit.

The kit is downloaded and unpacked. Nothing in it has been built yet — which matters, because of how this bounty is entered.

**What's in the workspace**

- `make-minecraft-01-kit.tar.gz` (16 MB) and the unpacked `make-minecraft-01-kit/`
- `RULES.txt` (129 KB), `competition.yaml`, `kit.json` (manifest + sha256 of every file), `cli/makefun.mjs` (the entry CLI)
- `harness/` — the grader source the server runs
- `starter/` — **Pocket Quarry**, a complete but deliberately plain 2D canvas block sandbox (dig for 6 gems, sand falls), plus `main.ts` (writes `/output/dossier.json`), `serve.ts`, and `vendor/makefun-game.ts` (keep unchanged)

**The blocker you need to know before any code is written**

This bounty is Freebuff-only, and entries are verified from recordings, not from the code. `RULES.txt` and `starter/AGENT.md` both require this exact order, with a person present:

1. `npm install -g freebuff` → `freebuff login` (approve in a browser)
2. From the kit directory: `node cli/makefun.mjs record --competition make-minecraft-01 --source <your repo>` — started **before** any code exists
3. In that repo: `CODEBUFF_TRACE=1 freebuff` (a fresh Freebuff, never `/new` inside a running one)
4. First thing inside that session: `node <kit>/cli/makefun.mjs init --license MIT --keypair <file>` — before the agent writes any file
5. Build the game under `game/`, in rounds; screenshot it; `MAKEFUN_OUTPUT_DIR=out node main.ts`; commit
6. `record --stop`, then `submit` with `--harness freebuff --harness-version … --provider … --model … --effort …`
7. Deadline for entries: **2026-11-30T21:10Z** (next judged round cutoff 2026-11-28T15:00Z)

So the actual build has to happen inside a recorded Freebuff session on your machine; a session started here can't be part of the entry, and writing the game here first would give you code that can't be graded (the transcript gate rejects any entry containing a non-Freebuff session, Codebuff included).

I've stopped short of writing any game code for that reason. If you want, I can do either of these instead:
- **Prepare offline** — draft the game's design (original twist, block set, loop, HUD, fail state) and reference notes you paste into the recorded Freebuff session, so the recorded build starts with a plan instead of a blank page.
- **Verify the kit** — check `kit.json`'s sha256s against the unpacked files, and run the starter's `main.ts` as-is to confirm the dossier toolchain works on this machine.
