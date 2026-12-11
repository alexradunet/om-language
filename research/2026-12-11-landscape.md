# Landscape: human-readable meta-languages for AI-generated code

*Research date: 2026-12-11 · Method: multi-agent deep research (5 search angles, 22 sources, 25 claims each checked by 3 independent adversarial votes; 22 confirmed, 3 refuted). Raw output: [findings](2026-12-11-landscape.findings.md) · [JSON](2026-12-11-landscape.raw.json)*

## Question

Is there any project that provides a professional, human-readable, **read-only** meta-language that acts as a common denominator for reading AI/agent-generated code across .NET, TypeScript, Rust, Go, Python, etc. — covering both architecture and code files?

## Short answer

**No.** No established project does this as of December 2026. The idea exists only in fragments spread across four areas — research prototypes, commercial AI review/doc tools, machine-oriented language-agnostic code representations, and architecture-as-code / spec-driven development. Nobody combines them.

## 1. Closest direct attempts (research prototypes)

| Project | What it does | Limitation |
|---|---|---|
| **CodeZoom** (ETH Zurich, Oct 2025) — [arXiv 2510.06452](https://arxiv.org/html/2510.06452v1) | LLM converts code into pseudocode constrained by an **EBNF grammar**: a one-sentence **Goal** plus **Steps** (natural-language statements or while/if/for blocks). Readers expand/collapse ranges to change the level of detail. | Claims to be language-agnostic but every demo is Python; evaluation is single-file only. |
| **Natural Language Outlines** (Google) — [arXiv 2408.04820](https://arxiv.org/abs/2408.04820) | Concise literate-programming-style prose statements that partition a function into sections and summarize them; proposed as a new modality for AI-assisted code understanding. | Embedded as comments in the source file, not a separate language. Evaluated on Python functions only. |
| **AfterVibe** (Paltenghi & Chandra, Jul 2026) — [arXiv 2607.09900](https://arxiv.org/pdf/2607.09900) | Reconstructs a durable natural-language spec from an agent session's diff + conversation. Verifies it by having a blind second agent regenerate the code from the spec alone, then grading against the original (tests, verification conditions, LLM judge: mean 5.06/6, 5.74 with refinement). Argues specs, not code, could become the primary human review artifact. | No mechanism to keep the spec in sync with later commits. Industrial adoption left as future work. |

## 2. Commercial tools — readable, but not a notation

- **CodeRabbit** ([docs](https://docs.coderabbit.ai/pr-reviews/walkthroughs)) posts a walkthrough on every PR: related changes consolidated into plain-language rows (e.g. 28 files → 2 rows) and Mermaid sequence diagrams for PRs that change component interactions, rendered inline in GitHub/GitLab.
- **DeepWiki** (Devin) ([docs](https://docs.devin.ai/work-with-devin/deepwiki)) auto-indexes repos and generates read-only wikis with architecture diagrams, summaries and source links (capped at 30 pages, 80 for enterprise).
- **Swimm** ([platform](https://swimm.io/platform)) has repositioned (Mar 2026) toward legacy modernization (COBOL, JCL, PL/I, Java, .NET). Its **design principle** is the useful part: map the code **deterministically first** (no LLM), then let an LLM explain it, with human verification.

All of these output free-form prose and diagrams — no stable, learnable format you read the same way everywhere.

## 3. Language-agnostic code representations — built for machines

- **Semgrep generic AST** ([docs](https://semgrep.dev/docs/contributing/cst-to-ast-tips)): one AST for all supported languages. Design note: each language adds only a few constructs others lack; new node kinds are added sparingly, with fallbacks (`OtherExpr`, `RawExpr`) for the leftovers.
- **Babelfish / UAST** ([docs](https://github.com/vmarkovtsev/documentation)): Universal AST for large-scale ML analysis and UAST diffs. Discontinued.
- **SCIP** ([announcement](https://sourcegraph.com/blog/announcing-scip)): symbol index for go-to-definition / find-references; carries doc strings and signatures, nothing about behavior.

None targets human readability — but they are a candidate **deterministic substrate** for a readable layer.

## 4. Architecture-as-code and spec-driven development

- **Structurizr / C4** ([AI docs](https://docs.structurizr.com/ai)): text DSL pitched as LLM-friendly (text-based, versionable, diff-friendly), with an open-source MCP server for validating/parsing/inspecting DSL. Validates syntax and rules — **not** conformance to the code.
- **GitHub Spec Kit** ([blog](https://github.blog/ai-and-ml/github-copilot/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)): "intent is the source of truth"; Specify (what/why, no stack) → Plan (stack/architecture) → Tasks → Implement. Forward-only.
- **SDD taxonomy** ([arXiv 2602.00180](https://arxiv.org/html/2602.00180), after Böckeler on [martinfowler.com](https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)):
  - *spec-first* — guides the first build, then drifts;
  - *spec-anchored* — maintained alongside code with automated checks ("sweet spot for most production systems");
  - *spec-as-source* — spec is the only human-edited artifact; drift eliminated by design but practical only where generation is trusted (OpenAPI stubs, Simulink).

## 5. The gap

No surveyed project combines all four of:

1. **Deterministic cross-language extraction** (Semgrep / tree-sitter / SCIP style, as Swimm does).
2. **A constrained, human-readable notation** with zoom levels (like CodeZoom's Goal/Steps grammar).
3. **Links from architecture down to code** (C4 / Structurizr).
4. **Fidelity verification and sync** — regeneration or round-trip tests (like AfterVibe) run in CI, with the readable layer *regenerated* from code (read-only), so drift becomes a failing check rather than manual upkeep. This corresponds to the *spec-anchored* level.

That intersection is where this project would sit.

## 6. Open design problems

- **Language-specific semantics:** Rust ownership/lifetimes, Go goroutines/channels, C# async/LINQ, TypeScript structural types. What must "show through" the common layer — and how, analogous to Semgrep's `OtherExpr`/`RawExpr` escape hatches?
- **Sync cost:** Is deterministic regeneration + incremental LLM summarization enough? Can AfterVibe-style regeneration tests run cheaply on every commit?
- **Does it actually help?** Unmeasured whether reading an abstraction layer improves comprehension and bug detection versus reading source or prose PR walkthroughs — or hides the low-level defects AI code tends to have.
- **Overlap check:** Kiro specs, Tessl, Sourcegraph Cody, Greptile, LikeC4, CodeQL, Unison produced no verified claims in this run. Kiro and Tessl in particular deserve a direct look before building.

## Caveats

- Academic evidence mostly rests on single arXiv preprints; product findings on vendor docs (quality of output not evaluated).
- "Language-agnostic" claims of the prototypes are untested beyond Python.
- Refuted claims (do not rely on): AfterVibe specs are identifier-free prose (0–3); Swimm renders plain-English rules tied to line ranges (1–2); SDD specs serve as a polyglot readable layer (1–2).
- The field moves fast; this reflects December 2026.
