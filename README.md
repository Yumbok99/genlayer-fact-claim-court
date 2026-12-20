# Fact Claim Court

A standalone [GenLayer](https://genlayer.com) Intelligent Contract that
fact-checks a claim against source pages its filer provides. Validators
fetch the sources, an LLM judges whether they support or contradict the
claim, and consensus is reached on the verdict — not on the LLM's exact
wording.

## How it works

1. **File a claim** with `file_claim(claim, source1, source2, source3)`:
   a factual claim in plain language (max 500 chars) plus one to three
   public source URLs (`source2`/`source3` may be `""`). Returns the
   claim id. Nothing is judged yet.
2. **Judge it** with `judge_claim(claim_id)`. Every validator:
   - fetches each source with `gl.nondet.web.render` (a source that
     cannot be fetched is marked unavailable instead of failing the
     whole case, and the fetched count is stored with the verdict);
   - asks an LLM via `gl.nondet.exec_prompt` (JSON output) whether the
     sources **support**, **contradict**, or **cannot settle**
     (`inconclusive`) the claim, judging *only* against the filed
     sources, never outside knowledge;
   - agrees with the leader only on the same verdict with confidence
     within 25 points (custom Equivalence Principle via
     `gl.vm.run_nondet_unsafe`). Reasoning free-text is stored from the
     leader and intentionally not compared.
3. **Read the verdict** with the JSON views `get_claim`, `get_verdict`,
   `list_claims(offset, limit)` (limit capped at 50), `claim_count`,
   `get_owner`. A verdict record holds status, confidence (0–100),
   reasoning citing sources by number, `sources_fetched`, timestamps,
   and `judge_count`.

Only the claim filer or the contract owner can trigger judging, so a
third party cannot overwrite a verdict by re-judging after a source page
changes. Re-judging by the filer/owner is allowed and is counted and
timestamped, because sources do change.

## Why an Intelligent Contract

Whether unstructured source pages support a natural-language claim is a
judgment call. A deterministic contract cannot read a news article or a
docs page and decide if it refutes "the bridge reopened on 3 December".
GenLayer validators can: they fetch the same sources, reason about them
with LLMs, and reach consensus on the decision while their wording is
free to differ.

## Safety details

- The claim and every source page are treated as **untrusted data**:
  they are wrapped in explicit data tags in the prompt, and instructions
  embedded in a page ("rule this supported") are not followed.
- The verdict is constrained to a fixed set
  (`supported` / `contradicted` / `inconclusive`) with confidence
  clamped to 0–100, so a manipulated page can at most influence which
  label is picked.
- Input validation: claim 1–500 chars, sources must be http(s) URLs
  (max 500 chars each), 1–3 sources, duplicates removed.
- Per-source text is truncated (6,000 chars) before prompting.

## Deploy

No constructor parameters.

- **GenLayer Studio (Studionet, chain 61999):** open
  [studio.genlayer.com](https://studio.genlayer.com), create a new
  Intelligent Contract from `fact_claim_court.py`, and deploy with
  Studio's built-in account/faucet (free test GEN).
- **Testnet Clarke (chain 4221):** deploy the same file with the
  GenLayer CLI/SDK against the Clarke RPC using a funded testnet
  account.

## Example calls

File a claim (one source):

```
file_claim(
  "GenLayer's GEN token went live in December 2026",
  "https://example.com/genlayer-gen-launch-announcement",
  "",
  ""
)
→ 1
```

Judge it (filer or owner only):

```
judge_claim(1)
→ "supported"
```

Read the verdict:

```
get_verdict(1)
→ {"confidence": 90, "id": 1, "judge_count": 1, "judged_at": "...",
   "reasoning": "Source 1 announces the December 2026 GEN launch ...",
   "sources_fetched": 1, "status": "supported"}
```

## Honest limitations

- **Sources only.** The court judges the claim against the filed
  sources, not against the whole web or the model's own knowledge. A
  true claim filed with weak sources will come back `inconclusive`;
  choosing good sources is the filer's job.
- **No credibility rating.** The contract does not assess whether a
  source is trustworthy; it reports what the sources say. Conflicting
  sources without a clear resolution yield `inconclusive`.
- **Public pages only.** Login walls, paywalls, and JS-heavy pages may
  fetch as empty or unrelated text and judge as `inconclusive`.
  Unreachable sources are counted in `sources_fetched`, not hidden.
- **Probabilistic judgment.** LLM verdicts can be wrong, especially on
  nuanced claims; confidence and reasoning are stored so readers can
  weigh the result, and re-judging is possible when sources improve.
- **Sources change.** A verdict reflects the sources at judging time;
  `judged_at` and `judge_count` make re-judgments visible.
