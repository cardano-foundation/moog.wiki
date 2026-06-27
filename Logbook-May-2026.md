# Logbook — May 2026

## Wednesday 6th

### Homebrew packaging spike (PV)

- Opened [Spike Darwin Homebrew packaging action #91][91]

## Wednesday 13th

### Email + multi-tenant fixes (PV)

- Merged [Restore integer duration wire format #90][90]
- Merged [Fix missed Antithesis result email recovery #89][89]
- Merged [fix: correct readEmailsWithSummary parameter type #94][94]
- Merged [feat: support multiple Antithesis tenants #93][93]

## Saturday 16th

### End-boundary canary + verified facts spike (PV)

- Opened [spike(mpfs): boot token from verified facts #95][95]

## Sunday 17th

### End-boundary canary (PV)

- Merged [feat(mpfs): add end boundary canary #99][99]

## Monday 18th

### CI repair (PV)

- Merged [fix(ci): repair libsodium fork install in no-Nix build #100][100]

## Monday 25th

### File-backed agent config (PV)

- Opened [Specify moog-agent file-backed configuration #104][104]

## Tuesday 26th

### GHC 9.12.3 alignment + multi-tenant (PV)

- Merged [build: align Moog with GHC 9.12.3 and Cardano 10.7 #105][105]
- Merged [feat: support multiple Antithesis tenants #93][93]

## Wednesday 27th

### Fault-exclusion labels + agent config spec (PV)

- Merged [feat(agent): drive Antithesis fault-exclusion params from docker-compose labels #108][108]
- Merged [Specify moog-agent file-backed configuration #104][104]

## Thursday 28th

### GitHub Auth + Spec Kit scaffold (PV)

- Merged [Lib.GitHub.Auth.DeviceFlow OAuth device flow client #118][118]
- Merged [Lib.GitHub.Auth.Identify + TeamCheck modules #121][121]
- Merged [docs: document compose-label fault-exclusion #117][117]
- Merged [ci: make Build-without-nix dispatch-only #120][120]
- Merged [chore: initialize Spec Kit SDD scaffold and ratify constitution v1.0.0 #87][87]

## Friday 29th

### Antithesis proxy + v0.5.1.0 (PV)

- Merged [chore(release): v0.5.1.0 #132][132]
- Merged [feat(proxy): Servant-derived API + four extra Antithesis endpoints #131][131]
- Merged [feat: add Antithesis proxy daemon #123][123]
- Merged [feat(cli): add antithesis runs command #124][124]
- Merged [feat(deploy): add antithesis proxy deployment artifacts #125][125]
- Merged [fix(proxy): forward /api/v0/runs with Bearer Antithesis API key #127][127]
- Merged [ci: make MPFS canary dispatch-only #122][122]

## Saturday 30th

### Antithesis state validation + releases (PV)

- Merged [chore(release): v0.5.1.1 #137][137]
- Merged [chore(release): v0.5.1.2 #140][140]
- Merged [fix(antithesis cli): emit valid JSON; drop trailing null on streams #136][136]
- Merged [fix(138): finish terminal Antithesis runs without triage reports #139][139]
- Merged [Verify Antithesis API state before agent on-chain transitions #133][133]
- Merged [docs: document agent oracle secrets setup #134][134]

## Sunday 31st

### Dev-assets release standard (PV)

- Merged [Adopt dev-assets release standard #141][141]
- Merged [chore: repin dev-assets to v0.1.0 tag #142][142]

[87]: https://github.com/cardano-foundation/moog/pull/87
[89]: https://github.com/cardano-foundation/moog/pull/89
[90]: https://github.com/cardano-foundation/moog/pull/90
[91]: https://github.com/cardano-foundation/moog/pull/91
[93]: https://github.com/cardano-foundation/moog/pull/93
[94]: https://github.com/cardano-foundation/moog/pull/94
[95]: https://github.com/cardano-foundation/moog/pull/95
[99]: https://github.com/cardano-foundation/moog/pull/99
[100]: https://github.com/cardano-foundation/moog/pull/100
[104]: https://github.com/cardano-foundation/moog/pull/104
[105]: https://github.com/cardano-foundation/moog/pull/105
[108]: https://github.com/cardano-foundation/moog/pull/108
[117]: https://github.com/cardano-foundation/moog/pull/117
[118]: https://github.com/cardano-foundation/moog/pull/118
[120]: https://github.com/cardano-foundation/moog/pull/120
[121]: https://github.com/cardano-foundation/moog/pull/121
[122]: https://github.com/cardano-foundation/moog/pull/122
[123]: https://github.com/cardano-foundation/moog/pull/123
[124]: https://github.com/cardano-foundation/moog/pull/124
[125]: https://github.com/cardano-foundation/moog/pull/125
[127]: https://github.com/cardano-foundation/moog/pull/127
[131]: https://github.com/cardano-foundation/moog/pull/131
[132]: https://github.com/cardano-foundation/moog/pull/132
[133]: https://github.com/cardano-foundation/moog/pull/133
[134]: https://github.com/cardano-foundation/moog/pull/134
[136]: https://github.com/cardano-foundation/moog/pull/136
[137]: https://github.com/cardano-foundation/moog/pull/137
[139]: https://github.com/cardano-foundation/moog/pull/139
[140]: https://github.com/cardano-foundation/moog/pull/140
[141]: https://github.com/cardano-foundation/moog/pull/141
[142]: https://github.com/cardano-foundation/moog/pull/142
