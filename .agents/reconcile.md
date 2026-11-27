# Reconcile — pseudo-random-guaranteed-unique

> Probed 2026-10-22 ~03:30 SAST, after `git fetch --all --prune --tags`. Trunk: `master` (derived from `origin/HEAD -> origin/master`).
> Status: roadmap only. Nothing parked, committed, pushed or deleted by this run. Probe ran as `remote` with per-command `-c safe.directory=<path>` (no config written).

## Base

| | Commit | Relative to the other |
|---|---|---|
| `master` (local) | `0bb4d6d` | 0 / 0 |
| `origin/master` | `0bb4d6d` | — |

Convergence takes: nothing.

## Ledger

| Entry | What it is | Evidence | Disposition |
|---|---|---|---|
| `chore/perseus-context` | 1 commit, upstream in sync | cherry +1, 2 files | ready |
| `wip/pseudo-random-loose-state` | `6a33bf9`, no upstream | `.perseus/*` identical to chore/perseus-context | duplicate |
| working tree | 2 untracked `.perseus/*` | == both branches | parked already |

## At risk

**Unreachable — no ref names it** (fixed by parking, phase 1)

- none

**This machine only** (reachable, not on any remote)

- none

## Roadmap

### 1. Park — local only, nothing pushed
- [ ] nothing

### 2. Converge trunk
- [ ] nothing

### 3. Land
- [ ] PR `chore/perseus-context`

### 4. Rebase survivors
- [ ] nothing

### 5. Prune (after re-probe)
- [ ] `git branch -D wip/pseudo-random-loose-state` (identical content)

## Your calls

| Decision | If yes | If no | What is lost either way |
|---|---|---|---|
| Publish any parked / unpublished branches? | they survive losing this machine | `wip/` names stay off the shared remote | nothing — parked work already survives this roadmap |

## Restore point

Captured 2026-10-22 ~03:30 SAST, before any execution. `git branch <name> <sha>` restores any of these.

```
1c45d73a46e661a0ef4a27fa61b4c67c87f8800b refs/heads/chore/perseus-context
0bb4d6d99c405c61b93d36e06b1044152af8d402 refs/heads/master
6a33bf968c9d3fb77b0f237e18e1b5e57ef91ca3 refs/heads/wip/pseudo-random-loose-state
0bb4d6d99c405c61b93d36e06b1044152af8d402 refs/remotes/origin/HEAD
1c45d73a46e661a0ef4a27fa61b4c67c87f8800b refs/remotes/origin/chore/perseus-context
0bb4d6d99c405c61b93d36e06b1044152af8d402 refs/remotes/origin/master
6a33bf968c9d3fb77b0f237e18e1b5e57ef91ca3 refs/tags/park/2026-10-21/pseudo-random-loose-state
```

Stashes at capture time: none
