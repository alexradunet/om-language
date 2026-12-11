Human-Readable Meta-Languages for AI-Generated Code

Research date: December 11, 2026
Scope: projects, tools, and research that could serve as a professional, human-readable, read-only meta-language (common denominator) for reading AI/agent-generated code across .NET, TypeScript, Rust, Go, Python, and other ecosystems, covering both architecture and code files.



Question

Does any established project provide a professional, human-readable, read-only meta-language that acts as a common denominator for reading AI/agent-generated code across languages (.NET, TypeScript, Rust, Go, Python, etc.), covering both architecture and code files?

Executive Summary





The direct answer remains no. As of December 2026, no established project combines deterministic cross-language extraction, a stable human-readable notation with zoom levels, architecture-to-code linking, and read-only regeneration with drift checks in CI. The idea exists only in fragments, and the fragments are consolidating fast.



The strongest direct prototype now has real evidence. CodeZoom (arXiv 2510.06452) published v3 in June 2026 with a within-subjects user study (n=26): usability on par with Claude Code, comprehension of own implementations 56% vs 9% (Wilcoxon p=.005), and over 90% of participants felt more in control of design decisions. It also ships as a VS Code extension. It is still Python-centric and single-file.



The sync problem, previously the weakest pillar, is materializing as point tooling. New 2026 projects make spec-code drift a failing CI check: onspec (conformance verdicts backed by tests and evidence), CorvidLabs spec-sync (bidirectional drift detection, Rust CLI + MCP), and SDD Mode Drift Lock (code and spec must land in the same PR, --fail-on-gap GitHub Action). None of these produce a readable polyglot layer; they police forward-written specs.



The architecture layer is closest to solved. repowise parses 31 languages to full ASTs and emits a regenerable Structurizr DSL C4 model (context, container, component) rebuilt on every push, with views kept separate. LikeC4 (6,810+ commits, active daily in December 2026) added an official code-to-model generator skill in November 2026 and markets its DSL as LLM-friendly. What is still missing is conformance: nothing verifies the generated architecture model against the code it claims to describe.



Spec-driven development industrialized the forward direction but not the reading direction. Kiro (GA since November 2025) uses the semi-formal EARS notation in requirements.md; GitHub Spec Kit reached v1.2.3 (October 2026) with a Converge step and three manual options for how specs age; OpenSpec keeps living Markdown specs; Tessl's spec format is description + capabilities with linked tests + API. All are forward-only authoring workflows, not a notation you read existing code through, and Spec Kit's own docs concede that none of its spec-aging modes is automatic.



AfterVibe remains the clearest read-only articulation of the goal. Paltenghi and Chandra (arXiv 2607.09900, July 2026) reconstruct a natural-language spec (Intent and Rationale, Essential Design Decisions, Undiscoverable Facts) from a session diff and validate it with a blind-agent regeneration test, scoring 0-6 (mean 5.06, refined to 5.74 across 72 real projects). The paper explicitly proposes specs, not code, as the primary human review artifact. An open-source project (VibeCoder) is already discussing adopting its ideas.



Demand-side pressure is documented and quantified. Practitioner and vendor writing in 2026 converges on the same diagnosis: review is the bottleneck because agents produce changes faster than humans can read them. Certora reports the Ethereum Foundation's vulnerability inbox jumping from about 5 reports a week to about 150 a day in January 2026 (99.95% noise), and argues formally verified specifications shift review from code to spec. Reading code was never the goal; reading was how we got guarantees about code.

Methodology

This deepening pass re-examined the four fragment areas from the prior landscape (research prototypes, commercial AI review/doc tools, machine-oriented language-agnostic representations, architecture-as-code / spec-driven development) plus two new angles opened by the prior run's open questions: direct inspection of Kiro and Tessl, and the state of spec-code sync/drift tooling.

Search angles:





Direct verification of the prototype papers (CodeZoom v3, AfterVibe, Natural Language Outlines) against arXiv primary sources, plus third-party review sites (Pith Review) for adversarial checks.



