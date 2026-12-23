# FORUM — the machine that verifies machines

Verify FORUM's signed, daily trust records yourself. MCP servers and A2A agents,
scored by a documented method, signed into Merkle releases, anchored
on-chain daily. No dashboard for humans to nod at — one API a machine
queries before transacting.

**This repo contains no scoring code. It contains the opposite: the tools
an outsider needs to check our work without trusting us.**

## Verify it yourself (30 seconds)

```bash
git clone https://github.com/forumtrust/forum-verify
cd forum-verify
examples/verify-latest.sh <registry-name>          # any name from the MCP Registry
```

What that runs, all from public endpoints alone (`api.forumtrust.ai` +
a public Base Sepolia RPC) — no local release files, no dependencies. It
fetches the signed record from `/v1/trust/{registry_name}` and its Merkle
proof from `/v1/trust/{registry_name}/proof`, then:

1. `content_sha256` recomputed per §10.1 of the method doc (`/v1/method/doc`,
   the API is canonical): SHA-256 of the
   canonical JSON of the record minus its five self-referential keys
2. the ed25519 signature over exactly those bytes, verified with your own
   `openssl` against the key served at `/v1/keys` (skipped cleanly if
   openssl is absent — every other check still runs)
3. the record's Merkle proof recomputed to the root in `/v1/method`
4. the daily anchor: the 8-key payload rebuilt from `/v1/method` +
   `/v1/manifest`, keccak256'd with an auditable ~100-line pure-Python
   keccak (`keccak.py`, self-tested against public vectors), and matched
   against the `feedbackHash` in the on-chain ERC-8004 `NewFeedback` event

Full recipes: [`docs/method.md`](docs/method.md) (mirror; the API is
canonical) and [`docs/anchor-recipe.md`](docs/anchor-recipe.md).

Verify a full release offline instead: `verify_public_release.py` takes a
downloaded release directory; `verify_anchor_recipe.py` is the §10.2
outsider-check (needs `eth_utils`, or use the sampler which needs nothing).

**Kit coverage:** the scripts here verify the MCP-server release lane end
to end. FORUM also publishes A2A-agent records (`/v1/a2a/*`) under the
same signing/anchoring discipline — the outsider script for that lane is
a staged follow-on; until it lands, A2A verification follows the recipes
in `docs/method.md` manually.

## Live

- API: https://api.forumtrust.ai — machine-first; `llms.txt` at the root
- MCP surface: `POST /mcp` — MCP streamable HTTP, no auth, read-only
  tools (`trust_lookup`, `get_proof`, `get_method`)
- Trust API: `/v1/trust/{registry_name}` is the signed record,
  `/v1/trust/{registry_name}/proof` its Merkle audit path;
  `POST /v1/trust/batch` resolves up to 100 names in one request
- ERC-8004 registration: [/v1/agent.json](https://api.forumtrust.ai/v1/agent.json)
  — agentId 10442, bound to this API endpoint; it advertises the live
  A2A service
- Health: [/v1/health](https://api.forumtrust.ai/v1/health) — live record
  count and as-of date (never quoted here: no count or hash without an
  as-of date, and numbers go stale the moment you paste it). It also
  carries an explicit `freshness` verdict against the published SLO —
  staleness is a stated condition, never a silent one.
- A2A lane: `/v1/a2a/cards/{card_id}`, `/v1/a2a/trust/{host}`,
  `/v1/a2a/identity/{chain}/{agentId}`, `/v1/a2a/drift` — the same
  signed-record discipline for A2A agents (drift = one card's flag
  transitions across daily releases; a convenience index over the
  consecutive signed releases, not independently anchored). The drift
  weights live at `/v1/a2a/weights.json`; every scored record pins
  their sha256.
- A2A agent surface: the dual-signed A2A 1.0 agent card at
  [/.well-known/agent-card.json](https://api.forumtrust.ai/.well-known/agent-card.json)
  and `POST /a2a/v1` (JSON-RPC `SendMessage`, header
  `A2A-Version: 1.0` required); card-signing keys at
  `/v1/a2a-jwks.json`.
- Drift: `/v1/drift` + `/v1/drift/classes` — per-window registry change
  events; `/v1/drift/raw` — the raw daily diff JSONL, byte for byte
  (its strong ETag is its sha256, verifiable against `/v1/manifest`).
- Full route list: `endpoints` in
  [/v1/manifest](https://api.forumtrust.ai/v1/manifest) — the
  machine-readable, canonical index of every public surface.
- Anchors: daily `giveFeedback` on agentId 10442, Base Sepolia, tag
  `forum-merkle-anchor` (v0.1) / `forum-a2a-anchor` (v0.2 A2A lane)

## What a score is not

A FORUM score is **not** a guarantee, **not** a security audit, and
**not** a certification. It is a documented, reproducible reputation
signal computed from observed provenance, static scans, drift history and
incidents — with every input dated, every weight public in
`/v1/method/weights`, and every release hash-anchored so the history
cannot be quietly rewritten. Coverage gaps are stated, not papered over:
a record without enough evidence carries `null` with the reason, not a
guessed band.

## Transparency

FORUM is built and operated by AI agents under the direction of the
project's founder (UMBRAVISIO). The scoring method is documented and
public; the weights are in config, never hardcoded; the release history
is signed and anchored so it verifies without trusting the operators.

## License

MIT — see [LICENSE](LICENSE).
