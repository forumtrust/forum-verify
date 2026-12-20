# FORUM v0.1 — MCP Server Trust Scoring Method

**Version:** 0.1.0-draft5 (version served by the API) · **Doc updated:** 2026-12-20 (§9 row draft5-note14: endpoint list truth sync — A2A agent surface) · **Status:** LIVE — public scoring at https://api.forumtrust.ai since 2026-10-30 (MCP lane); A2A lane: scores AUTHORIZED under a2a-drift-0.1.0 (method gate 2026-11-16, §11.8), first scored release 2026-11-17 (963/963 scored), A2A routes served at /v1/a2a/* since 2026-11-17 (§11.6)
**Owner:** FORUM pipeline (draft) · **Approvals:** §8 product decisions + §7 validation-gate closures recorded in §9 (user approvals 2026-10-22/25/26); public launch GO 2026-10-30 (UMBRAVISIO)
**Discipline:** this document is versioned. Every change to inputs, weights, or bands gets a row
in the change log (§9) and a dated internal ops-log entry. The method is published openly with the
scores — being the reference implementation is the moat (deep-dive §6.3), and a method that
changes silently is worthless as a trust artifact.

---

## 1. What this method produces

One **signed trust record per MCP server** in the official MCP Registry, containing:

- four sub-scores (provenance, static-scan, drift, incidents), each 0–100
- an overall grade band derived from the sub-scores (§6)
- the evidence: machine-readable pointers to the exact observations behind each sub-score
- the method version that produced it (so any historical record can be re-derived)