Spec-driven ecosystem survey: Kiro, GitHub Spec Kit, OpenSpec, Tessl, onspec, spec-sync, Drift Lock.



Commercial tool documentation: CodeRabbit, DeepWiki, Swimm, Greptile, repowise.



Machine representations: Semgrep generic AST, tree-sitter, SCIP, Babelfish/UAST, Amazon's CodeStruct, and the independent CodeStruct notation project.



Architecture-as-code: LikeC4, Structurizr/C4 generators, go-structurizr, Sharpitect.



New academic work on pseudocode as an intermediate representation (Pseudo2CodeQA, PseudoBridge, ACM TOSEM translation study).



Practitioner discourse on reviewing AI-generated code.

Sources inspected: arXiv abstract and full-text pages, official vendor documentation, GitHub repositories (commit history used for activity and dating), and vendor and practitioner blogs. Limitations: academic evidence still rests largely on single preprints (CodeZoom, AfterVibe); product claims rest on vendor docs and were not evaluated hands-on; the fast-moving field means this snapshot is dated December 2026.

Findings

1. Research prototypes: the readable abstraction is gaining evidence

CodeZoom / Code Semantic Zooming (ETH Zurich). The project proposes a grammar-driven pseudocode layer (a Goal sentence plus Steps) with expand/collapse semantic zooming, and a bidirectional code-pseudocode translation. Version 3 (June 30, 2026) reports a within-subjects study (n=26): usability matching Claude Code, and on objective multiple-choice questions about participants' own implementations, a subset (n=16) answered 56% correctly with CodeZoom vs 9% with Claude Code (Wilcoxon p=.005). Over 90% of participants reported feeling more in control of design decisions. There is now a public VS Code extension ("Code Semantic Zoom" by Jinsheng Ba). Caveats: the Pith Review of an earlier version flagged a mismatch between the abstract's claimed study and the paper's content, so treat the v3 numbers with care until peer-reviewed; demonstrations remain primarily Python; and the approach is single-file rather than repository-level. (arXiv abstract, Pith Review, VS Code extension)

Natural Language Outlines (Google DeepMind, 2024-2025). Concise prose statements that partition a function into sections and summarize them, proposed as a new modality and interaction surface for AI-assisted development (navigation, diffs, maintenance). Still embedded as comments in the source file rather than a separate notation, and evaluated on Python functions. (arXiv)

AfterVibe (Paltenghi and Chandra, July 2026). Verified directly against the arXiv abstract: from a code artifact plus its conversation trajectory, an LLM extracts an abstract natural-language specification (three sections: Intent and Rationale, Essential Design Decisions, Undiscoverable Facts). Faithfulness is validated by a regeneration test: a blind second agent re-implements from the spec alone, graded 0-6 by a multi-tier pipeline (tests, verification conditions, LLM judge) with up to 3 refinement rounds. Across 72 real-world internal projects the mean regeneration score was 5.06/6, strengthened to 5.74, with diverse implementations that preserve intent. The paper's explicit practical implication: specifications, not code, could become the primary artifact for human review and the source of record. The paper itself notes the gap that matters for this question: no mechanism keeps the spec in sync with later commits. An open-source agent project has an open issue evaluating which AfterVibe ideas to adopt, an early sign of practitioner uptake. (arXiv, Pith Review, VibeCoder adoption issue)

New supporting evidence for pseudocode as the substrate. Three 2026 works strengthen the case that pseudocode is a viable cross-language intermediate:





Pseudo2CodeQA (August 2026): a benchmark isolating structured pseudocode as an explicit intermediate representation, finding it improves functional correctness, reasoning quality, and algorithmic faithfulness in code generation. (arXiv)



PseudoBridge: pseudocode used as a logic-invariant intermediate representation for retrieval alignment between natural language and programming languages. (arXiv)



An ACM TOSEM study (October 2026) finding that pseudocode-based semantic translation helps LLMs with cross-language code translation. (ACM)

Together these suggest a readable pseudocode-like layer is not just a comprehension aid for humans but a machine-useful pivot representation, which matters for regeneration and verification loops.

