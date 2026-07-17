# Logbook — June 2026

> **Week of Jun 1** — The v2 migration began in earnest: moog now builds and
> submits its token facts client-side, the broken legacy oracle boot/end commands
> were removed, and CI moved to self-hosted runners. The week also published the
> antithesis-moog operator skill and aligned dependencies, leaving the codebase in
> a clean state for the heavy migration sprint to follow.

## Monday 1st

### v2 migration: CI + token commands + facts client (PV)

- Merged [moog-v2: moog builds & submits its token facts client-side #154][154]
- Merged [fix: remove broken oracle boot/end token commands + v2 migration banner #145][145]
- Merged [ci: run x86_64 Linux release builds on builder-new self-hosted runners #143][143]

## Tuesday 2nd

### Dependency bump (PV)

- Merged [chore(deps): bump cardano-mpfs-offchain to main (bulk /tokens/:id/facts) #156][156]

## Wednesday 3rd

### Operator skill (PV)

- Merged [docs: publish antithesis-moog operator skill #157][157]

## Sunday 7th

### Dependency alignment (PV)

- Merged [chore(deps): bump offchain to read-verifiers main + align mts/chain-follower/node-clients #158][158]

> **Week of Jun 8** — The most intense week of the period: nine PRs landed on
> Monday alone, rewiring every moog service — requester, oracle, agent, and the
> live-boundary canary — to the new facts API and retiring all legacy MPFS surface,
> completing the v2 migration. The rest of the week validated both oracle and agent
> services against the live facts-only MPFS, fixed a critical OOM pagination loop
> in the agent, cut the v0.5.1.5 release, repaired the Nix dev shell (two separate
> breakages: lzma alias and missing lmdb/liburing), and shipped oracle Phase-3
> reject support. By Saturday the v2 cut-over was fully validated end-to-end.

## Monday 8th

### moog-v2 facts migration (PV)

- Merged [moog-v2: verified token facts read (/tokens/:id/facts) #160][160]
- Merged [moog-v2: verified token state + pending-requests read #161][161]
- Merged [moog-v2: re-pin offchain main #162][162]
- Merged [moog-v2: requester flows on the facts API #163][163]
- Merged [moog-v2: oracle flows on the facts API #164][164]
- Merged [moog-v2: agent flows on the facts API #165][165]
- Merged [moog-v2: oracle update-token via facts #168][168]
- Merged [moog-v2: retire all legacy MPFS surface #169][169]
- Merged [moog-v2: full-lifecycle live-boundary canary #170][170]

## Tuesday 9th

### Agent pagination fix + docs (PV)

- Merged [fix(agent): use Antithesis `after` pagination param to stop listAllRuns OOM loop #173][173]
- Merged [docs: document Antithesis API result reconciliation, drop email path #171][171]

## Wednesday 10th

### Facts-only MPFS validation + dependency graph (PV)

- Merged [Repoint integration + e2e harness to the new facts-only MPFS #182][182]
- Merged [Publish a dependency graph in the docs #185][185]
- Merged [Validate the oracle service against the new facts-only MPFS #188][188]
- Merged [Validate the agent service against the new facts-only MPFS #189][189]
- Merged [fix(agent): idempotent Antithesis launch + drain duplicate runs #176][176]

## Thursday 11th

### v0.5.1.5 release + offchain repin (PV)

- Merged [feat(agent): derive finished outcome from run properties, not status #192][192]
- Merged [fix(dev): allow-newer cabal-fmt:base so the dev shell solves on ghc9123 #193][193]
- Merged [Repin moog to offchain 0.2.0 + migrate breaking API #194][194]
- Merged [chore(release): v0.5.1.5 #196][196]
- Merged [Document the v2 client-side verification model (trusted Merkle root) #198][198]

## Friday 12th

### Nix dev shell fixes + oracle boot (PV)

- Merged [fix(nix): alias lzma to xz so the dev shell evaluates #204][204]
- Merged [fix(nix): make the dev shell build + gate it in CI (lmdb/liburing) #205][205]
- Merged [docs: align documentation with the v0.5.1.5 code state #203][203]
- Merged [Oracle boot: configurable process/retract timing + tip #202][202]

## Saturday 13th

### Oracle reject (PV)

- Merged [Oracle reject: expose Phase-3 request reject #206][206]

> **Week of Jun 15** — A lighter week focused on polish and communication.
> A CLI bug with the v2 output reference format was fixed, a full-flow demo
> cast was recorded to demonstrate the v2 facts-only lifecycle, and PR preview
> deploys were set up to make doc changes reviewable before merge.

## Friday 20th

### CLI fix (PV)

- Merged [fix(cli): accept v2 txHash#index output references for oracle update/reject #207][207]

## Sunday 21st

### Demo cast + PR preview deploy (PV)

- Merged [docs: v2 facts-only full-flow demo cast #208][208]
- Opened [[codex] publish PR docs previews to preview.dev.plutimus.com #209][209]

> **Week of Jun 22** — Consolidation: PR preview infrastructure went live,
> wallet mnemonic handling was hardened by moving to age-vault encryption
> (replacing the bespoke AES-CTR approach), and the first CI job was migrated
> to the new NixOS ARC runner fleet, reducing dependency on the legacy builder.

## Monday 22nd

### PR preview deploy (PV)

- Merged [[codex] publish PR docs previews to preview.dev.plutimus.com #209][209]

## Thursday 25th

### Wallet mnemonic encryption (PV)

- Merged [refactor(wallet): encrypt mnemonics with the age vault, drop AES-CTR #211][211]

## Friday 26th

### NixOS runners (PV)

- Merged [ci: run x86_64 release build on nix-enabled-runners #214][214]

> **Week of Jun 29** — The integration test harness moved onto the new stack: the e2e
> harness was migrated to the new MPFS with hermetic e2e CI running on moog-v2, closing out
> the harness-migration epic.

## Monday 30th

### Hermetic e2e harness on moog-v2 (PV)

- Merged [Migrate the e2e harness to the new MPFS + hermetic e2e CI on moog-v2 #197][197] — migrate the e2e harness to the new MPFS and run hermetic e2e CI on moog-v2 (closes #186)

[143]: https://github.com/cardano-foundation/moog/pull/143
[145]: https://github.com/cardano-foundation/moog/pull/145
[154]: https://github.com/cardano-foundation/moog/pull/154
[156]: https://github.com/cardano-foundation/moog/pull/156
[157]: https://github.com/cardano-foundation/moog/pull/157
[158]: https://github.com/cardano-foundation/moog/pull/158
[160]: https://github.com/cardano-foundation/moog/pull/160
[161]: https://github.com/cardano-foundation/moog/pull/161
[162]: https://github.com/cardano-foundation/moog/pull/162
[163]: https://github.com/cardano-foundation/moog/pull/163
[164]: https://github.com/cardano-foundation/moog/pull/164
[165]: https://github.com/cardano-foundation/moog/pull/165
[168]: https://github.com/cardano-foundation/moog/pull/168
[169]: https://github.com/cardano-foundation/moog/pull/169
[170]: https://github.com/cardano-foundation/moog/pull/170
[171]: https://github.com/cardano-foundation/moog/pull/171
[173]: https://github.com/cardano-foundation/moog/pull/173
[176]: https://github.com/cardano-foundation/moog/pull/176
[182]: https://github.com/cardano-foundation/moog/pull/182
[185]: https://github.com/cardano-foundation/moog/pull/185
[188]: https://github.com/cardano-foundation/moog/pull/188
[189]: https://github.com/cardano-foundation/moog/pull/189
[192]: https://github.com/cardano-foundation/moog/pull/192
[193]: https://github.com/cardano-foundation/moog/pull/193
[194]: https://github.com/cardano-foundation/moog/pull/194
[196]: https://github.com/cardano-foundation/moog/pull/196
[197]: https://github.com/cardano-foundation/moog/pull/197
[198]: https://github.com/cardano-foundation/moog/pull/198
[202]: https://github.com/cardano-foundation/moog/pull/202
[203]: https://github.com/cardano-foundation/moog/pull/203
[204]: https://github.com/cardano-foundation/moog/pull/204
[205]: https://github.com/cardano-foundation/moog/pull/205
[206]: https://github.com/cardano-foundation/moog/pull/206
[207]: https://github.com/cardano-foundation/moog/pull/207
[208]: https://github.com/cardano-foundation/moog/pull/208
[209]: https://github.com/cardano-foundation/moog/pull/209
[211]: https://github.com/cardano-foundation/moog/pull/211
[214]: https://github.com/cardano-foundation/moog/pull/214
