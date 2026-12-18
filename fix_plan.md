# fix_plan.md — resume-tailor

This repo's own durable gate-hole/issue log. Distinct from `~/Claude/loop/fix_plan.md`, which tracks the loop-team build framework's own process/hook issues, not this repo's code defects (standing rule, 2026-07-10).

Migrated from the shared `fix_plan.md` on 2026-07-15, where these entries had been living out of scope.

---

## Auto-merge feature audit (2026-06-15, independent verifier)
- [DONE 2026-06-15 — RE-VERIFIED] H-AM1 DRIFT — FIXED. fde_html_build.py lines 75-81 auto-load bullet_additions.json into UPS/ENO/HCO/CARDINAL/EY banks at import. Re-test: `import fde_html_build` loads all 4 merged keys (ai_team_lead/check_4hrs/costar_global_admin/demo_ceo), texts byte-match the json, and render to HTML end-to-end. Single canonical bank closes the divergence.
- [DONE 2026-06-15 — RE-VERIFIED] H-AM2 RIGHT-SOURCE GUARD — FIXED. ASPIRATIONAL_DENY guard in merge_to_master.py raises on DO-NOT-USE phrases (2,500% ROI, $120M ARGUS verified). Re-test confirms NO false positives: all 5 verified-real bullets pass ($90M/mo, 4hrs, 60+ consultants, $3M+ A/R, $15M+); deny `$3m+ monthly` is scoped so the A/R `$3M+` bullet passes. (Note: separate v4 body cleanup of legacy aspirational lines is a master-doc task, not a merge-feature defect.)
- [DONE 2026-06-15 — RE-VERIFIED] H-AM3 ENFORCEMENT — FIXED. Single append_bullets(section,key,text) entrypoint writes BOTH stores; SKILL Step 4c documents it as MANDATORY/automatic ("Do not wait to be asked"). Re-test confirms entrypoint + Step 4c wording.
- [ ] H-AM4 DEDUP DEPTH (open, cosmetic) — _norm catches case/whitespace/punctuation/em-dash/list-prefix variants, but near-paraphrases pass as new. Re-test CONFIRMS the master docx now carries 2 "Verified Additions" headings with each of the 4 facts appearing 2x as near-paraphrase (older `UPS:`/`ENO:`-prefixed hand line + v2 unprefixed). Build-irrelevant (resumes render from the json bank, not the docx body). FIX (optional): similarity threshold or canonical-key dedup.
- [DONE 2026-06-15 — RE-VERIFIED] Non-destructive + idempotent live: 2 reruns = +0 master / +0 bank, master md5 unchanged, 916 paragraphs stable, anchors intact, bank json round-trips with no mount write-perm issue.

## GATE HOLE — "no single source of truth" / ground-truth-by-consensus (2026-06-24, resume-master diagnosis)
Found while diagnosing why Nnamdi's synthesized master resume was "completely off." The agent assumed a single recoverable ground truth existed in the source files and aimed provenance ("trace output back to source") at a corpus of 80 mutually-disagreeing real artifacts — which only launders one arbitrary version as "correct." Nnamdi named the gap first ("eno also looked wrong, how can you deduce right from wrong"). Root cause was conflating (A) the synthesis inventing/altering facts with (B) the inputs having no coherent truth (a human-owned positioning decision); the deployed dedup-prompt rule only touched (A).
- [DONE] METHOD documented: `public/research/ground-truth-by-consensus.md` (problem class, the reasoning trap, the consensus/invariant-extraction method, transferable problem-solving skills, the 80-resume worked example).
- [REVERTED 2026-06-24] A GROUND-TRUTH-EXISTS gate row was briefly added to `public/VERIFIER.md` then REMOVED at Nnamdi's direction ("its not always true"). Frequency/consensus is a ranking HEURISTIC, not a pass/fail gate (rare≠fabricated — e.g. the real $8,007.10 Nez Perce overpayment; recurring≠true — the EY real-estate framing recurred but was never real). Kept as a documented heuristic in the research note only; the rubric is unchanged. Caveats section added to the research note.
- Cross-ref project write-up: `Job Applier (1)/resumes/nnamdi/THINKING_GAP_no-single-source-of-truth.md`.
- [DONE] Resolved the 2 UNRESOLVED conflicts WITH Nnamdi (UPS title = primary+alternates; ENO end-date = Dec 2025; EY = data-tech only/no RE; outliers excluded) and built `Job Applier (1)/resumes/nnamdi/Nnamdi_Master_Resume_CANONICAL.md` — independent verifier PASS 6/6 (every claim traces to corpus or UPS PDF; EY zero-RE; outliers absent).
- Open: make the canonical master the app's source of truth (set as master directly, or upload+re-synthesize) — pending live sign-in.