2. Spec-driven development: the forward direction industrialized

Kiro (AWS, GA November 2025). Kiro generates three artifacts per feature under .kiro/specs/: requirements.md (using the EARS notation, "WHEN [condition] THE SYSTEM SHALL [behavior]"), design.md (architecture, sequence diagrams, implementation considerations), and tasks.md, with approval gates and two workflow variants (Requirements-First, Design-First) plus Quick Spec. EARS is notable: it is the only semi-formal notation in wide commercial use in this space, but it is a requirements syntax for writing specs before code, not a representation for reading existing code. (Kiro docs, Feature Specs, GA date and comparison)

GitHub Spec Kit. Reached v1.0.0 on August 21, 2026 and v1.2.3 on October 22, 2026. The core process is now Specify, Plan, Tasks, Implement, Converge, with a constitution.md read by every phase, plus a growing marketplace (186 community extensions, 42 presets, catalogs, bundles). Most relevant to this research: the 2026 docs force a choice about how specs age: frozen per-feature record, living spec.md contract, or reconciling discoveries back from code. Crucially, none of these is automatic, which is precisely the sync gap. (Spec Kit docs, repository, v1.2 analysis)

OpenSpec (Fission-AI). A lighter-weight MIT-licensed CLI that keeps specs as plain Markdown with concrete scenarios, a propose/apply/archive change cycle, and a validator that rejects zero-delta changes. Positions itself against Spec Kit as "thorough but heavyweight" and keeps "living specifications" in openspec/specs/. Still forward-only: specs are authored, approved, then updated on archive. (GitHub, schema docs)

Tessl. Founder Guy Podjarny's company pursues the strong form: a Tessl spec has three parts (a description of the component, a list of capabilities with linked tests, and an API showing how to use it), the Spec Registry works like a dependency system for versioned specification packages (10,000+ usage specs for open source libraries), and the Tessl Framework plugs into MCP-compatible agents (Claude Code, Cursor, Codex, Gemini CLI) with spec creation, spec-first workflow, and aligned test generation. Podjarny's stated prediction: by end of 2027 developers working with agents will not look at code most of the time. Tessl specs are structured and reviewable but are authored intent artifacts, not a read-only view derived from code, and the Framework remains in closed beta. (Tessl launch blog, Registry tile, overview)

The Böckeler taxonomy remains the best framing. Birgitta Böckeler's analysis (October 2025, on martinfowler.com) distinguishes spec-first (spec guides the first build, then drifts), spec-anchored (spec maintained alongside code with automated checks, the sweet spot for production systems), and spec-as-source (spec is the only human-edited artifact, practical only where generation is trusted). Her follow-up review of Kiro, spec-kit, and Tessl found Kiro essentially spec-first, GitHub aspiring toward spec-anchored, and Tessl pushing spec-as-source. The sought meta-language corresponds to spec-anchored: generated from code, read-only for humans, and kept honest by checks. (Understanding SDD, Kiro, spec-kit, Tessl, history)

Sync and drift tooling (new in this pass). The most important delta since the prior landscape: drift detection is becoming a CI-enforceable primitive.





onspec: "specs that refuse to drift." Every code change is checked against the governing spec; each acceptance criterion names its own proof (a test, a code assertion, or an honest manual check), and only approved verdicts pass. (onspec.sh)



CorvidLabs spec-sync: a Rust CLI and MCP server for bidirectional spec-to-code drift detection that fails CI on undocumented exports and vanished symbols; the same CLI serves editors, a GitHub Action, MCP clients, and agent skills. (GitHub)



SDD Mode Drift Lock: treats spec drift as a process failure; code and spec must be synchronized in the same PR, with algorithmic measurement via a sdd trace GitHub Action (--fail-on-gap) and an UNKNOWN verdict when @spec annotations are missing. (SDD Mode)

These tools prove the fourth pillar is buildable today, but they anchor to human-authored specs, not to a derived, readable, language-agnostic layer.

3. Commercial review and documentation tools: readable, but not a notation