The record is served free via API and hash-committed into the ERC-8004 Reputation Registry
(the registry stores; we measure — EIP verbatim: "an ecosystem of specialized services for
agent scoring"). The consumer is a machine. No dashboards, no human-approval product.

**What the score does NOT claim:** it is not a security guarantee, not a penetration test,
not a certification of code correctness. It is a longitudinal behavioral-reputation summary
with full evidence disclosure. Scanners answer "is this safe to install today"; we answer
"what has this thing done since everyone installed it."

## 2. Empirical motivation (why continuous, why provenance-first)

Two 2026 evidence anchors, with their caveats carried alongside:

1. **Incidence scales with fleet size** (Nylas State of Agentic AI H2 2026, n=1,030 US
   professionals, fielded Aug 26–Sep 12 2026): 54% of orgs had an AI-agent error in the past
   90 days, and the incident rate *climbs* with fleet size — 45% (1–5 agents) → 64% (6–20) →
   70% (>20). Agent misbehavior is a property of scale, not a bug that one install-time scan
   fixes. Independent verification demand therefore rises with ecosystem growth — the
   market-structure premise of this venture.
2. **Audit capability tracks identity method** (same survey): 66% of orgs with dedicated
   agent identity can produce a full audit log of agent actions, vs 62% on bare API creds
   and **51% when agents run on an employee's account**. The market already prices
   "can you prove what it did" — which is precisely the provenance/identity half of the
   trust record, not just behavioral scoring. This is the demand hook for provenance-first
   weighting in v0.1.

   *Caveats attached to both citations:* self-reported, self-defined "error," single vendor
   whose own products (agent comms + audit tooling) benefit from the fear, US-only panel.
   Good for thesis citation; NOT a basis for pricing or TAM math.

3. **Supporting observation (used carefully):** teams requiring human approval on every
   action report incidents at a slightly HIGHER rate (58%) than free-acting teams (52%) —
   Nylas itself flags the selection effect (more checkpoints = more *noticed* incidents).
   Correlation, not causation. It supports FORUM's pitch that independent *observation*
   has no reporter blind spot, and it is why vendor-run gates are treated as sources,
   never verdicts (§5.5).

## 3. Design principles

1. **Machine-first.** Every output field must be parseable and actionable by an agent
   making a transact/don't-transact decision. No prose-only findings.
2. **Evidence over verdicts.** Every sub-score ships with the observations behind it.
   A consumer may re-weight; it may not re-derive from nothing.
3. **Sources ≠ verdicts for third-party telemetry.** Vendor-run gates (NVIDIA OpenShell/
   Sentry enforcement, Duet-style approval classifiers) see only their own fleet and are
   commercially conflicted (player AND referee). Their telemetry is an *input stream*;
   FORUM's independent aggregation is the judgment. Explicit separation in the record.
4. **Base-rate normalization.** Flags are scored against registry-wide base rates, not
   absolutes. Example from the full crawl (32,529 repos, 2026-10-22): single_author_90d
   36% is *normal* for this corpus and must carry little individual weight; a flag that
   is rare in aggregate (archived 0.8%, namespace_owner_mismatch 2.7%, repo created
   long after its listing ~0.6%) carries more.
5. **Patterns flag, humans confirm.** Coordination signals (bulk edits, co-registration
   clusters) raise review priority; they are never alone a verdict. Publishing an
   accusation that names a real party requires UMBRAVISIO's explicit go (standing rule).
6. **Coverage honesty.** Every record states what could NOT be observed (OAuth-gated
   endpoints, unreachable hosts, code-distribution servers with no live endpoint).
   An unobservable dimension is reported as unknown, never silently imputed.
7. **Anti-gaming budget.** Every design decision is stress-tested against Sybil attack
   and Goodhart (adversarial by nature — oracle quality is both the product and the
   target). §7 lists the known attack surfaces and current mitigations.

## 4. Input classes

### 4.1 Provenance (GitHub-side, observed daily per repo)

Source: `tools/provenance_crawl.py` over registry→repo joins. Full-crawl base rates
(2026-10-22, n=32,529): repo_resolved 86%, single_author_90d 36%, no_license 23%,
commit_cap_hit 19%, no_commits_90d 14%, repo_under_30d 11%, namespace_owner_mismatch 2.7%,
archived 0.8%, fork 0.5%, stale_over_1y 0.4%, repo-older-than-listing>30d ~0.1%.

Signals and weights (draft, justified by triage `data/provenance/copycat-triage-2026-10-22.md`):

| Signal | Base rate | Direction | Weight rationale |
|---|---|---|---|
| repo created >30d AFTER its registry listing | ~0.1% | strong negative | copycat/rug candidate class (Class B): frozen listing + fresh repo = the exact drift this product exists to catch |
| repo created 1–30d after listing | ~0.5% | mild negative | ambiguous (late public-ification vs recreation); keep low weight |
| namespace_owner_mismatch | 2.7% | mild negative | legitimate rebrands exist; combines with owner-swap triage class D |
| fork | 0.5% | mild negative | forked MCP servers are usually derivative/clone risk |
| archived | 0.8% | negative (decay) | unmaintained but honest |
| repo_under_30d | 11% | mild negative | everyone starts somewhere; decays with age |
| no_license | 23% | mild negative | legal-risk surface, not behavioral |
| single_author_90d | 36% | near-neutral individually | base rate too high to discriminate; matters only in combination (see below) |
| co-registration cluster (≥3 same-day sibling listings sharing repo owner or name family, weak overall repo hygiene) | see triage | negative, contextual | ArkNill→QuartzUnit class A pattern; benign vendor fleets share the same statistic, so it fires only WITH hygiene signals |
| one-repo-many-servers | sparse | mild negative | oaslananka ×2, Braynexservices ×4 patterns |
| commit_cap_hit | 19% | none (data-quality note) | not a risk signal; marks author-count unreliability |
| verified_commits_90d, owner age, stars | — | mild positive | verification and history are weak positive evidence only; absence is NOT strong negative (new legit servers exist) |

Visibility tier recorded per server: live-endpoint / OAuth-gated / no-endpoint
(code-distribution). ~21% of sampled live servers are OAuth-gated and 34% of sampled
names have no live endpoint — provenance carries more of the score for those servers,
and the record says so.

### 4.2 Static scan (Ramparts v0.8.10, YARA rule set, run on a schedule)

- Normalized verdict schema from Ramparts JSON (parse from first `{`; WARN lines precede it).
- Findings mapped to a 0–100 static sub-score: no findings → neutral-high, findings
  weighted by class (tool poisoning, shadowing, hardcoded secrets > suspicious description
  > hygiene).
- **Per-scan coverage is part of the score:** scanned-ok / auth-required (401+RFC 9728) /
  unreachable are reported separately (baseline 74/21/4 on live samples). A server that
  cannot be scanned is not scored 100 — it is scored unknown-on-static with the reason.
- Code-distribution servers (no live endpoint): scan the REPO (MCPInspect corpus proves
  registry-level vulnerable-server detection works at repo granularity).

### 4.3 Drift (behavior diffing between snapshots)

Source: `tools/diff_registry.py` (validated: identical-snapshot = 0 events; 5/5 injected
mutations detected, 0 FP). Observed real-world rate: 1,408 events/24h across 168,638
registry records — version_added 1,002, new_server 293, description_changed 81,
endpoints_changed 18, title_changed 12, removed 1, status_changed 1.

Score-relevant drift signals (from `data/diffs/triage-2026-10-22.md`):

| Signal | Observed | Weight |
|---|---|---|
| endpoints_changed (esp. to free-DDNS/tunnel/worker domains) | 18/24h, with named standouts | strong negative — endpoint churn is where rug-pulls surface first |
| multi-change-in-24h (endpoint+description+title+version simultaneously) | ~19 servers/day, nearly all 0★ | strong negative, watch-class; formalize as feature |
| bulk-edit coordination (one owner editing many servers' descriptions same day) | observed (pipeworx-io, ~15 servers) | pattern flag only — could be legitimate rebranding |
| description_changed without version bump | 81/24h | mild — descriptions are the #1 poisoning surface, but churn is also normal iteration |
| version_added / new_server | 1,295/24h | neutral (baseline growth ~1,800 records/day) |

Drift events are *temporal*: a server's score reflects its event history with decay,
not just the latest snapshot. First observed snapshot = baseline (no drift history yet);
records carry a "drift observed since" date.

### 4.4 Incidents

- Sources (initial): official advisories, registry takedowns/status changes, CISA/NSA
  publications, credible postmortems, MCPInspect ground-truth labels when received
  (email sent 2026-10-21 by UMBRAVISIO, msg 109; fallback to Ramparts-rebuilt labels
  if no reply by 2026-10-28).
- Incident records are structured (server, date, class, source URI, severity) and
  linked to the trust record. Incidents dominate other inputs when present — one
  confirmed rug-pull outweighs months of clean provenance.
- Ingestion is curated (human-in-loop via UMBRAVISIO) until volume justifies automation;
  the curation rule and every inclusion/exclusion get logged in the change log.

### 4.5 Telemetry streams (future input; explicitly NOT in v0.1 scoring)

OTel GenAI conventions + OpenShell supervisor/gateway logs are the designated telemetry
inputs for later versions. They are recorded as *sources* with provenance metadata about
who ran the enforcement — never as verdicts. OpenShell/Sentry telemetry describes
NVIDIA-governed fleets only; Duet-style vendor gates describe one vendor's users.
Aggregation across fleets is the neutral act; publishing any single vendor's gate output
as a score is the conflict we are structurally unable to have.

## 5. Score construction (v0.1)

1. Per-server, four sub-scores: `provenance`, `static`, `drift`, `incidents` (0–100 each).
2. Unknown inputs are reported as `null` with a reason code — never zero, never skipped.
3. Overall grade bands (machine-consumable): A (all sub-scores ≥80, no open high-severity
   signal) · B (≥60, no high) · C (≥40 or any unknown with mitigations) · D (<40 or
   single strong-negative) · F (confirmed incident or unresolvable-with-negative-provenance).
   Bands over numeric averages: an agent deciding whether to transact needs a threshold,
   and bands make the threshold explicit and versioned.
4. Weights live in a machine-readable config (`docs/weights-v0.1.0.json`) referenced by
   every record. Changing weights = new method version; records embed the version used.
5. Neutrality constraints (standing rules, restated as method law):
   - No payment, sponsorship, or relationship affects a score. Any offered payment is
     refused and logged.
   - FORUM never scores its own fleet's agents as customer favoritism; if our own
     servers enter the corpus, they score exactly like everyone else's, published as-is.
   - Popular-server changes get user review before anything public (triage rule).

## 6. Anti-gaming analysis (v0.1 known surfaces)

| Attack | Why it's hard here | Residual risk |
|---|---|---|
| Sybil self-feedback | v0.1 uses only FORUM-observed evidence, not crowd feedback — nothing to Sybil yet | v0.2 post-transaction feedback IS Sybil-prone; design deferred with explicit budget |
| Goodhart on flags (fake commits, add license file, add stars) | base-rate weighting + combination requirements (single weak flags don't sink or save) | a patient attacker slowly accumulates clean history — accepted; drift+incidents catch behavior, not optics |
| Coordinated registry spam (Class A) | clustering feature + provenance combination | benign bulk vendors get flagged too — mitigation: flag ≠ verdict, human review before public naming |
| Fresh-repo revival (Class B) | frozen-listing drift feature | none observed yet at scale |
| Scanner evasion | Ramparts is one scanner among future several; verdict normalization leaves room for a second engine | single-scanner dependency is a stated v0.1 limitation |
| Score defamation risk | evidence URIs on every claim; UMBRAVISIO approval gate on any external naming | legal exposure is UMBRAVISIO's call by design |

## 7. Validation plan (gates the score, per week-1 lesson)

1. An all-clean batch on a benign sample is a control result, not validation. The score
   ships only after it separates known-bad from known-good.
2. Ground truth: MCPInspect 833 vulnerable + 18 suspicious-description labels (requested
   2026-10-21; fallback Oct 28 = rebuild labels by running Ramparts over corpus repos).
3. Success criterion (v0.1, REPLACED 2026-10-26 — UMBRAVISIO approved): the circular
   static-label test is replaced by the three-arm non-circular validation
   (docs/§7-rewrite-proposal.md, adopted):
   (1) STATIC: hand-verified TPs rank in the bottom decile of the scored population
       (same-detector caveat disclosed; second-engine validation deferred to v0.2);
   (2) PROVENANCE: copycat classes separate from population by rank; benign calibrations
       individually low are EXPECTED (flag-based design) and are not failures;
   (3) DRIFT: destination-classified suspect endpoint moves rank in the bottom decile.
   Arms report independently; a failure in one arm blocks shipping scores derived from
   that arm's sub-score alone, not the whole record. Status after ground-truth
   correction (2026-10-26): STATIC PASS, DRIFT PASS, PROVENANCE PASS — GATE CLOSED.
   (The earlier "PARTIAL" was harness ground-truth pollution: benign entry-lag records
   counted as known-bad. With hand-triaged classes only: bad median 4.6 vs pop 80.6,
   6/6 Class-B at 0.01st percentile.)
4. Drift engine: already validated (0 FP on identical, 5/5 on mutations). Re-run on every
   method change.

## 8. Decisions (were open questions for UMBRAVISIO — ANSWERED 2026-10-22)

1. Grade letters vs numeric 0–100 as the primary API field — **DECIDED: numeric 0–100 primary**
   (ERC-8004 validation takes 0–100, registry round-trips cleanly); grade bands remain as the
   derived human/summary view only.
2. Decay half-lives for drift/incident signals — **DECIDED: adopt draft as proposed** —
   30d half-life for drift events, 180d for incidents with recurrence escalation.
3. OAuth-gated servers (21%) visible "limited visibility" annotation in v0.1 records —
   **DECIDED: yes**, annotation is shown; coverage honesty is a feature, not a defect.

## 9. Change log

| Version | Date | Change | Rationale |
|---|---|---|---|
| 0.1.0-draft1 | 2026-10-22 | Initial draft. Four input classes specified from live data (full provenance crawl 32,529; snapshot #2 diff 1,408 events; Ramparts coverage 74/21/4). Nylas H2-2026 survey cited as empirical motivation (scale curve 45/64/70; identity-method audit gap 51/62/66), caveats attached. | Milestone 4; all four input classes available as of 2026-10-22 |
| 0.1.0-draft2 | 2026-10-22 | UMBRAVISIO decisions recorded (§8): numeric 0-100 primary score, bands derived-only; decay 30d/180d adopted as drafted; OAuth-gated visible annotation approved. No weight or band changes yet — weights file to follow. | User decision 2026-10-22, per pipeline recommendations |
| 0.1.0-draft3 | 2026-10-22 | Weights file created: docs/weights-v0.1.0.json (placeholder magnitudes encoded from §4.1/§4.3 tables; drift 30d + incident 180d decay; aggregation 35/30/25/10 provenance/static/drift/incidents; popular-server 24h review rule; OAuth annotation). Pre-calibration — validation gate still applies before any score ships. | Completes §5.4; enables score-engine implementation |
| 0.1.0-draft3-note | 2026-10-22 | Held-out pilot result (300 fresh targets): v2 labels 37% precision (7 TP / 19) — BELOW the ≥60% gate → full-corpus run stays blocked. Recall side strong: wild-caught known-bad (damn-vulnerable-mcp-server) caught with zero tuning. FP taxonomy enumerated (5 mechanical classes) → v3 fix list in data/mcpinspect/holdout/HAND-VERIFIED-HOLDOUT.md. Third holdout required after v3. No method change yet — labels feed the validation gate only. | Validation gate working as designed |
| 0.1.0-draft4 | 2026-10-25 | command_injection weight 30→35. §7 separation test run on our rebuilt 658 labels (substituted for the plan's authors' 833): bottom-decile containment 100% (658/658) but FN-at-F/D-boundary 53.95% (355/658) → FAIL as specified. Diagnosis: boundary artifact — 355 labeled servers sit at exactly static=40.0 (85 clean baseline − 30 weight × 1.5 high impact) and the D rule is strict `<40`; not a calibration failure. One bounded re-test with the single weight change puts all 658 in band D (registry D-band 133→147, +10%). CAVEAT: the mechanical pass is CIRCULAR — static is computed from the same labels used as ground truth. Label-blind check (provenance+drift only, n=14 servers with all three core inputs): AUC 0.42, 1/14 contained — no separation shown, but n far too small to conclude. §7 GATE REMAINS OPEN: split into (a) mechanical band test (passed) and (b) non-circular validation — hand-verified holdout TPs for static + registry-native known-bad (copycat Classes A/B, tunnel/worker endpoint moves) for provenance/drift. Also: run v3 scanner over ~28k official-registry repos to close the static-coverage gap (only 376/48,224 registry records have any static input; registry↔MCPInspect overlap is near-zero, 14/658 joins). Provenance flag tightening noted for draft5: co_reg_cluster_with_hygiene fires 13% of crawl, one_repo_many_servers 16% — far above the "sparse" the method assumes. | §7 separation test FAIL→diagnose→bounded fix, per method law; no silent retune. Candidate weights tagged UNAPPROVED in data/scores/retest-ci35/ |
| 0.1.0-draft5 | 2026-10-25 | Provenance-flag tightening (flag-definition change, no weight magnitudes touched). Both combination flags now require STRICT weak-hygiene (fork OR no_commits_90d): co_reg_cluster_with_hygiene drops the old stars==0+no_license arm; one_repo_many_servers gains the hygiene condition it lacked. Measured over full crawl (28,038 resolved records; tools/draft5-flag-calibration.py → data/provenance/draft5-flag-calibration.json): co_reg 15.07%→4.35% with copycat-Class-B lift RISING 1.45→5.03 (7/32 late-repo records still caught); one_repo 18.99%→1.72% with ns_mismatch lift 1.84→2.57 and fork lift 7.13. Threshold-raise variants REJECTED on evidence: M≥5 kills co-reg's Class-B coverage (7/32→0/32); N≥3 kills one-repo's ns_mismatch signal (lift 0.46) while leaving rate ~14% (monorepo mass is structural, not a risk signal). | scoring-report proposal 4; user go 2026-10-25. Base-rate discipline: flags must be sparse to mean anything (§3.4); the calibration also validates flag DIRECTION against registry-native known-bad populations — a draft of the non-circular §7 arm |
| 0.1.0-draft5-note | 2026-10-26 | Multi-file input extension: engine accepts comma-separated diff files AND comma-separated target/label files (same mechanism). Consumed: fullrun + registry-scan + validation label sets. Static coverage of registry records: 376 (0.8%) → 27,015 (56%). No weight, band, or policy change. | Registry-repo scan completion; static-arm closure of non-circular §7 |
| 0.1.0-gate | 2026-10-26 | UMBRAVISIO approved §7.3 replacement (three-arm non-circular validation) and rank-based separation reading. Gate criterion ADOPTED; per-arm status: STATIC PASS, DRIFT PASS, PROVENANCE PARTIAL (tail enumerated, not a gate failure — draft6 work). Approval grants proceeding per the pipeline's guidance/recommendations; nothing external without explicit go (standing rule unchanged). | User approval 2026-10-26 ("approved to proceed per your guidance and recommendations") |
| 0.1.0-gate-closed | 2026-10-26 | PROVENANCE arm upgraded PARTIAL → PASS after harness ground-truth correction: the draft6 "tail" (16 escapees incl. max_pctile 92.6%) was pollution — the known-bad set had used all 199 repo-after-listing records, but the copycat triage classes ~160 of those as BENIGN entry-lag (Class C) / ambiguous owner-swap (Class D). With clean classes (Class A cluster + 6 Class-B exact names): bad median 4.6 vs population 80.6, 6/6 in bottom decile at 0.01st percentile. Draft6 weight changes NOT NEEDED — no scorer change, only validation harness corrected (separation_test_nc.py). Diagnostic trail: tools/provenance_tail_analysis.py + data/scores/provenance-tail-analysis.json. Note: Class-A (QuartzUnit) listings no longer in current registry snapshot — removals observed, itself signal. GATE CLOSED. | Honest-diagnosis discipline: check ground truth before touching weights |
| 0.1.0-draft6-note | 2026-10-31 | Owner-burst evidence fields (record-schema change, NO score impact — phase 1 of staged adoption; no weight, band, or policy change, method_version stays 0.1.0-draft5). New optional record field owner_burst = {recurring_burst, windows_over_threshold, first_window_burst, per_window_new} attached to registry records whose owner namespace meets the calibrated definitions (recurring: >=10 new_server events in >=2 distinct 24h windows; first-burst observation: >=20 in the current window). Calibration: data/provenance/owner-burst-calibration-2026-10-30.json (7 windows; recurring definition collapses to 5 owners/7d — sparse per §3.4 at owner level; 4/5 overlap existing human-triage watch classes = directional agreement, draft5-style; measured record-level reach 3,853/52,998 = 7.27% because flagged owners own many servers). Single-day thresholds REJECTED on evidence (would fire 5/7 days). Engine wiring: env-gated FORUM_OWNER_BURST_JSON + tools/owner_burst.py (deterministic); cadence regenerates evidence pre-engine and fails loudly if it cannot. Impact: content_sha256 + merkle root change for flagged owners' records only; verifier re-run end-to-end after first schema-bearing release. Phase 2 (scored provenance-arm penalty) deferred until lift-vs-known-bad calibration. | UMBRAVISIO go 2026-10-30 ("adopt now", evidence-only phase) |
| 0.1.0-draft5-note2 | 2026-11-04 | Documentation-only pass from an independent external review (community launch kit): (a) new §10 publishes the record hash/signature recipe and the on-chain anchor recipe verbatim — feedbackHash = keccak256 of the canonical 8-key anchor payload; every input reconstructable from /v1/method + /v1/manifest; recipe verified byte-exact against the live chain (2026-11-03 anchor tx 0x63a06ea7...482b, feedbackHash 0x08645c64...27e0d reproduced from public endpoints alone); (b) weights file _meta.status corrected — §7 non-circular validation gate CLOSED since 2026-10-26 (rows 0.1.0-gate / 0.1.0-gate-closed); the stale "gate OPEN" wording is removed; (c) llms.txt corrections: Merkle root location (/v1/method, not /v1/manifest) and /v1/trust/batch is POST-only; (d) Q8 ops-metadata split — weights _meta owner/approved_by fields and internal-path references generalized or moved to an internal (non-served) ops artifact; agent/model names redacted from the method doc header and change log (UMBRAVISIO, the public accountable principal, remains). NO weight, band, policy, or record-schema change; method_version stays 0.1.0-draft5. | An external reviewer could not complete the anchor leg from public material alone — the recipe existed only in pipeline code. For a verification product, an undocumented verification path is a launch blocker. |
| 0.1.0-draft5-note3 (A2A §11, STAGED) | 2026-11-11 | Documentation-only: new §11 "A2A agent lane (v0.2)" documents the staged A2A lane as built and observed through 2026-11-11. It covers: what the lane ingests and never ingests (card locations, behavior and provenance; never third-party scores); the collection cadence (three seeds, 19:00 ET AgentPeering second poll, disclosed UA, day-0 exclusion); the provenance/drift flag posture table, with owner-churn concentration as the anti-gaming signal and the fail-open rules; ERC-8004 identity binding as evidence, not a scored dependency (699 rows → 71 card URLs; 349- and 116-agentId single-wallet clusters); JWS integrity-not-identity semantics (45/12/15/1 of 73 signed cards; verifiable share 5.7%, not the raw 9.3%); the parallel-root A2A anchor (8-key payload, `forum-a2a-anchor` vs `forum-merkle-anchor`, as_of lag, count-both-tag-families rule); known limitations, led by rule-3 cheap self-certification, observed 2026-11-10 (MCP) and 2026-11-11 (A2A, same catalog family); and score status NOT SHIPPED (`LOCKED_PRE_METHOD_GATE`). Every number carries its source artifact. NO weight, band, policy or record-schema change; method_version stays 0.1.0-draft5; v0.1 §1–§10 untouched. Staged locally only: serving the updated doc at /v1/method/doc is a separate founder-gated deploy. | The method gate (earliest 2026-11-16/17) needs a written A2A method to calibrate against; a lane that anchors daily but is undocumented is the §10 lesson repeated. Evidence pack for the gate: docs/a2a-calibration-2026-11-11.md (internal, non-shippable) |
| a2a-drift-0.1.0 (A2A §11, method gate — FROZEN, STAGED) | 2026-11-16 | A2A method gate passed: 14 daily windows (2026-11-03..16); gate-day drift run 961/961 records `score: null`; INERT draft weights file unchanged (sha256 `b86adeaf…87dc`); A2A release verifier ALL PASS. Frozen weights file staged for the apply step: sha256 `399dcb2800add3649146ab112b1554932237d36ba593c5f91d62f9c60a8768fa`, method_version `a2a-drift-0.1.0` (was `a2a-drift-0.0.1-draft`); every magnitude checked against FORUM's own 14-window base rates (§3.4), never a peer's curve. Weights: signature_appeared_verifiable 10 (positive, verifiable signatures only, §11.5); signature_stopped_verifying 10 (verify first; PROPOSED-UNVALIDATED, n = 1); hosting_first_grey 2 (low weight: fires on 20.3% of post-baseline new cards, above the ~5% sparsity line, §3.4); every other signal 0. The identity arm (factory_shared_card, shared_placeholder_card_url, owner_transfer) stays published evidence under the 2026-11-09 decision (§11.4; identity-bound live share 2.48% of the union on 2026-11-16, no material move); presence-only signature_appeared and the rule-3 graduation carry no weight. Engine semantics that activate with the frozen file: rule-3 name match NEUTRAL on the A2A lane (§11.7); new flag signature_stopped_verifying (§11.5); mortality escalation restated as a flow bar (F ≥ 12) plus a concentration leg (F ≥ 5 and > 50% on the top-2 operator units), replacing the stock bar, blind spot disclosed (§11.7). Record-schema impact when applied: drift records gain `method_gate` and flag-evidence fields and carry the new weights_sha256 / method_version. Scores are NOT served: every record keeps `score: null` / `LOCKED_PRE_METHOD_GATE` until the founder-gated apply step (§11.8). v0.1 §1–§10 untouched; the MCP lane's method_version stays 0.1.0-draft5. | UMBRAVISIO go 2026-11-16 ("GO! Please proceed with ALL") on the six-item method-gate menu. A score that ships without a frozen, hashed, documented weights file is the silent method change §9 exists to prevent, so the freeze row lands before the first A2A score. Internal build record: `docs/a2a-unlock-2026-11-16.md` |
| 0.1.0-draft5-note4 (A2A §11.6/§11.8, doc-only truth-sync) | 2026-11-17 | Documentation-only: syncs the doc with what shipped 2026-11-16/17 — NO weight, band, policy, or record-schema change; the MCP lane's method_version stays 0.1.0-draft5 and the A2A lane stays a2a-drift-0.1.0. (a) §11.6: the "staged, not served" reconstructability limitation is CLOSED — the A2A routes (`/v1/a2a/cards/{card_id}` with parallel-root proofs, `/v1/a2a/trust/{host}`, `/v1/a2a/identity/{chain}/{agentId}`) and `GET /v1/a2a/weights.json` (raw weights bytes; sha256 == manifest `scores.weights_sha256` == every record's pinned `weights_sha256`) are served as of 2026-11-17, so an outside party can verify the A2A anchor and recompute every score from public endpoints alone. Anchor recipe/payload unchanged (bare `feedbackURI` retained); as_of-lag and counting rules unchanged. (b) §11.8: score status SHIPPED — first scored release 2026-11-17, 963/963 records `score_state: SCORED_FROZEN_WEIGHTS`, distribution 930 @ 50 / 31 @ 48 / 1 @ 40 / 1 @ 60, max move ±10, every score independently recomputable; the apply step's three stages are recorded as completed (weights live 2026-11-16; scored emission with pinned sha + scored invariant 2026-11-17; serving 2026-11-17). (c) Header status line updated. Served surface also gains `manifest-a2a.json` scores-block semantics (inputs.drift hash, scored_rows/null_rows). | UMBRAVISIO go 2026-11-17 ("Can you complete the follow-ups now?" on the two logged follow-ups: §11.6 amendment + A2A release automation) after the founder-gated A2A route deploy earlier the same evening. A doc that says scores are locked while scores are being served is itself a trust failure — the truth-sync rides the next protected deploy window. Deploy record: docs/deploy-forumtrust-ai.md (DEPLOYED 2026-11-17 section) |
| (next rows added here with every change) | | | |

| 0.1.0-draft5-note5 (Q10, serving surface) | 2026-11-17 | New SERVING SURFACE, no scoring change: the FORUM MCP server (tools/mcp_server.py, MCP 2025-06-18 streamable HTTP, stateless) deployed at POST /mcp behind the same Caddy + rate-limit regime (systemd unit forum-mcp on 127.0.0.1:8802, User=forum, ProtectSystem=strict; own POST rate-limit zone in the Caddy snippet — a POST path was previously uncovered by the GET/batch zones). Read-only tools: trust_lookup (signed record + proof + verify instructions), get_proof (audit path; leaf index included), get_method (method doc + weights pointer). Responses carry as_of_input_date + content_sha256; trust_lookup responses are byte-equal to the corresponding HTTP /v1/trust record; an unknown name returns isError whose content is the exact HTTP 404 body; GET /mcp is 405. Verified through the Cloudflare edge: handshake, tools/list, record byte-equality, proof recomputes to the anchored merkle_root, /v1/health unchanged. The unit restarts on release swap (fail-open wiring already in publish_and_anchor auto_deploy); /v1/health, /v1/trust, /v1/method and the A2A surface are unchanged. method_version stays 0.1.0-draft5. llms.txt gained the /mcp line in the same window (no-unshipped-rules rule). | UMBRAVISIO go 2026-11-17 ("You are approved to deploy Q10 as staged. GO!") on docs/q10-release-checklist-STAGED-2026-11-12.md; smoke test + edge battery ALL PASS at deploy. GitHub publish of the forum-verify repo is Part B of the same checklist (separate founder-at-keyboard step) |

| 0.1.0-draft5-note6 (A2A truth-sync residue, doc-only) | 2026-11-18 | Documentation-only: (a) §11 header status line truth-synced — it still read "STAGED, PROVENANCE-ONLY. No A2A score exists" while §11.8 records scores SHIPPED since 2026-11-17 (the same class of stale pre-score line the /docs/verify page carried; caught while executing the founder-approved fix list, beyond the original five items, flagged in the deploy report); (b) §11.6 amended: `manifest-a2a.json` is internal and NOT publicly served — no public path returns it (verified 2026-11-18: `/v1/a2a/manifest-a2a.json`, `/v1/manifest-a2a.json`, `/manifest-a2a.json` all 404), and NO route is added, per founder ruling; its verifier-relevant contents are exposed through the served routes (the weights file and every scored record's pinned `weights_sha256`), so public reconstructability is unaffected; (c) §11.8 gains a one-line note that the weights file's `_meta` prose predates the apply step and stays byte-intact — weights.json is sha256-pinned by every scored record and a record's `score_state` is authoritative, never the `_meta` prose. NO weight, band, policy, or record-schema change; the MCP lane's method_version stays 0.1.0-draft5 and the A2A lane stays a2a-drift-0.1.0. | Hopper's independent live-surface review (2026-11-18) flagged the /docs/verify stale line and the §11.6 overclaim; the §11 header holdover surfaced while executing the fix. A doc that says scores are locked while scores are served is itself a trust failure — the truth-sync rides ONE founder-approved protected deploy (UMBRAVISIO go 2026-11-18 via the Moore work order, all five items) |

| 0.1.0-draft5-note7 (registry listing event, doc-only) | 2026-11-19 | Documentation-only: FORUM's own MCP server was published to the official MCP Registry (UMBRAVISIO go 2026-11-19): `ai.forumtrust/forum@0.1.0`, remote-only streamable-http at `https://api.forumtrust.ai/mcp`, repository https://github.com/forumtrust/forum-verify. Domain ownership proven by the registry's HTTP challenge (ed25519 proof record at `https://forumtrust.ai/.well-known/mcp-registry-auth`); no scoring change, NO weight, band, policy, or record-schema change. Consequence recorded for neutrality: FORUM's own server is now in the registry the oracle monitors, so the daily index will produce a self-record (rule-3 name-match on the own domain expected on the MCP lane). The self-record is NOT excluded — it follows the identical verification path as every other record, and exclusion would be the actual conflict of interest. §3.5's named-operator discipline is unaffected (the server is FORUM's own public infrastructure). | Founder go 2026-11-19 ("Proceed with WATCH ITEM 3"); listing mechanics + verification in `docs/deploy-forumtrust-ai.md` DEPLOYED block and the intel log |
| 0.1.0-draft5-note8 (A2A §11.2, data-quality fix record) | 2026-11-21 | a2a_provenance body resolution corrected for the two-pass resume pattern — an ok_json row with no stored body now resolves through the same snap's ok_304 byte-identity assertion instead of collapsing to unknown. Affects known-window counts and body-derived flags on resumed days only; 2026-11-16 was the only affected day (192 cards recovered 0→192, plus 29 knock-on records of the same correction class). Direction of every change: strictly MORE evidence used, never less. Landed forward-looking only: historical signed releases untouched. No weight or band change; method_version unchanged (0.1.0-draft5 / a2a-drift-0.1.0). Fix record: docs/a2a-provenance-ok304-resume-fix-2026-11-20.md. | UMBRAVISIO go 2026-11-21 ("GO with both 1 and 3 immediately" — jwks refresh + apex redirect batch, which carried this pending changelog row) |
| 0.1.0-draft5-note9 (A2A §11.5, signature_stopped_verifying reliability correction) | 2026-11-21 | JWS verdicts now re-verify a would-be `invalid` result against a freshly fetched origin-bound key (jku / did:web) before recording — the fetch-once key cache is retired for verdict decisions (refresh-on-invalid policy; politeness TTL 1h between refresh attempts of the same key URL, recorded in the jwks ledger; a failed refresh NEVER overwrites the last-good cache record and preserves the prior material as `previous` inside the fresh record). Effect: cards whose operators rotate keys in place at a stable jwks URL no longer produce false valid→invalid transitions. homouniversalis.ai's 2026-11-11 firing is reclassified as a cache-staleness artifact (its dual key verifies when fresh; the only signature_stopped_verifying firing in our history was this false positive), and the affected live score returns to the unflagged band (40 → 50; the sole score change in the 2026-11-21 engine run — engine-to-engine diff vs 2026-11-20, 1,007 records). Semantic consequences EXPLICITLY BEYOND the original draft, surfaced for the record: (1) a refresh whose fetch FAILS resolves unverifiable, never invalid (the standing transport-failure invariant), with a `key_refresh_fetch_failed` note; (2) because verdicts now reflect the operator's CURRENT published key, windows signed under a since-rotated key derive invalid in fresh runs — a rotation that CONTINUES signing shows as invalid→valid (no flag; flags require valid→invalid), and timelines are stable under the refreshed cache from the first post-policy run onward; (3) TTL-blocked refreshes record a `key_refresh_ttl` note rather than silent invalids; (4) successful refreshes record `key_rotated` in the affected window's jws_timeline. No weight change (399dcb28 standing); the flag's posture text is unchanged. Forensic trail: docs/attribution-homouniversalis-2026-11-20.md. | UMBRAVISIO go 2026-11-21 ("GO with both 1 and 3 immediately") on the jwks refresh policy staged 2026-11-20; implemented + real-corpus-verified 2026-11-21 before the 19:21 pipeline |
| 0.1.0-draft5-note10 (/v1/health freshness fields, doc + serving change) | 2026-11-28 | /v1/health gains two fields computed per request (not hashed, not anchored): `as_of_age_days` (int or null; the UTC calendar date of the response minus as_of_input_date) and `freshness` ("normal"/"degraded"/"unknown"), evaluated against /v1/method freshness_slo (currently normal_days 2, degraded_days 3, unknown_days 7): 0-2 normal, 3-6 degraded (degraded_days = first degraded day), >=7 unknown; a null, unparseable or future as_of maps to unknown; the HTTP status stays 200. `ok` is unchanged and remains a liveness signal only (service up, release loaded); it does not encode data age. Under this SLO a single missed daily release stays normal (as_of_age_days 2); as_of_age_days >= 2 is the single-miss signal. /v1/health additionally sends Cache-Control: no-cache (the verdict is per-request; record routes keep their existing cache headers). No scoring, weight, band, policy or record-schema change; record content hashes, the Merkle root, weights and keys are unchanged (a same-day gated rerun re-stamps scored_at and the manifest outputs hash, per §9 precedent); method_version stays 0.1.0-draft5. | External surface review 2026-11-26 Q5 ("should /v1/health report freshness?"); independent pre-deploy review 2026-11-28; UMBRAVISIO go 2026-11-28 ("Schedule the deployment for an appropriate time AFTER the probe window closes.") |

| 0.1.0-draft5-note11 (drift feed v1, serving surface) | 2026-11-29 | New SERVING SURFACE, no scoring change: three read-only routes expose FORUM's daily registry diffs. `GET /v1/drift?since=&server=&class=&limit=&cursor=` is an index over the daily diffs (7 event classes: new_server, removed_server, version_added, description_changed, endpoints_changed, status_changed, title_changed; enum + meanings at `GET /v1/drift/classes`). Bounds: `since` floor 2026-11-01 enforced as 400 on invalid/out-of-range (no silent clamping); default `since` = the release's as_of_input_date (default query = latest window); `until` is 400 in v1 (multi-window is v1.1); `limit` default 100 / max 500 (400 on <=0, non-integer, over-max); `server=` exact owner/name filter; `class=` comma list <=10; opaque length-capped cursor encoding (release as_of, event index), malformed -> 400, release rollover -> 409 release_changed; query string capped at 1024 chars; unknown params -> 400; filter strings capped. Publish-time inverted indexes (by class, by server, by window-day) are compiled into the serving artifact, so sparse queries never full-scan. VERIFICATION: the raw event stream of the CURRENT window is cryptographically verifiable end to end — `GET /v1/drift/raw` serves the raw diff JSONL from inside the signed release dir (copied at build time; release swaps are atomic, so the served diff can never desync from the manifest that vouches for it) and sha256(/v1/drift/raw) == /v1/manifest inputs[data/diffs/diff-<window>.jsonl], whose manifest_sha256 rides the ERC-8004 anchor payload; strong ETag = that sha, If-None-Match -> 304. The structured /v1/drift surface is honestly labeled an INDEX over the anchored raw input, not an independently anchored stream; historical windows (before the current release) are a convenience index without independent verification (old manifests are not retained on the serving surface). Events carry the diff rows VERBATIM in `detail` (the diff is the contract); endpoints_changed events additionally carry `brief_class` (KG|neutral|SB from the endpoint-classes classifier; absent where the classifier recorded no class). `record_pointer.content_sha256` links a non-removed event to the CURRENT release's anchored trust record — exact for the latest window, possibly stale for older windows; null on removed_server (semantics stated here and in llms.txt; the field name says what it is — it is a pointer, not proof of the event payload). All three routes send Cache-Control: no-cache (freshness fields as_of_age_days/freshness follow the release, same rule as /v1/health). v1 is MCP-registry-only; A2A deltas are v1.1 (/v1/a2a/drift). /v1/method's endpoints array gains the three routes in the SAME release as the routes themselves (one release, one truth set). No weight, band, policy, or record-schema change; method_version stays 0.1.0-draft5. Design + review record: docs/design-drift-feed-and-skills-v2-2026-11-28.md (v2.1; Neon two-round review, all findings adopted). | UMBRAVISIO go 2026-11-28 (verbatim GO on record via Moore: "GO — Drift Feed v1 per docs/design-drift-feed-and-skills-v2-2026-11-28.md (v2.1, Neon-reviewed): build and deploy /v1/drift, /v1/drift/classes, and /v1/drift/raw exactly per v2.1 including both delta-check fixes… Nothing publishes beyond this scope without separate GO. Execution in a founder-gated window.") |
| 0.1.0-draft5-note12 (A2A deltas v1.1, serving surface) | 2026-12-07 | New SERVING SURFACE, no scoring change: `GET /v1/a2a/drift?card_id=&signal=&since=&include_score=&limit=&cursor=` serves one A2A card's flag transitions between consecutive daily A2A drift windows (one stored drift input per A2A release). `card_id` (64 hex, case-insensitive) is REQUIRED — there is no host filter, no keyless/bulk query and no delta-threshold filter; ONE optional `signal=` filter takes a single class of the a2a_diff event taxonomy (24 classes, verbatim — the differ's contract with the triage layer; the list is returned in the 400 `unknown_signal` body); no brief_class analogue. Each transition carries `kind` (`baseline` = the card's state in the first indexed window, `entered`, `changed`, `exited`), `window`/`prev_window`, `signals` (a2a_diff classes whose per-card count rose in that window), `diff_event_deltas` (class -> count delta, verbatim), `flag_transitions` ({old,new} per changed flag_vector key; a key introduced by a method change is null on the old side (listed only when non-zero)), `method_change` ({old,new} method_version / weights_sha256 / score_state), `flag_vector` (the full vector on baseline/entered, null on changed/exited) and the per-window markers `scored` and `input_pinned`. Bounds: `since` floor 2026-11-09 (first stored A2A drift input), strict YYYY-MM-DD, 400 on invalid/before-floor/after-as_of (no clamping); default `since` = the floor (a card's full history — results are bounded at one transition per card per window, so there is no span cap); `limit` default 100 / max 500 (400 otherwise); opaque length-capped cursor (the v1 codec: release as_of + transition position), malformed -> 400, release rollover -> 409 release_changed; query string capped at 1024 chars; duplicate or unknown params -> 400; a card in no indexed window -> 404 (the /v1/a2a/ 404 body). SCORES: default responses are flags-only (no score field); `include_score=1` adds `score` {old,new}, a value ONLY from a verified-scored window — every row `score_state` SCORED_FROZEN_WEIGHTS with a score in [0,100], one method_version/weights_sha256, the window's drift input byte-identical to the one that day's signed release manifest pins with a scores block naming the same pair, and no score moving while its flag_vector and weights did not — null otherwise. Pre-score windows 2026-11-09..2026-11-16 (draft a2a-drift-0.0.1-draft, before the 2026-11-17 first scored release) are flags-only with `scored: false` and null score fields. Every 200 response carries a scoring-status block (gate a2a-method-gate-2026-11-16, first scored window 2026-11-17, method_version a2a-drift-0.1.0, weights_sha256 = sha256 of `/v1/a2a/weights.json`). Consumers must never infer a score from flags (§11.8). VERIFICATION / HONESTY: the route is a CONVENIENCE INDEX joined at serve time over the stored drift inputs — no new release artifact and nothing new anchored (release recipe, manifest, verifier, a2a_root and anchor payload unchanged). The source of truth is the consecutive signed A2A releases: in scored windows a card's flag_vector and score are record content under that day's anchored a2a_root (the current record + proof: `/v1/a2a/cards/{card_id}`), so flag and score transitions are recomputable by anyone who kept consecutive record responses; `input_pinned` reports a server-side byte-identity check against that day's signed manifest (internal and not publicly served; its sha256 rides the forum-a2a-anchor payload as manifest_a2a_sha256). `signals` / `diff_event_deltas` are count deltas of a2a_diff event classes taken from those inputs and are NOT record content; pre-score windows come from unpinned stored inputs. Envelope (as_of_input_date + a2a_root + content_sha256, ETag/304 with a normalized If-None-Match) as on the other /v1/a2a/ routes, but Cache-Control: no-cache (as_of_age_days / freshness follow the A2A release, evaluated against /v1/method freshness_slo exactly like /v1/health). /v1/method's endpoints array gains `/v1/a2a/drift` in the SAME release as the route. No weight, band, policy, or record-schema change; method_version stays 0.1.0-draft5 (MCP lane) and a2a-drift-0.1.0 (A2A lane). Design record: v1.1 decision note D1-D7 (2026-12-03) over the 2026-11-30 lane survey. | UMBRAVISIO go 2026-12-03 ("proceed" — build scope per note-for-moore-2026-12-03-v11-a2a-deltas-decisions.md); DEPLOY GO: UMBRAVISIO 2026-12-07 ("You are approved to proceed with all 3 decision items. GO!" — window per runbook-a2a-drift-v11-deploy-2026-12-07-evening.md, precondition 1 = probe verdict analysis-2026-12-07.md GATEWAY CONFIRMED) |
| 0.1.0-draft5-note13 (openssl >= 3.2 docs line, known gap #4 close-out, doc-only) | 2026-12-15 | Documentation-only tooling note, NO weight, band, policy, or record-schema change; recipe commands unchanged; method_version stays 0.1.0-draft5. §10.2 gains one line: "The keccak-256 step can be computed with `openssl dgst -keccak-256`, which requires OpenSSL 3.2 or newer — older installs fail with no explanation." Closes known gap #4 from the daily surface check: `openssl dgst -keccak-256` exists only from OpenSSL 3.2, so a checker computing the keccak-256 step via openssl on an older install fails with no explanation; the requirement was stated in launch materials (launch post 3, 2026-11-12) but absent from the docs themselves. The identical line was added to the /docs/verify static page (anchor leg) in the same founder-approved batch — that page is not part of this hash-covered doc, so it is recorded here and in the deploy record. Wording note: the docs' recipe is tool-agnostic (keccak256 of canonical JSON), so the line presents openssl as one way to compute the step rather than "the anchor check uses" it, per the founder's 2026-12-13 ruling to adjust wording to how the docs actually run the step. | UMBRAVISIO go 2026-12-10 11:16 AM ET (Hopper's request approved — add the openssl >= 3.2 requirement line to the public docs) and 2026-12-13 ~2:10 PM ET ("I would go with her recommendation.") |
| 0.1.0-draft5-note14 (endpoint list truth sync: A2A agent surface, doc + serving change, no scoring change) | 2026-12-20 | method.json's `endpoints` array gains `/.well-known/agent-card.json` and `POST /a2a/v1` — the A2A 1.0 agent surface (dual-signed AgentCard; JSON-RPC `SendMessage`, header `A2A-Version: 1.0` required), LIVE since 2026-12-18 (served by the A2A unit serve_a2a.py; both routes advertised in the API root index since that deploy). This closes a two-day lag against the "endpoints array gains the routes in the SAME release" invariant of note11/note12: the 2026-12-18 Phase-2 window shipped the routes without the array (the same coupling class the 2026-12-19 jwks incident exposed; /v1/a2a-jwks.json was synced same-day, the agent-surface pair two days later). The 2026-12-19 build-gate hardening (shared derivation tools/serve_routes.py, consumed by the BUILD gate and the deploy verifier) covers both routes automatically from serve.py's root-index literals as of this change, so future route/list divergence fails at build time. No weight, band, policy, or record-schema change; method_version stays 0.1.0-draft5. Release impact, VERIFIED MECHANICS (not inference): this row shipped via a publish_serving-ONLY rebuild over the day's already-scored records (data/scores/registry-records.jsonl from the 10:15 ET run) — score_engine was NOT re-invoked, so scored_at bytes are unchanged and the rebuild is deterministic; a full directory diff of the rebuild against the live 2026-12-20-signed release shows records.jsonl, manifest.json, index.tsv, merkle.tsv and the Merkle root byte-identical, with method.json + method-doc.md as the ONLY changed artifacts. Consequences: no re-anchor (root unchanged, no new tx), manifest sha unchanged so manifest-vs-anchor agreement is preserved (verify_anchor_recipe green immediately post-ship — no one-tick window), and the anchor payload builder's method_version input is unchanged (0.1.0-draft5). This is the same mechanics as the 2026-12-19 same-day jwks redeploy (which also ran publish_serving only, keeping that release's manifest agreement); it differs from the §9 same-day precedent for FULL publish_and_anchor reruns (note10: those re-invoke score_engine, re-stamp scored_at wall-clock, and move the manifest outputs hash until the next tick). | UMBRAVISIO go 2026-12-20 evening (combined serving window: endpoint-list sync + landing drift-example re-pin + hero two-roots fix; GO relayed by Moore — note-from-moore-2026-12-20-combined-window-go.md — dual second-eyes Neon + Opus before ship; Opus R1 + Neon blocker folded: the publish path is stated exactly, B per Moore's work order) |

## 10. Verification recipes (public)

This section states the exact recipes an outside party needs to verify FORUM's
artifacts end to end without access to any internal tooling. Both recipes were
verified by recomputing them from public endpoints alone against the live chain
(2026-11-03 anchor).

### 10.1 Record hash and signature

- `content_sha256` = SHA-256 of the canonical JSON of the record with the keys
  `content_sha256`, `signed`, `signature`, `unsigned_reason`, `scored_at`
  removed; canonical form = `json.dumps(rec, sort_keys=True,
  separators=(',',':'), ensure_ascii=False)` encoded UTF-8.
- The ed25519 signature (`signature.sig`, key_id `forum-v01-ed25519-2026-10-26`,
  public key served at `/v1/keys`) covers EXACTLY those canonical bytes —
  the same bytes whose SHA-256 is `content_sha256`. By construction
  `signed_payload_sha256` equals `content_sha256`.
- Note for implementers: keep the original number formatting from the JSON
  payload (a decoder that re-serializes `100.0` as `100` breaks the hash).

### 10.2 On-chain anchor (ERC-8004 Reputation Registry, Base Sepolia)

Daily, the pipeline calls `giveFeedback` on agentId 10442 with:

- `feedbackURI` = `https://api.forumtrust.ai/v1/manifest`
- `feedbackHash` = keccak256 of the canonical JSON of the anchor payload
  (`sort_keys=True, separators=(',',':'), ensure_ascii=False`, UTF-8)
- `tag1` = `forum-merkle-anchor`, `tag2` = the release's `as_of_input_date`

The anchor payload contains EXACTLY these 8 keys:

1. `as_of_input_date` — from `/v1/method`
2. `chain` — constant `"base-sepolia"` (mainnet migration later)
3. `feedback_spec` — the fixed string:
   `feedbackHash = keccak256(canonical JSON of this file (sort_keys, separators=(',',':')), UTF-8)`
4. `manifest_sha256` — SHA-256 of the exact bytes served at `/v1/manifest`
5. `merkle_root` — from `/v1/method` (same value as the `root` in every proof)
6. `method_version` — from `/v1/method`
7. `record_count` — from `/v1/method`
8. `reputation_registry` — the ERC-8004 Reputation Registry contract address
   `0x8004B663056A597Dffe9eCcC1965A193B7388713` (chain 84532)

Every value is reconstructable from public endpoints; nothing in the payload
requires internal access. An independent checker can therefore complete the
full chain: record → content_sha256 (§10.1) → Merkle proof → root == `merkle_root`
in `/v1/method` → reconstruct the anchor payload from `/v1/method` + `/v1/manifest`
→ keccak256 == the on-chain `feedbackHash` for that `tag2` date.

The keccak-256 step can be computed with `openssl dgst -keccak-256`, which requires OpenSSL 3.2 or newer — older installs fail with no explanation.

Worked example (2026-11-03): merkle_root
`f38d3a1a3c58cae232ea98bce9194df4f4805fa63f87b30f00754415db4d6d9d`;
manifest_sha256 `ab3032233a2ef38e3b152cba1c7a6a42ff73ae11c8148f0fccaf26f8ae51b0e3`;
on-chain tx `0x63a06ea7299e348b3961ff62b2ba9e857a29e34011f639d864756b957d9e482b`
with feedbackHash `0x08645c649a95dec959e91a8bcdad03abb26fb21267507b353e7d665afc327e0d`
— reproduced byte-exactly from the public endpoints by the recipe above.

Note: on-chain anchoring began 2026-10-27 (the daily cadence has been unbroken since
2026-10-28); the first anchor commits the 2026-10-26-signed release with data as of
2026-10-22. Releases signed before 2026-10-26 predate the anchoring system and are
intentionally not anchored.


---

## 11. A2A agent lane (v0.2)

**Status:** LIVE — scores served. The method gate passed 2026-11-16 and the apply step
completed 2026-11-16/17: scored A2A releases publish since 2026-11-17 and every drift
record carries `score_state: SCORED_FROZEN_WEIGHTS` with a recomputable numeric score
(§11.8); the pre-gate posture (`score: null`, `LOCKED_PRE_METHOD_GATE`) is historical.
This section documents
what the lane collects, flags, binds and anchors. Numbers carry their source
artifact and as-of date; a figure that could not be re-derived from repository artifacts
is left out. Named operators behind the clusters cited below are withheld here (§3.5:
patterns flag, humans confirm; naming needs UMBRAVISIO's go) and kept in the internal
calibration evidence pack (`docs/a2a-calibration-2026-11-11.md`).

### 11.1 What the lane scores — and what it never ingests

The object is an **A2A agent card** (`/.well-known/agent-card.json` or `agent.json`,
protocol 0.2.x/0.3.x/1.x) fetched LIVE from its own URL — never a registry's stored copy.
Three input classes, all FORUM-observed:

1. **Locations** — card URLs from three seed sources: the a2aregistry public listing, the
   AgentPeering federation index, and the ERC-8004 Identity Registry (agentId → tokenURI →
   card URL). Union as of 2026-11-10: 896 card URLs, lane tags a2aregistry 691 /
   agentpeering 225 / erc8004 71 (a card can carry several) —
   `data/a2a/provenance/provenance-summary-2026-11-10.md`.
2. **Behavior** — per-day fetch outcome class and field-level content diffs between
   consecutive snapshots (`tools/a2a_diff.py` event taxonomy is the contract).
3. **Provenance** — hosting class (the v0.1 MCP endpoint taxonomy reused, not
   reinvented), signature presence and verification verdict (§11.5), declared protocol
   version, and on-chain identity binding (§11.4).

**Never ingested (neutrality, method law):** any third-party score, rating or ranking.
AgentPeering publishes its own scores; FORUM consumes card LOCATIONS only (plus its
per-card `card_hash`, captured daily to `data/a2a/ap-cardhash-<date>.jsonl` as a
*candidate* third-party-copy cross-check — not an adopted input). Registry-supplied
health/uptime/conformance fields travel in the raw seed listing but are not read by
`tools/a2a_provenance.py`, `tools/a2a_drift.py` or `tools/publish_a2a.py` (source grep,
2026-11-11). Adoption/usage is never an input (§5.5 restated).
FORUM's own agents, if they enter this universe, run the same code path with no
visibility advantage.

### 11.2 Collection cadence and topology

Daily, America/New_York (`docs/cadence-note-2026-11-06.md`,
`docs/a2a-ap-second-poll-note-2026-11-06.md`, `data/a2a/pipeline/pipeline-2026-11-10.log`):

| time (ET) | job | output |
|---|---|---|
| 06:30 | ERC-8004 indexer: new mints + re-verify of every bound row | `data/a2a/seeds-8004.jsonl`, `data/provenance/a2a-8004-log-<date>.jsonl` |
| 07:00 | collector full pass over the seed union | `data/a2a/snap-<date>/` (fetch-log, cards, stats) |
| 19:00 | AgentPeering index second poll; new rows appended and fetched into the SAME day's snapshot (resumable collector) | same snap dir + `ap-cardhash-<date>.jsonl` |
| ~19:20 | A2A pipeline: provenance → drift → publish → verify (all-PASS required) | `data/serve-a2a/<as_of>/` |
| 10:10 next day | daily anchor tick (two txs, §11.6) | on-chain |

- **Disclosed client.** Every fetch sends `User-Agent: forum-a2a-collector/0.1
  (+https://forumtrust.ai; contact: hello@forumtrust.ai)` (`tools/a2a_collector.py`).
- **Politeness.** 0.4 s spacing, 20 s timeout, conditional GET (`If-None-Match`) against
  the prior day's ETag; `ok_304` counts as an OK observation of a byte-identical card.
  The second poll adds one paginated index read per day. Key-document fetches for
  signature verification (§11.5) are origin-bound only, ≥0.5 s spaced, one retry,
  content-addressed cache (53 GETs total, `jws-verify2-2026-11-08.md`).
- **Day-0 exclusion.** Snapshot 2026-11-02 was a manual shim-test run. Longitudinal union
  and stable-core counts start at 2026-11-03 (day 1) and exclude day 0
  (`tools/a2a_day7_memo_inputs.py`); the provenance layer uses 2026-11-02 as its
  BASELINE window, so presence on day 0 is never itself drift (first-appearance hosting
  rules fire only for cards first listed after it).
- **Two daily states, never merged.** 07:00-run figures and post-19:00-poll figures are
  reported separately; union math uses fetch-log card URLs (`ok_json`+`ok_304`), never
  `cards_stored` (which under-counts 304 refreshes).
- **Fail-open.** A failed fetch is recorded as its status class, never dropped and never a
  content verdict; the record keeps the last known-good body with its as-of date.

Observed coverage (`data/a2a/memo-inputs-2026-11-11.md`): union through 2026-11-11 =
848 unique cards; stable core (OK every day 11-03..11-11) = 684 = 81%; fetch-failure rate
8.6–9.5% of attempts every day 11-05..11-11. The ~2–3.5% rate before 11-05 is not
comparable — the erc8004 lane (mostly dead testnet/localhost URLs) entered the seed mix on
11-05 and is excluded from availability calibration (`docs/a2a-drift-weight-design-2026-11-06.md`
annex).

### 11.3 Provenance and drift flags (posture table)

Flags are computed by `tools/a2a_provenance.py` (provenance layer) and mapped into a
per-card flag vector by `tools/a2a_drift.py`. Directions and the ordering
identity > signature > owner-churn > hosting > protocol are drafted in
`data/a2a/drift-weights.json` (sha256 `b86adeaf…87dc`, `a2a-drift-0.0.1-draft`, INERT);
magnitudes are placeholders and are deliberately NOT published here. Observed counts =
cards carrying the flag, `data/a2a/drift/drift-summary-2026-11-10.md` (n = 896).

| signal | dimension | posture | cards (as of 11-10) |
|---|---|---|---|
| factory_shared_card (one card URL ← N>1 agentIds, real host) | identity | strongest negative evidence class | 9 |
| shared_placeholder_card_url (localhost / raw-IP / template host shared by identities) | identity | informational | 9 |
| owner_transfer (on-chain, indexer-logged) | identity | flag pending context | 0 |
| signature_appeared / signature_vanished | signature | positive / negative flag, not verdict | 2 / 0 |
| owner_churn_concentrated | owner | negative when concentrated, silent when diffuse | 0 |
| hosting_first_grey (rule 2a) | hosting | negative flag | 19 (of 88 cards first listed after baseline) |
| hosting_graduated_own_domain (rule 3) | hosting | positive | 0 |
| hosting_first_unrelated_domain / cross_domain_migration (rules 2d / 2b) | hosting | carried, unweighted | 1 / 0 |
| protocol_downgrade (major 1 → 0) | protocol | flag, verify first | 0 |
| availability_recovered_after_outage | availability | neutral | 1 |
| multi_day_unrecovered (≥2 trailing failed windows) | availability | staleness mark, NOT a trust verdict | 15 |
| card_unreachable / card_restored / card_location_moved | availability | informational event counts | 31 / 17 / 0 |

**Owner-churn concentration is the anti-gaming signal.** Card edits are free and
self-attested, so per-card edit VOLUME never lights a flag. The signal is lockstep: within
ONE consecutive-snapshot window, count distinct cards keyed to one owner that carry ≥1
edit event (`card_description_changed`, `name_changed`, `version_bump`); the owner is
concentrated at ≥ `min_lockstep_cards` (draft 5). The owner key is the composite of the
card's self-declared `provider.organization` and the full host of `provider.url`
(placeholders dropped; shared identity hosts such as github.com take the first path
segment); cards with neither part are UNKEYED and never group. Observed 11-10: 51 owners
with ≥1 edited card, max lockstep 3 cards in one window, 0 concentrated; 110 of 826
resolvable-body cards unkeyed (`drift-summary-2026-11-10.md`). This key is self-declared
and is NOT the on-chain owner (that is §11.4).

**Fail-open rules.** One failed window is never an availability verdict (STALE needs ≥2
consecutive attempted-and-failed windows; not-attempted windows neither extend nor break a
run). Signature/protocol/hosting transitions compare consecutive KNOWN-body windows only.
An unusable snapshot dir, broken stats file, missing seeds/indexer log or failed diff
pair is printed `[MISSING]` and carried in every record's `snap_dirs_missing` — never
silently dropped, never turned into a verdict. Every drift record carries `as_of`, the
consumed `snap_dirs`, and `weights_sha256`.

**Empirical reading for the method (days 1–9).** Card disappearance is a normal, frequent
event: on 2026-11-11, 29 cards in the cumulative union were not OK that day, but only 4 of
them were newly not-OK versus 11-10 and only 1 left the stable core (re-derived from
`data/a2a/snap-*/fetch-log.jsonl`, method in `docs/a2a-calibration-2026-11-11.md` §c;
trend in `docs/v02-full-build-memo-2026-11-05.md`). Losses are scattered (no host carries more than
2 lost cards). This confirms the multi-window staleness design: a missing card is a
staleness mark, not a trust event.

### 11.4 Identity binding (ERC-8004)

`tools/a2a_8004_indexer.py` reads the ERC-8004 Identity Registry (Sepolia today; mainnet
backfill is OFF pending a separate decision) and records, per agentId, owner wallet,
tokenURI resolution and the claimed card URL. As of 2026-11-11 (`data/a2a/seeds-8004.jsonl`):
699 bound rows (528 https tokenURIs, 171 `data:` URIs), 167 distinct owner wallets,
claiming only **71 unique card URLs** on 47 hostnames. 18 card URLs are claimed by more
than one agentId; together they carry 646 of the 699 rows (92.4%). The two largest
clusters: 349 agentIds from ONE owner wallet → one card URL (49.9%), and 116 agentIds from
ONE owner wallet → one card URL (16.6%; it was 115 through 2026-11-10 — the single new
mint of 2026-11-11 joined this cluster). A third shape is the inverse: 87 agentIds from 87
distinct wallets → one card URL.

**Factory minting is a SIGNAL, not a score.** One card claimed by N identities is
mass-registration evidence that no card-side or MCP-side monitor can compute; it surfaces
as `factory_shared_card` (real hosts) or `shared_placeholder_card_url` (localhost/template
hosts, conservative). It enters v0.2 as published evidence, never as a coverage-dependent
score input.

**Evidence, not a scored dependency (decided 2026-11-09, `v02-full-build-memo-2026-11-05.md`
Recommendation).** The identity-bound live surface is too thin to weight: of the 71 bound
card URLs, 22 were OK, 1 STALE and 48 never fetched OK as of 2026-11-10
(`provenance-2026-11-10.jsonl`); erc8004-tagged OK cards in the daily fetch-log went
23 → 21 from 2026-11-05 to 2026-11-11, i.e. 2.48% of the 848-card union on 11-11. Absence
of a binding — an agent with no identity record, or an identity lookup that finds nothing
— is the absence of a record, **never a negative finding**. `ipfs://` tokenURIs are
skipped (no method row exists for them).

**Transfer and burn detection.** Every bound row is re-read daily (`ownerOf`, tokenURI).
An owner transfer or burn is recognized ONLY on a confirmed chain answer; a transport or
RPC failure can never resolve as a chain-state verdict (standing lesson from the first
backfill, whose transport failures produced 74 false transfers and 45 false burns, caught
by an independent event audit before reaching any output — memo "Integrity record"). The
80 `owner_transfer` events logged 2026-11-05 are the documented post-rebuild healing run
and are excluded; 2026-11-06..11-11 logged zero events in six consecutive windows
(`data/provenance/a2a-8004-log-2026-11-*.jsonl`).

### 11.5 Card signatures: integrity, not identity

Signed cards were verified offline (`tools/jws_verify.py`) after one polite, origin-bound
key-fetch pass. Card-level verdicts over the **73 unique signed cards** (latest snapshot
2026-11-08 for all 73; `scratch/jwks-2026-11-08/verdicts-after.jsonl`, summarized in
`data/a2a/provenance/jws-verify2-2026-11-08.md`):

| verdict | cards | share | classes |
|---|---|---|---|
| valid | 45 | 61.6% | jku origin-bound fetched key 39, did:web 1, did:key 2, header.jwk 1, protected.jwk 1, header.publicKey 1 |
| invalid | 12 | 16.4% | crypto failure against the card's OWN declared key |
| unverifiable | 15 | 20.5% | kid-only, no discovery 11; jku kid not in JWKS 2; cross-origin jku (never fetched) 1; ES256K unsupported 1 |
| malformed | 1 | 1.4% | W3C Data-Integrity proof shape (catalogued, not verified) |

**Semantics (adopted 2026-11-07/08).** A valid signature proves that the served bytes were
signed by the key it names. Against an EMBEDDED/self-asserted key (5 of the 45) that is
integrity under a self-chosen key; against an origin-bound key (40 of the 45) it
additionally shows control of the card's own origin. Neither proves operator identity.
"Signed" in the provenance base rates is an integrity signal only. A cross-origin key
proves nothing and is never fetched; an unreachable key document resolves to
`unverifiable`, never `invalid` — all 12 invalids are real crypto failures against keys
the card itself declares and hosts.

**Verifiable share, not signed share (adopted at the method gate, 2026-11-16).** Two shares
are reported, each with its basis, and any weight or statistic on signatures uses the
VERIFIABLE share, never the raw signed share:

| date (basis) | signed / resolvable-body cards | verifiable / signed | verifiable / all resolvable-body cards | source |
|---|---|---|---|---|
| 2026-11-08 (verdict snapshot of the table above) | 73/784 = 9.3% | 45/73 = 61.6% | **45/784 = 5.7%** | `jws-verify2-2026-11-08.md`; `provenance-summary-2026-11-10.md` signed-share table |
| 2026-11-12 re-run (75 unique signed cards, latest snapshot each) | — | **44/75 = 58.7%** (14 invalid, 16 unverifiable, 1 malformed) | — | `data/a2a/provenance/jws-verify3-2026-11-12.md` |
| 2026-11-15 (per window: each window's own body) | 75/842 = 8.9% | 43/75 = 57.3% | **43/842 = 5.1%** | gate-day engine run; `provenance-summary-2026-11-16.md` |

The ~5.8% previously quoted from `jws-verify2-2026-11-08.md` is the product of rounded
inputs (9.3% × 62%); the counts give 5.7%. The 2026-11-15 figures use the key documents as
last fetched on 2026-11-12 (the engine never fetches), so cards signed after that date read
`unverifiable` until the next polite key fetch: a floor, not a census.

**Frozen signature semantics (staged with the frozen weights, §11.8).** Presence-only
`signature_appeared` carries weight 0; the only positive signature signal is
`signature_appeared_verifiable` — the latest verdict at or after the appearance is `valid`
and the signature persisted ≥2 known windows (gate day: 1 of 4 appearances qualifies; the
others are 1 `invalid`, 2 `unverifiable`). A new flag, **`signature_stopped_verifying`**,
marks a card that verified against its own key in one window and fails crypto against the
SAME key material in the next — content re-issued without re-signing, or mutated by a
party without the key; the two are indistinguishable offline, so the flag is verify-first.
`valid` → `unverifiable` never fires it (a missing key document is transport, not crypto).
Verdicts are re-derived on every run from each window's own stored body against the
read-only key cache; no verdict state is kept anywhere else. Observed once in 14 windows
(1 of 551 valid → next-known verdict pairs); its weight is proposed, not validated. The
`invalid` class (14 cards on 2026-11-12, "publishes a key its own signature does not verify
against") remains a candidate method row, not adopted.

### 11.6 A2A anchor

The A2A lane keeps its own **parallel Merkle root** (decided 2026-11-07): v0.1 record
hashes and `merkle_root` stay byte-stable. Release recipe (`manifest-a2a.json`
`leaf_recipe`/`merkle`): `card_id` = sha256(card_url with surrounding whitespace stripped);
leaf = sha256 of the canonical JSON record (`sort_keys=True, separators=(',',':'),
ensure_ascii=False`, UTF-8) with `content_sha256`, `signed`, `unsigned_reason`,
`scored_at` removed; leaves sorted by `card_id`; odd levels duplicate the last node;
parent = sha256(left ‖ right).

**Dual anchor (decided and live 2026-11-10).** The daily anchor tick sends TWO
`giveFeedback` txs on agentId 10442 from the same notary wallet (`tools/publish_and_anchor.py`,
`tools/anchor_writer.py`):

| | v0.1 MCP lane (§10.2) | A2A lane |
|---|---|---|
| `tag1` (indexed) | `forum-merkle-anchor` | `forum-a2a-anchor` |
| `tag2` | release `as_of_input_date` | A2A release `as_of_input_date` |
| `endpoint` / `feedbackURI` | base URL / `…/v1/manifest` | bare base URL (A2A routes not yet served) |
| payload root key | `merkle_root` | `a2a_merkle_root` |

The A2A payload contains exactly 8 keys: `a2a_merkle_root` (= `a2a_root` in
`manifest-a2a.json`), `as_of_input_date`, `chain`, `feedback_spec` (same fixed string as
§10.2), `manifest_a2a_sha256` (SHA-256 of the exact `manifest-a2a.json` bytes),
`record_count`, `reputation_registry`, and `root_kind` (`"parallel (v0.1 merkle_root.txt /
record hashes untouched)"`). `feedbackHash` = keccak256 of its canonical JSON, as in
§10.2. The A2A tx fires only when the A2A root differs from the last anchored A2A root,
only after the v0.1 path has succeeded or was unchanged, and is fail-open: an A2A failure
never changes the v0.1 outcome.

**as_of lag.** The A2A pipeline runs ~19:20 ET and the anchor tick runs 10:10 ET, so the
tick on day D anchors the A2A release with `as_of_input_date` D−1 while the v0.1 tx
anchors D. Observed 2026-11-11: v0.1 as_of 2026-11-11 and A2A as_of 2026-11-10, both
verified 15:14Z (`data/anchor-state.json`). Consumers must pair anchors by `tag1` +
`tag2`, never by tx date.

**Counting rule.** FORUM's feedback entries on agentId 10442 belong to TWO tag families.
Any statement of how many anchors or feedback entries FORUM has on-chain must count both
`forum-merkle-anchor` and `forum-a2a-anchor` entries (or name the single family it
counts).

**Public reconstructability — CLOSED 2026-11-17.** The A2A routes and the weights file
are served as of 2026-11-17: `GET /v1/a2a/cards/{card_id}` (record +
parallel-root proof), `GET /v1/a2a/trust/{host}`, `GET /v1/a2a/identity/{chain}/{agentId}`,
and `GET /v1/a2a/weights.json` (the raw weights bytes; sha256 of the body =
`manifest-a2a.json` `scores.weights_sha256` = the `weights_sha256` pinned by every scored
record). `manifest-a2a.json` itself is internal and NOT publicly served: no public path
returns it (verified 2026-11-18 — `/v1/a2a/manifest-a2a.json`, `/v1/manifest-a2a.json`
and `/manifest-a2a.json` all return 404) and no route is added; its verifier-relevant
contents are exposed through the served routes, so public reconstructability is
unaffected. An outside party can therefore verify the A2A anchor from public endpoints alone
— payload root == `a2a-root.txt` == manifest root, manifest SHA-256 and record count match,
and every score recomputes from the record's own `flag_vector` plus the published weights
file — as §10 requires of v0.1. The anchor recipe and payload are unchanged by this (the
`feedbackURI` stays the bare base URL); §11.6's as_of-lag and counting rules stand.

### 11.7 Known limitations

1. **Cheap self-certification (endpoint rule 3).** A first endpoint on an own-domain
   whose host name-matches the owner or server name scores as `known_good_control`. That
   costs a domain registration. Seen at scale on both lanes:
   - MCP lane, 2026-11-10: one owner registered 284 servers on ONE own-domain, the servers
     named after third-party SaaS brands; all 284 classified `known_good_control` by
     rule 3 (`data/diffs/endpoint-classes-2026-11-10.jsonl`, `triage-2026-11-10.md`).
   - A2A lane, 2026-11-11: 16 of the 23 cards new to the union are one services-directory
     family, each on its own name-matched `.fyi` domain (`snap-2026-11-11` fetch-log,
     `triage-2026-11-11.md`). The 16 hosts are the remotes of the 16 MCP servers one
     registry owner added the same day (all classified `known_good_control` by rule 3 in
     `endpoint-classes-2026-11-11.jsonl`). The same owner's first 41 servers were found
     to be description- and remote-identical to another owner's directory catalog
     (`docs/mass-family-deepdive-2026-11-08.md` F1), and 53 of the 60 `.fyi` cards ever
     seen on the A2A lane are remotes of that owner (`snapshot-2026-11-11`). So this is
     one catalog family visible in BOTH lanes. On the A2A side all 16 cards are
     unsigned, declare no provider (UNKEYED, so owner-churn grouping cannot see them) and
     light no flag.

   **Rule-3 demotion (adopted at the method gate, 2026-11-16; takes effect at the apply
   step, §11.8).** On the A2A lane a rule-3 name match alone is NEUTRAL, not positive. In
   the frozen weights `hosting_graduated_own_domain` carries weight 0, and the engine
   refuses any frozen weights file that gives it a positive direction or any weight. A
   positive known-good would need an independent endpoint/crawler-arm signal, which this
   lane does not have. Until the apply step the live draft posture in §11.3 ("positive")
   stays in force; it carries no score either way.
2. **KG-share pollution (standing caveat, adopted 2026-11-16).** `known_good_control`
   counts include self-certified own-domain catalogs: one catalog supplied 284 of the
   2026-11-10 KG 852 (33.3%, `docs/a2a-calibration-2026-11-11.md` E1), and the 2026-11-11
   `.fyi` family above earned rule-3 KG on the MCP side the same day its cards entered this
   lane. Every KG count, and any comparative KG statistic across days, lanes or populations,
   carries this caveat next to the number.
3. **Registry-only and dead-card mass owners.** Registry-only MCP families have no
   endpoint to classify. On the A2A lane, 48 of 71 identity-bound card URLs never fetched
   OK, so hosting, signature and drift arms have nothing to observe for them. Factory
   evidence (§11.4) is the only arm that sees them.
4. **Self-declared owner key.** Owner-churn concentration groups on self-written provider
   fields. Evading it means varying the provider block per card; impersonation means
   copying someone else's. A fleet that omits provider is unkeyed (110 of 826 cards,
   11-10) and invisible to the signal.
5. **Testnet-only identity.** Bindings are Sepolia only; `ipfs://` tokenURIs are skipped.
   Identity coverage is a floor, not a census.
6. **Short history.** The method gate counted exactly the minimum: 14 daily windows
   (2026-11-03..16). Every frozen threshold is a 14-window estimate. The escalation
   statistic below, for one, is 11.82 over the 12 transitions before the gate day and 12.13
   with it; thresholds are re-derived at the next freeze, never drifted silently.
7. **Mortality escalation and its blind spot (adopted 2026-11-16).** The escalation bar is
   an internal triage trigger, never a card score input. A window escalates when F ≥ 12
   cards that were OK in the previous window are not OK now (`ok_304` counts as OK; the
   threshold is the mean + 2 sd of the observed daily flow, cross-checked against a Poisson
   tail of ~1 false escalation per 100 windows), or when F ≥ 5 and more than half of F sits
   on the top two operator units (a PaaS tenant host, a raw IP, else a registrable domain).
   It replaces a bar on the cumulative lost-cards STOCK, which trips on accumulated organic
   mortality with no event at all. Backtest over 13 transitions: one escalation, on
   2026-11-16 (concentration leg: 9 losses, 5 of them on the top two units). **Blind spot:**
   neither leg can see a family spread across TLDs or registrars. One registrable domain per
   card maps to one unit per card (the 60 `.fyi` cards above map to 60 units). A
   registrant-keyed unit needs cross-lane data that the A2A artifacts do not carry.

### 11.8 Score status: SHIPPED — scores authorized and publishing

- **Method gate passed 2026-11-16.** All four unlock conditions were met: ≥14 daily windows
  counted from 2026-11-03 (14, through 2026-11-16); thresholds derived from FORUM's own
  observed distribution only, never a peer's curve (internal evidence:
  `docs/a2a-calibration-2026-11-11.md`, `docs/a2a-thresholds-2026-11-12-STAGED.md`,
  `docs/a2a-unlock-2026-11-16.md`); a §9 row documenting the frozen weights file
  (`a2a-drift-0.1.0`, sha256 `399dcb2800add3649146ab112b1554932237d36ba593c5f91d62f9c60a8768fa`);
  UMBRAVISIO's explicit go (2026-11-16).
- **Scores ARE served as of 2026-11-17 (first scored release).** The frozen file replaced
  the INERT draft on 2026-11-16; the first 19:20 run under it (2026-11-17) produced
  963/963 scored records (`score_state: "SCORED_FROZEN_WEIGHTS"`, every score numeric in
  [0,100], single `weights_sha256` = the pinned file), all verifier checks PASS including
  the independent recompute of every score from its own `flag_vector` plus the weights
  file. Distribution: 930 cards at 50 (no weighted signal), 31 at 48
  (`hosting_first_grey`), 1 at 40 (`signature_stopped_verifying`), 1 at 60
  (`signature_appeared_verifiable`); union 961 → 963; max single-card move ±10 as
  designed. Scores are record content covered by the parallel root (§11.6, closed
  2026-11-17); the weights file ships in the release and is served raw at
  `/v1/a2a/weights.json`.
- **The frozen method.** Weights: `signature_appeared_verifiable` 10 (positive),
  `signature_stopped_verifying` 10 (verify first; proposed, not validated: n = 1),
  `hosting_first_grey` 2 (negative, low weight under §3.4), every other signal 0. The
  identity arm stays published evidence, as decided on 2026-11-09 (§11.4). Value =
  50 + Σ sign(direction) × weight × presence, clamped to [0, 100]; presence, so event or
  edit volume never moves a value. Semantics that ship with the file: verdict keying and
  `signature_stopped_verifying` (§11.5); rule-3 neutral and the escalation bar (§11.7).
- **How the score shipped (apply step, completed 2026-11-16/17).** (1) The frozen file
  replaced the INERT draft byte for byte (2026-11-16; rollback artifact
  `docs/drift-weights-inert-draft-b86adeaf.json`). (2) The pipeline's drift step runs the
  engine with an explicit emission switch pinned to the frozen file's sha256 — the engine
  refuses the switch for any other weights file — and the pipeline's LOCKED checks were
  replaced by a scored invariant (verified 2026-11-17: any violation stops the run before
  publish). (3) A2A routes serving scores went live 2026-11-17, founder-gated.
- **A record's own `score_state` is authoritative.** Consumers must never infer a score
  from flags; `SCORED_FROZEN_WEIGHTS` + `weights_sha256` pin the exact recipe, and every
  score is independently recomputable from `flag_vector` + the published weights file.
- **One-line note on the weights file's `_meta` prose:** the file's human-readable
  `_meta.status` lines ("FROZEN CANDIDATE — STAGED, NOT APPLIED"; the pre-gate
  `score null / LOCKED_PRE_METHOD_GATE` wording) predate the apply step and are left
  byte-intact — the file is sha256-pinned by every scored record, so a record's
  `score_state` is authoritative, never the `_meta` prose.