CodeRabbit. Every PR gets a walkthrough with related changes consolidated into plain-language rows and Mermaid sequence diagrams for PRs that change component interactions (sequence_diagrams default on), plus a review-effort estimate (1-5) and a risk rating. In 2026 it shipped "Change Stack" (reorganizing a PR from a flat file list into guided, independent change cohorts) and an Overview page answering "what is this PR and can it merge." Output is free-form prose and diagrams: no stable, learnable format. (Walkthrough docs, Change Stack)

DeepWiki (Cognition/Devin). Auto-indexes repositories and generates read-only wikis with architecture diagrams, summaries, and source links, configured via .devin/wiki.json; steered wikis cap at 30 pages (80 on enterprise). Same limitation: prose and diagrams, regenerated opaquely, no notational contract with the reader. (Devin docs, caps and usage)

Swimm. Now positioned as "agentic modernization" for legacy stacks (COBOL, JCL, PL/I, Java, .NET). The design principle remains the useful one for this research: "Our engine maps every flow and pulls out every business rule straight from the code, to 100% coverage on supported stacks, before any AI runs. An LLM of your choice explains the system from the bottom up, and our expert pods verify every result." Deterministic extraction first, LLM explanation second, human verification third. This is exactly the right substrate philosophy, but the output is documents, not a notation, and coverage is per-supported-stack rather than universal. (Swimm, How it works, Static analysis approach)

Greptile. A codebase index (specialized RAG) powering PR review, natural-language repository Q&A, and internal tool building. Confirms the overlap-check conclusion from the prior run: retrieval and review findings, not a representation. (Greptile docs)

repowise (closest architecture-layer product). Parses 31 languages to a full AST (16 at the "Full tier") and emits a C4 model as Structurizr DSL (workspace or model fragment), regenerated from each index on every push on hosted Pro, with views and styles kept in a separate file the generator never touches. Its own honest mapping is instructive: code can tell you containers (package manifests), components (directory and import clusters), and external systems (imports), but protocols, deployment, and the reason a dependency is declared but never imported must come from people. This is a deterministic, read-only, cross-language architecture layer regenerated in CI, the closest commercial analog to pillars 1 + 3, minus any behavior-level or code-level readable layer. (repowise guide)

4. Machine-oriented language-agnostic representations: the substrate exists





Semgrep generic AST: one unified AST across 35+ languages, built on tree-sitter, converted into a generic AST and an optional Intermediate Language for matching. Third-party code wikis confirm the architecture: language-specific parsers converted into a unified generic AST. (Release notes, parser architecture)



tree-sitter: the de facto incremental parsing substrate for polyglot tooling, error-tolerant, with an S-expression query system. (GitHub)



SCIP (Sourcegraph): a language-agnostic Protobuf code intelligence protocol for precise navigation (definition/references, doc strings, signatures), announced June 2022 and since transitioned to a community-driven open source project. Carries structure, not behavior. (Announcement, Future of SCIP)



Babelfish/UAST (source{d}): the historical Universal AST effort for ML-scale code analysis; documentation survives but the effort is not an active frontier (the prior research pass flagged it as discontinued). (Announcement, Documentation)



Amazon CodeStruct (April 2026): not a notation but a strong signal that AST-grounded interfaces help agents: readCode/editCode primitives over named AST entities improved Pass@1 by 1.2-5.0% on SWE-Bench Verified while cutting tokens 12-38%. (arXiv, Code)



CodeStruct notation (SarthakMishra, independent): a plain-text, human- and machine-readable, language-agnostic notation for describing software structure (dir, file, module, class, func, param, returns, var, with doc attributes and impl blocks), designed for LLM context compression, with hash identifiers for change tracking across versions. This is the only inspected artifact that is literally a readable polyglot meta-notation, but it is a hobby-scale project (30 commits, last activity May 2025, a single developer) covering signatures and structure, not behavior, with no verification story. It demonstrates the notation is trivially easy to start and very hard to make professional. (GitHub)

5. Architecture-as-code: linking architecture down to code

LikeC4. An actively developed (commits daily through December 2026, 6,810+ commits, v1.61.1) C4-inspired modeling DSL and toolchain. It markets itself as LLM-friendly ("syntax that AI agents understand natively") and in November 2026 added an official skill for generating a LikeC4 model from code (commit history confirms feat(skills): add code-to-likec4 model generator). Like Structurizr's DSL, it validates syntax and rules, not conformance to the actual code. (GitHub, LikeC4)

C4-from-code generators. Language-specific options exist (go-structurizr for Go via runtime reflection with YAML rules; Sharpitect for C#, young at 0.2.x on NuGet, relying on annotations and conventions), coding agents can be prompted to emit DSL (any language, but prone to mixing C4 levels and missing modules), and repowise (above) covers 31 languages. The consensus method: regenerate the model from code on every push and keep views and styles separate. (Generator comparison, Claude Code workflow, agent-based C4 derivation)

6. The demand side: review is the documented bottleneck





Certora (November 2026) reports the Ethereum Foundation security team's inbox going from about 5 external reports a week to about 150 a day in January 2026, 99.95% noise, and argues the reviewer's attention should move from code to the specification the code is checked against: a code diff changes every commit while the requirements change only when the product's promises change, and a prover can check any version of the code against the requirement list without a person reading it. (Certora blog)



Engineering-leadership interviews (August 2026) describe review as the failing gate: "the author doesn't want to reread a thousand-line diff their agent generated, and the reviewer has even less reason to read a thousand lines nobody actually wrote"; teams respond with code-level specs that agents implement against. (Rootly)



Practitioner essays converge on the same reframing: "reading the code was never the goal. Reading was just the way we got guarantees about code," with the recommendation to review intent (spec plus tests) and automate the rest. (A Java Geek)

This is the strongest evidence that the sought meta-language has a real job to do: it is not a documentation nicety, it is the proposed review surface for a world where code volume outstrips human reading capacity.

7. The gap, refined

No surveyed project combines all four capabilities:







Capability



Best current fragment



What is missing





Deterministic cross-language extraction



repowise (31 languages to AST, C4 out, rebuilt per push); Swimm (deterministic maps, 100% coverage on supported stacks, expert-verified)



Neither exposes a code-level (not just architecture) readable layer





Constrained human-readable notation with zoom levels



CodeZoom (grammar-driven Goal/Steps pseudocode, expand/collapse, VS Code extension, user study)



Python-centric, single-file, no repository or architecture view





Architecture linked down to code



LikeC4 + code-to-model skill; Structurizr DSL; Spec Kit design.md



No conformance verification against actual code





Read-only regeneration + drift as a failing CI check



AfterVibe (regeneration test, 5.06/6 refined to 5.74); onspec, spec-sync, Drift Lock (CI drift checks)



Regeneration tests are per-session and costly; drift tools police authored specs, not a derived polyglot layer

What changed since the prior pass: each pillar got stronger individually (CodeZoom evidence and extension; LikeC4's official code-to-model generator; CI-grade drift tooling; repowise's deterministic DSL regeneration; pseudocode validated as a machine-useful IR). What did not change: nobody has assembled the intersection, and the two hardest problems are untouched: language-specific semantics showing through a common layer (Rust ownership, Go channels, C# async/LINQ, TypeScript structural types, with Semgrep-style escape hatches like OtherExpr/RawExpr), and a cheap, trustworthy per-commit regeneration check (AfterVibe's pipeline is per-session and compute-heavy; whether it can run on every commit at industrial scale is unmeasured).

Source Notes







Source



Credibility



Last updated





CodeZoom, Code Semantic Zooming (arXiv 2510.06452)



3/5 (preprint with user study, single team)



2026-06-30 (v3)





Pith Review of CodeZoom



3/5 (independent review site, adversarial)



-





Code Semantic Zoom VS Code extension



4/5 (primary artifact)



-





AfterVibe (arXiv 2607.09900)



3/5 (preprint, industrial evaluation, 72 projects)



2026-07-10





Pith Review of AfterVibe



3/5 (independent review site)



-





VibeCoder issue adopting AfterVibe ideas



2/5 (open discussion, unimplemented)



-





Natural Language Outlines (arXiv 2408.04820)



3/5 (preprint, Google DeepMind team)



2025-04-17 (v4)





Pseudo2CodeQA (arXiv 2608.09068)



3/5 (preprint benchmark)



2026-08-10





PseudoBridge (arXiv 2509.20881)



3/5 (preprint)



-





Pseudocode-based code translation study (ACM TOSEM)



4/5 (peer-reviewed journal)



2026-10





Kiro Specs documentation



5/5 (official docs)



-





Kiro Feature Specs, EARS notation



5/5 (official docs)



-





Kiro GA and landscape review



3/5 (independent review, dated)



2026-10-23





GitHub Spec Kit documentation



5/5 (official docs)



-





GitHub Spec Kit repository



5/5 (primary artifact)



2026-11-30 (changelog entries)





Spec Kit v1.2 analysis, spec-aging modes



3/5 (independent review)



2026-10-22 (v1.2.3)





OpenSpec repository



4/5 (primary artifact)



-





OpenSpec spec-driven schema docs



5/5 (official docs)



-





Tessl launch blog, spec format



3/5 (vendor blog)



-





Tessl Registry, spec-driven tile



4/5 (primary artifact)



-





Tessl overview and Podjarny prediction



2/5 (commentary)



-





onspec



3/5 (early product site, claims not independently tested)



-





CorvidLabs spec-sync



3/5 (early open source project)



-





SDD Mode Drift Lock



2/5 (early product docs)



-





Birgitta Böckeler, Understanding Spec-Driven-Development



4/5 (senior practitioner analysis, widely cited)



2025-10





Böckeler on Kiro, spec-kit, Tessl (martinfowler.com)



4/5 (practitioner analysis on respected site)



2025-10





SDD history and taxonomy overview



2/5 (vendor blog)



-





CodeRabbit PR walkthroughs docs



4/5 (official docs)



-





CodeRabbit Change Stack announcement



3/5 (vendor blog)



-





DeepWiki docs



4/5 (official docs)



-





DeepWiki caps and usage guide



2/5 (third-party guide)



-





Swimm homepage



3/5 (vendor, marketing)



-





Swimm, How it works



3/5 (vendor, states the deterministic-first method)



-





Swimm static analysis approach



3/5 (vendor blog)



-





Greptile docs



4/5 (official docs)



-





repowise, Generate C4 diagrams from code



3/5 (vendor guide, self-interested but method-transparent)



2026-10-06





LikeC4 repository



5/5 (primary artifact, commit history inspected)



2026-12-11





LikeC4 site



3/5 (vendor)



-





Semgrep parser and generic AST architecture



3/5 (auto-generated code wiki)



-





Semgrep release notes (generic AST)



4/5 (official docs, dated)



2021-11





tree-sitter



5/5 (primary artifact)



-





SCIP announcement (Sourcegraph)



4/5 (vendor announcement)



2022-06





The future of SCIP (community transition)



4/5 (vendor announcement)



-





Babelfish announcement (source{d})



3/5 (historical vendor announcement)



-





Babelfish documentation



3/5 (archived/historical docs)



-





Amazon CodeStruct (arXiv 2604.05407)



3/5 (preprint, Amazon Science)



2026-04





Amazon CodeStruct code



4/5 (primary artifact)



-





CodeStruct notation (SarthakMishra)



2/5 (hobby project, single author, stale)



2025-05-23





AI-assisted C4 generation workflow



2/5 (practitioner blog)



2026-02





Agent-based C4 derivation from source



2/5 (practitioner blog)



-





Certora, Reviewing AI-Generated Code: Start With the Spec



3/5 (vendor blog, cites first-hand panel account)



2026-11





Rootly, rethinking code review in the AI era



2/5 (vendor interviews)



2026-08-31





On reviewing AI-generated code (A Java Geek)



2/5 (practitioner opinion)



2026-11-22

Conflicts and caveats:





The CodeZoom v3 user-study numbers come from the paper's PDF and abstract; an earlier version was independently criticized (Pith Review) for an abstract describing a study the full text did not contain. Treat comprehension results as promising but not peer-reviewed.



repowise's 31-language AST claim is the vendor's own, published on its own guide; the comparison table it provides is self-interested, though it discloses that and its methods page.



Swimm's "100% coverage" is scoped to "supported stacks," which are a deliberately chosen subset (mainframe plus Java/.NET).



Tessl's Framework remains in closed beta; its registry specs were inspected via public pages, not hands-on.



onspec, spec-sync, and Drift Lock are young projects; their claims were taken from their own docs and not independently tested.



Babelfish's discontinued status is carried over from the prior research pass; inspected sources confirm what it was but not a formal shutdown notice.

Open Questions





Can language-specific semantics show through a common layer? Rust ownership and lifetimes, Go goroutines and channels, C# async/LINQ, and TypeScript structural types need explicit design decisions: which constructs get first-class readable slots, and which fall into escape hatches like Semgrep's OtherExpr/RawExpr? No project has published this design.



Can regeneration tests run cheaply on every commit? AfterVibe's blind-agent regeneration is compute-heavy and session-scoped. Whether deterministic extraction plus incremental LLM summarization can make a per-commit fidelity check affordable at industrial scale is unmeasured, and it is the load-bearing assumption of the read-only design.



Does a readable layer actually improve review outcomes? CodeZoom's 56% vs 9% comprehension result is encouraging but single-context, Python-centric, and not peer-reviewed. No study measures whether reading an abstraction layer improves bug detection versus reading source or prose PR walkthroughs, or whether it hides the low-level defects AI code tends to have.



Notation or prose? CodeZoom and EARS argue for constrained grammar; AfterVibe, NL Outlines, and all commercial tools output free-form prose. Whether reviewers need a learnable notation (same shape everywhere) or just consistent prose attached to stable anchors is an unresolved design bet.



Who owns conformance? LikeC4 and Structurizr validate DSL syntax, not agreement with the code. Whether conformance checks live in the extraction layer (repowise-style AST diffing), the CI layer (spec-sync and Drift Lock style), or a regeneration pipeline (AfterVibe style) is open.



Uninspected candidates: Sourcegraph Cody's documentation features, Unison, CodeQL, and Plandex were not directly examined in this pass either; CodeQL in particular could matter as a declarative cross-language query layer.

Recommendations / Next Steps





Build on the pillar that is closest to done. A prototype of the sought meta-language can be assembled today from existing parts: tree-sitter or Semgrep generic AST for extraction, CodeZoom's Goal/Steps grammar as the readable per-file notation, a C4 DSL (LikeC4 or Structurizr) regenerated by repowise-style AST rollups for the architecture layer, and spec-sync/Drift Lock mechanics repurposed so that a regeneration or AST-anchored diff check fails CI when the readable layer no longer describes the code.



Run the AfterVibe-style check in CI from day one. The single feature that separates a durable artifact from instantly stale documentation is read-only regeneration with drift as a failing check. Design for it at the start; retrofitting it is what every surveyed forward-only tool failed to do.



Pick two languages first, not one. The prior prototypes' Python-only evaluations are their biggest credibility hole. A .NET + Rust or TypeScript + Go pairing forces the semantic-show-through question immediately and produces the design for escape hatches.



Measure review, not comprehension. The decisive experiment for adoption is whether reviewers catch more injected defects through the readable layer plus code-on-demand than through source alone or a CodeRabbit-style walkthrough. Neither CodeZoom nor AfterVibe ran it.



Before building, spend one day directly on the uninspected candidates (Kiro bugfix specs at scale, Tessl Framework closed beta, CodeQL as a readable query layer). The field's velocity since mid-2026 means a three-month-old "no" is unreliable.



Track three signals through 2027: whether CodeZoom extends beyond Python and single files, whether Spec Kit's Converge step gains automatic spec-aging, and whether any CI drift tool starts anchoring to a derived representation rather than an authored spec. Any one of those turning would collapse part of the gap.

