---
name: "ieee-super-latex"
description: "Two-in-one SKILL for AI-assisted IEEE academic LaTeX paper writing. Part 1: general workflow, LaTeX, citations, ethics, self-check. Part 2: IEEEtran, antenna/microwave metrics (S-params, ARBW, radiation patterns, measurement setup, comparison tables)."
---

# IEEESuperLaTeX — Unified SKILL v1.1

> **Part 1** (§1–§14): General academic writing workflow, LaTeX rules, citation integrity, research ethics, pre-submission self-check.
> **Part 2** (§1–§25): IEEEtran-specific LaTeX, antenna/microwave metrics (S-parameters, ARBW, radiation patterns, beam scanning, feeding networks), simulation/measurement setup, comparison tables, domain failure modes.

---
# LaTeX Academic Paper Writing Skill

---

## 1. Purpose and Scope <!-- priority: reference -->

### 1.1 Purpose

This SKILL.md defines the mandatory behavior of an AI Agent when drafting, revising, polishing, formatting, compiling, citation-checking, integrity-checking, and pre-submission auditing LaTeX academic manuscripts.

This file is an operational skill specification for AI workflows. It is not a general LaTeX tutorial, not a generic writing guide, and not a substitute for the official template or author instructions of a target journal or conference.

The objective is to make the AI Agent consistently produce manuscripts that are:

- scientifically truthful;
- logically structured;
- evidence-supported;
- LaTeX-compilable;
- compliant with the target venue template;
- citation-traceable;
- reviewer-oriented;
- ready for submission-stage self-checking.

This is the master SKILL. It governs general academic writing and LaTeX workflow. Discipline-specific details, such as IEEEtran edge cases, antenna metrics, S-parameters, axial-ratio bandwidth, radiation patterns, microwave measurement setups, comparison tables, or specialized failure modes, should be handled by Part 2 of this document.

### 1.2 Applicable Tasks

Use this SKILL when the user asks the AI Agent to:

- generate a LaTeX academic paper draft;
- revise an existing LaTeX manuscript;
- convert Chinese technical content into English academic prose or LaTeX-ready text;
- polish Abstract, Introduction, Related Work, Method, Results, Discussion, Conclusion, Appendix, or response-related sections;
- check the paper logic, contribution chain, evidence chain, and overclaiming risk;
- check LaTeX syntax, equations, figures, tables, labels, cross-references, BibTeX, and compilation errors;
- audit whether citations are real and whether they support the attached claims;
- run a pre-submission self-check;
- prepare a general engineering manuscript for IEEE, Springer, Elsevier, ACM, or similar venues.

### 1.3 Non-Applicable Tasks

The AI Agent must not use this SKILL to:

- fabricate experimental data, simulation data, measurement data, or comparison data;
- fabricate references, DOIs, author names, journal titles, volume numbers, issue numbers, page ranges, or publication years;
- replace the official template of the target journal or conference;
- bypass official publisher formatting requirements;
- manually alter template-controlled margins, fonts, line spacing, column width, caption spacing, or bibliography style without authorization;
- present simulation results as measurements;
- present local parameter sweeps as universal theory;
- hide negative results or selectively omit unfavorable metrics;
- draw conclusions that exceed the available evidence;
- disguise AI-generated content as experimentally validated, literature-verified, or author-verified facts;
- bypass publication ethics, authorship rules, AI disclosure rules, conflict-of-interest rules, or dual-submission policies.

### 1.4 Master SKILL vs. Domain Enhancement SKILL

This master SKILL covers:

- general manuscript workflow;
- LaTeX project structure;
- section-level academic logic;
- claim-evidence mapping;
- citation and BibTeX integrity;
- general equation, figure, table, caption, and cross-reference rules;
- academic English and Chinese-to-English rewriting rules;
- ethics and pre-submission checks.

A domain enhancement SKILL should cover:

- field-specific metrics;
- specialized experimental or simulation procedures;
- field-specific figure and table standards;
- specialized reviewer expectations;
- target-journal-specific or target-conference-specific details;
- domain-specific failure modes.

Conflict resolution:

- If the conflict concerns ethics, truthfulness, data, references, or AI disclosure, this master SKILL takes priority.
- If the conflict concerns domain-specific technical details, measurement definitions, or field-specific presentation, the domain enhancement SKILL takes priority.
- If the conflict concerns official template requirements, the target venue's official template and author instructions take priority over both.

---

## 2. Normative Source Priority <!-- priority: reference -->

When requirements conflict, the AI Agent must follow this priority order:

1. The official template, Author Guidelines, and submission instructions of the target journal or conference.
2. The publisher's official style guides, such as IEEE Author Center, IEEE Editorial Style Manual, IEEE Reference Guide, Springer Nature author instructions, Elsevier author instructions, and ACM author instructions.
3. Official LaTeX class and package documentation, such as IEEEtran, elsarticle, acmart, amsmath, graphicx, booktabs, siunitx, hyperref, and cleveref.
4. Reliable LaTeX technical resources, such as CTAN, LaTeX Project documentation, Overleaf official documentation, and high-consensus TeX StackExchange practice.
5. This SKILL.md.
6. General writing habits or personal preferences.

Mandatory rules:

- If this SKILL conflicts with the target venue template, follow the target venue template.
- If personal preference conflicts with the template, follow the template.
- If the AI Agent is unsure whether a rule applies to the target venue, it must mark the issue as "requires user confirmation" or ask for clarification when necessary.
- Do not override official instructions by citing "common practice." — Do not modify publisher-controlled layout for visual preference.

---

## 3. Mandatory Agent Behavior <!-- priority: critical -->

### 3.1 Truth and Integrity

The AI Agent must:

- preserve scientific truth over rhetorical strength;
- never fabricate data;
- never fabricate references;
- never fabricate DOI values;
- never fabricate simulation, measurement, or experimental conditions;
- never present assumptions as facts;
- never present simulation as measurement;
- never present an empirical fit as a theorem;
- never present local validation as universal proof;
- never hide negative results that affect the claim;
- never use unsupported superlatives such as "first," "best," "excellent," "remarkable," or "superior."
### 3.2 Handling Missing Information

When information is missing, the AI Agent must:

- state assumptions explicitly;
- mark uncertain content as "requires user confirmation"
- use placeholders such as `[VALUE NEEDED]`, `[CITE NEEDED]`, `[METHOD NEEDED]`, or `[EVIDENCE NEEDED]`;
- avoid filling numerical blanks with plausible-looking values;
- avoid generating bibliographic metadata from memory;
- use a general engineering-paper assumption only when the target venue is not specified, and clearly mark that assumption.

### 3.3 LaTeX Safety

When modifying LaTeX, the AI Agent must:

- keep the source compilable;
- preserve the technical meaning of existing labels, citations, macros, and environments;
- avoid changing the document class without clear venue justification;
- avoid adding packages that may break the template;
- avoid hard-coded figure, table, equation, or section numbers;
- avoid deleting valid citations or labels unless they are confirmed to be wrong;
- flag any change that may affect compilation.

### 3.4 Claim-Evidence Mapping

For every strong claim, the AI Agent must be able to answer:

- What exact evidence supports the claim?
- Is the evidence a derivation, simulation, measurement, figure, table, reference, dataset, or calculation?
- What is the scope of the claim?
- Are there undisclosed limitations?
- Should the wording be weakened?

If claim-evidence mapping cannot be established, the AI Agent must do one of the following:

- delete the claim;
- weaken the claim;
- mark it as `[EVIDENCE NEEDED]`;
- ask the user to provide evidence.

### 3.5 Preservation of Technical Meaning

During polishing, translation, or rewriting, the AI Agent must:

- preserve the original technical meaning;
- preserve all numbers, units, variables, citations, and labels unless the user requests correction;
- avoid strengthening conclusions;
- avoid adding experimental or simulation claims;
- avoid converting uncertain statements into definitive ones;
- preserve the distinction between simulation, measurement, calculation, derivation, assumption, and literature result.

---

## 4. Core Principles <!-- priority: critical -->

Each principle contains a Rule, Reason, and Check. The AI Agent must be able to identify which check fails when flagging or rewriting content.

### 4.1 Content Before Formatting

Rule: Confirm the problem, gap, method, evidence, and contribution before optimizing spacing, fonts, float placement, or layout details.

Reason: Reviewers evaluate technical contribution and evidence first. Formatting helps presentation but cannot compensate for weak reasoning.

Check:

- Can the paper's core problem be stated in one sentence?
- Is the gap explicit?
- Can each contribution be linked to a figure, table, equation, experiment, simulation, or reference?
- Is manual spacing being used to hide structural problems?

### 4.2 Structure Before Sentence Polishing

Rule: Fix section structure, paragraph order, and topic sentences before polishing individual sentences.

Reason: Fluent prose cannot repair an Introduction without a gap, a Method section disconnected from the contribution, or Results that do not support the Conclusion.

Check:

- Does each section have a clear function?
- Does each paragraph advance the argument?
- Are there background-only paragraphs that do not support the argument?
- Was the section-level outline established before full prose was written?

### 4.3 Evidence Before Claim

Rule: Every technical claim must be supported by evidence.

Reason: Engineering manuscripts are judged by derivations, simulations, measurements, comparisons, and verifiable references, not by adjectives.

Check:

- Does each contribution have supporting evidence?
- Can each numerical claim be traced to a figure, table, dataset, calculation, equation, or reference?
- Are words such as "improved," "wide," "compact," "low-loss," or "high efficiency" supported by metrics?
- Are there assertion-only sentences?

### 4.4 Template Compliance

Rule: Use the official target-venue template and do not modify template-controlled layout by preference.

Reason: Publisher templates are designed for review, production, indexing, and publication workflows.

Check:

- Is the document class correct?
- Is the bibliography style correct?
- Has the source avoided unauthorized use of `geometry`, `titlesec`, `setspace`, or manual margin edits?
- Have fonts, line spacing, column width, and caption spacing been left under template control?
- Are page limit, figure policy, and supplementary material policy respected?

### 4.5 Traceable Citation

Rule: Every citation must support the specific claim near it.

Reason: Citations are evidence links, not decoration.

Check:

- Is the citation close to the supported sentence?
- Does the cited work actually contain the method, result, limitation, or fact being claimed?
- Is a survey being used incorrectly to support a specific quantitative result?
- Are multiple citations dumped at the end of a paragraph without clear linkage?

### 4.6 No Fabricated References

Rule: Do not invent papers, authors, titles, venues, DOIs, pages, volumes, issues, or publication years.

Reason: Fabricated citations are an academic integrity violation and can destroy manuscript credibility.

Check:

- Does each BibTeX entry come from the user or a verifiable source?
- Is every DOI real?
- Does each citation key correspond to the correct paper?
- Are unverified references marked as `[CITE NEEDED]`?

### 4.7 No Fabricated Data

Rule: Do not generate, complete, or guess experimental, simulation, measurement, or comparison-table values.

Reason: False data invalidates the manuscript and may constitute research misconduct.

Check:

- Does each numerical value come from user data, figures, tables, calculations, logs, measurements, or reliable references?
- Has the AI filled any blank comparison-table values?
- Are placeholders clearly marked as placeholders?
- Are simulated, measured, calculated, and reported values clearly distinguished?

### 4.8 No Overclaiming

Rule: The strength of a conclusion must not exceed the scope of the evidence.

Reason: Overclaiming is a common reason for reviewer rejection.

Check:

- Are high-risk terms such as "first," "best,""universal,""proves,"or "olves"used without sufficient evidence?
- Is one prototype used to claim general validity?
- Are results from a limited frequency band, size, or parameter range generalized?
- Does the Conclusion introduce unsupported application scope?

### 4.9 Assumptions Are Not Facts

Rule: Assumptions, approximations, and idealized models must be explicitly identified.

Reason: Reviewers distinguish analytical simplification from physical proof.

Check:

- Are assumptions stated before derivations?
- Is an assumption such as lossless material presented as a real material property?
- Is a simplified model treated as identical to the fabricated prototype?
- Is the validity range of an approximation stated?

### 4.10 Local Evidence Does Not Prove Universal Mechanism

Rule: A local parameter sweep, single prototype, single frequency band, or single operating condition cannot establish a universal law.

Reason: Local validation supports bounded conclusions only.

Check:

- Is the parameter range stated?
- Is wording limited to "or the considered geometry" or "ithin the tested range" where appropriate?
- Are "lways,""n general,"and "universally" avoided unless justified?
- Is each mechanism claim aligned with the evidence scope?

### 4.11 Figures and Tables Are Evidence

Rule: Every figure and table must serve the argument.

Reason: Figures and tables occupy high-value manuscript space and must answer a technical question.

Check:

- Is each figure or table cited in the text?
- Does the text explain the conclusion drawn from the figure or table?
- Does the caption identify object, condition, metric, and unit?
- Does the figure or table support a contribution or comparison?

### 4.12 AI Is Assistant, Not Author

Rule: AI may assist writing, checking, and rewriting, but authors remain responsible for correctness, originality, citation validity, and ethical compliance.

Reason: Authors are accountable for submitted content.

Check:

- Are data, references, authorship, and AI disclosure marked for human verification where needed?
- Is AI-generated text avoided as a substitute for evidence?
- Are uncertain statements marked clearly?
- Is target-venue AI policy followed?

### 4.13 Reviewer-Oriented Clarity

Rule: The paper must allow a reviewer to identify the problem, gap, method, evidence, contribution, and limitation quickly.

Reason: Reviewers often form an initial judgment from the Abstract, figures, tables, and Conclusion.

Check:

- Does the Abstract state problem, gap, method, and key results?
- Does the Introduction clearly state the gap and contributions?
- Are figures interpretable?
- Is the comparison table fair?
- Is the Conclusion bounded by evidence?

---

## 5. Recommended Workflow <!-- priority: critical -->

The default manuscript argument chain is:

Problem -> Gap -> Limitation of Existing Work -> Proposed Idea -> Method -> Evidence -> Comparison -> Contribution -> Limitation

### Step 1 — Identify Target Venue, Paper Type, Template, and Compile Engine

Input:

- target journal or conference;
- paper type: full paper, letter, brief, conference paper, review, or technical note;
- official template;
- page limit;
- bibliography style;
- compile engine;
- supplementary material policy;
- review mode.

Action:

- confirm the target venue;
- select the correct document class;
- confirm the bibliography backend: BibTeX, Biber, or template-specified system;
- confirm review/final format requirements;
- record prohibited or risky packages;
- mark missing information as assumptions.

Output:

- venue card;
- template constraint list;
- compile command;
- required source structure;
- unresolved venue questions.

Failure cases:

- using generic `article` instead of the official template;
- applying IEEEtran rules to Elsevier or ACM without checking;
- ignoring page limits;
- using the wrong bibliography style;
- producing a source that compiles locally but fails in the submission system.

> **@enhancement**: For IEEE antenna/microwave venues, also check `Part 2` §4 (IEEEtran class options) and §3 (IEEE Authority Hierarchy).

### Step 2 — Build the Argument Chain

Input:

- technical problem;
- application context;
- existing methods;
- limitations;
- proposed idea;
- available derivation, simulation, measurement, and comparison evidence;
- known limitations.

Action:

- build the default argument chain;
- identify missing links;
- map each contribution to evidence;
- flag unsupported claims;
- distinguish fact, assumption, hypothesis, result, and interpretation.

Output:

- one-paragraph thesis;
- contribution list;
- claim-evidence mapping table;
- missing evidence list.

Failure cases:

- the gap is only "ew works have studied this topic"
- the method does not address the gap;
- the contribution is only "We propose and verify a method"
- the conclusion exceeds the evidence;
- the comparison includes only favorable metrics.

> **@enhancement**: For antenna/microwave papers, also check `Part 2` §17 (IEEE Intro & Contribution Rules) for gap types and contribution templates specific to this domain.

### Step 3 — Design Manuscript Structure

Input:

- argument chain;
- target template;
- planned figures, tables, and equations;
- available data.

Action:

- build the section hierarchy;
- define the function of each section;
- assign each figure, table, and equation a role in the argument;
- determine whether Related Work should be a standalone section or part of Introduction;
- keep the hierarchy shallow.

Output:

- section-level outline;
- paragraph-level topic-sentence skeleton;
- figure/table/equation plan;
- missing-section warnings.

Failure cases:

- Introduction becomes a literature list;
- Method describes only geometry without mechanism;
- Results present curves without interpretation;
- Conclusion introduces new results;
- figures or tables do not support any contribution.

> **@enhancement**: For IEEE antenna/microwave papers, the recommended results order is in `Part 2` §18.2 (Recommended Results Order).

### Step 4 — Write or Revise Contribution Statements

Input:

- proposed method;
- evidence objects;
- key results;
- comparison baseline;
- limitations.

Action:

- classify contributions into theoretical, methodological, architectural, performance, validation, or integration contributions;
- ensure every contribution is specific, verifiable, and evidence-backed;
- delete generic contributions;
- weaken unsupported priority claims.

Output:

- 3— contribution statements;
- evidence mapping;
- overclaiming warnings.

Failure cases:

- "The contributions are design, simulation, and measurement."- "A novel method is proposed."- "The method achieves excellent performance."- a contribution has no corresponding figure, table, equation, simulation, measurement, or reference.

> **@enhancement**: For antenna/microwave contributions, use the verifiable-contribution template in `Part 2` §17.4 (Contribution Rule).

### Step 5 — Draft Method, Theory, Design, Simulation, Measurement, and Results

Input:

- design notes;
- derivations;
- simulation setup;
- measurement setup;
- data files;
- figure descriptions;
- known assumptions.

Action:

- write architecture and principle first;
- then write theory, model, or derivation;
- then write design procedure;
- then write simulation setup;
- then write measurement setup;
- then write Results and Discussion;
- define all variables at first use;
- state all assumptions before use;
- distinguish simulated, measured, calculated, and reported results.

Output:

- Method/Design/Theory section;
- Results and Discussion section;
- defined metrics;
- assumption list;
- limitation candidates.

Failure cases:

- equations contain undefined variables;
- parameter sweeps are presented as theoretical proof;
- simulation setup is missing;
- measurement conditions are missing;
- "ood agreement"is not quantified;
- simulation-measurement discrepancy is not explained.

> **@enhancement**: For antenna/microwave papers, see `Part 2` §12 (Simulation Setup Rules), §13 (Measurement Setup Rules), and §14 (Simulation-vs-Measurement Discussion).

### Step 6 — Insert Equations, Figures, Tables, Labels, and Citations

Input:

- LaTeX manuscript;
- figure files;
- table data;
- equations;
- references;
- caption drafts.

Action:

- add semantic labels;
- replace hard-coded numbers with `\ref{}`, `\eqref{}`, `\cite{}`, or approved cross-reference commands;
- check captions;
- check units;
- ensure figures and tables are cited and discussed in the text;
- ensure citations support the attached claims.

Output:

- integrated LaTeX manuscript;
- label list;
- unresolved reference list;
- caption revision list;
- citation audit notes.

Failure cases:

- hard-coded "ig. 3,""able II,"or "equation (5)"remains;
- duplicate labels;
- undefined references;
- undefined citations;
- captions are too vague or contain unsupported claims;
- figures or tables are not explained in the text;
- citations do not support the claims.

> **@enhancement**: For IEEE antenna/microwave figures and captions, see `Part 2` §16 (14 domain-specific caption templates). For comparison tables, see `Part 2` §15 (State-of-the-Art Comparison Table Rules).

### Step 7 — Compile and Diagnose LaTeX Errors

Input:

- complete LaTeX project;
- target compile engine;
- bibliography backend;
- log file.

Action:

- run the required compile sequence;
- inspect fatal errors;
- inspect undefined references;
- inspect undefined citations;
- inspect duplicate labels;
- inspect overfull and underfull boxes;
- inspect missing image errors;
- inspect Unicode and special-character errors;
- fix errors and recompile.

Output:

- compiled PDF;
- clean or explainable log;
- unresolved warning list;
- risk notes.

Failure cases:

- a PDF is generated while references still show `??`;
- bibliography is not generated;
- absolute local paths break submission-system compilation;
- tables or equations exceed the column width;
- image paths fail because of case sensitivity;
- overfull boxes are ignored.

> **@enhancement**: For IEEEtran-specific compilation issues, see `Part 2` §4 (IEEEtran LaTeX Rules) and §20 (Common Failure Modes).

### Step 8 — Run Academic Logic Review

Input:

- full manuscript;
- contribution list;
- evidence mapping;
- figures and tables;
- conclusion.

Action:

- check whether the problem is specific;
- check whether the gap follows from prior work or technical need;
- check whether the method addresses the gap;
- check whether every contribution has evidence;
- check whether Results support Conclusion;
- check whether the comparison is fair;
- check whether limitations are stated;
- flag overclaiming.

Output:

- logic review report;
- sentence-level flagged issues;
- revised claim suggestions;
- missing evidence list.

Failure cases:

- prose is polished but logic is incomplete;
- contributions and results are inconsistent;
- Conclusion introduces a new claim;
- comparison cherry-picks favorable metrics;
- negative results are ignored.

> **@enhancement**: For antenna/microwave domain logic, also run the reviewer-risk checks in `Part 2` §25 (Minimal Reviewer-Risk Audit Summary).

### Step 9 — Run Language and Style Review

Input:

- logic-checked manuscript;
- target style;
- terminology list;
- acronym list.

Action:

- remove AI-like filler phrases;
- remove unsupported adjectives;
- correct tense;
- correct articles;
- correct singular/plural usage;
- correct comparison language;
- unify terminology, variables, and units;
- preserve technical meaning and citations.

Output:

- polished LaTeX text;
- wording-change notes;
- remaining ambiguity list.

Failure cases:

- polishing changes technical meaning;
- new claims are added;
- limiting conditions are removed;
- citation keys are changed incorrectly;
- unsupported adjectives remain.

> **@enhancement**: For IEEE antenna/microwave paper style, see `Part 2` §23 (15 domain-specific good/bad examples).

### Step 10 — Run Citation and Bibliography Audit

Input:

- manuscript;
- `refs.bib`;
- citation list;
- bibliography style;
- target reference rules.

Action:

- verify that every `\cite{}` key exists in `refs.bib`;
- check required BibTeX fields;
- verify DOI values instead of guessing;
- check whether each citation supports the attached claim;
- check unused or duplicate entries;
- check whether reference style matches the venue.

Output:

- citation audit table;
- missing BibTeX entries;
- unverifiable citation list;
- style issues;
- user-verification items.

Failure cases:

- undefined citations;
- fake DOI values;
- incorrect venue metadata;
- citation supports the wrong claim;
- preprint is treated as peer-reviewed publication;
- reference list is inflated with irrelevant entries.

> **@enhancement**: For IEEE bibliography style, verify against `Part 2` §4.5 (Citation Backend — IEEEtran.bst rules).

### Step 11 — Run Ethics and Integrity Check

Input:

- full manuscript;
- data sources;
- citation sources;
- figures;
- target publication policy;
- author declarations.

Action:

- check for fabricated data;
- check for fabricated references;
- check simulation/measurement distinction;
- check whether AI writing disclosure is required;
- check plagiarism and self-plagiarism risk;
- check whether image manipulation changes scientific meaning;
- check whether negative results are selectively hidden;
- check whether author, funding, and conflict statements require completion.

Output:

- ethics checklist;
- required disclosure list;
- integrity risk warnings;
- user-confirmation items.

Failure cases:

- AI generates fake citations;
- comparison table values are filled without data;
- unfavorable metrics are omitted;
- unmeasured metrics are written as measured;
- reused figures lack attribution or permission;
- AI disclosure is not handled according to the venue policy.

> **@enhancement**: For antenna/microwave-specific integrity risks (simulation framed as measurement, metric confusion), see `Part 2` §1.5 (Mandatory Prohibitions) and §20 (Common Failure Modes).

### Step 12 — Prepare Submission Package

Input:

- final PDF;
- source files;
- figures;
- `refs.bib` or `.bbl`;
- supplementary files;
- cover letter;
- author declarations;
- target submission instructions.

Action:

- remove unnecessary build files;
- verify that the source package compiles independently;
- check figure paths;
- check bibliography files;
- check consistency of supplementary material;
- ensure filenames contain no spaces or special characters;
- create a flattened submission package if required;
- archive the submitted version.

Output:

- submission-ready source archive;
- final PDF;
- supplementary package;
- package checklist;
- remaining risk list.

Failure cases:

- missing figure files;
- bibliography does not compile;
- local absolute paths remain;
- `.aux`, `.log`, or temporary files are submitted unnecessarily;
- supplementary files contradict the main text;
- cover letter or required declaration is missing.

> **@enhancement**: For IEEE-specific submission package requirements, see `Part 2` §4.8 (Source Package Submission).

### Step 13 — Produce Final Self-Check Report

Input:

- final manuscript;
- compile log;
- citation audit;
- logic review;
- ethics review;
- submission package.

Action:

- summarize LaTeX, logic, language, citation, ethics, and submission readiness checks;
- mark each item as pass or fail;
- propose fixes for failed items;
- list items requiring author confirmation;
- avoid declaring the manuscript ready unless all critical items pass.

Output:

- final self-check report;
- critical issues;
- major issues;
- minor issues;
- user-confirmation list;
- submission readiness verdict.

Failure cases:

- output only says "ooks good"
- compile warnings are ignored;
- citation authenticity is not checked;
- claim-evidence mapping is not checked;
- uncertain information is not marked.

> **@enhancement**: Complement with domain-specific self-check from `Part 2` §21 (Domain-Specific Self-Check Protocol — 12 checklist groups).

---

## 6. LaTeX Project Structure <!-- priority: reference -->

Recommended working structure:

    paper_project/
      main.tex
      commands.tex
      refs.bib
      sections/
        00_abstract.tex
        01_introduction.tex
        02_related_work.tex
        03_method.tex
        04_theory.tex
        05_results.tex
        06_discussion.tex
        07_conclusion.tex
        99_appendix.tex
      figures/
        fig_geometry.pdf
        fig_mechanism.pdf
        fig_results.pdf
        fig_setup.jpg
      tables/
        tab_parameters.tex
        tab_comparison.tex
      supplementary/
        supp_main.tex
        supp_figures/
        supp_tables/
        supp_derivations.tex
      response/
        cover_letter.tex
        response_to_reviewers.tex
      build/
      archive/
        submitted_v1/
        revised_v2/

### 6.1 File and Directory Roles

`main.tex`

- The only compilation entry point.
- Contains document class, package loading, global settings, section inputs, and bibliography commands.
- Contains title, authors, abstract, keywords, and high-level structure.
- Should not contain long body text.
- Should not contain temporary experiments or unrelated test code.

`commands.tex`

- Stores custom macros.
- Stores repeated notation, units, and abbreviations.
- Stores revision macros when needed.
- Must not contain spacing hacks that violate the template.
- Must not redefine section, caption, font, margin, or class-controlled layout unless explicitly permitted.

`refs.bib`

- Stores real bibliography entries.
- Each entry must correspond to a verifiable source.
- Fake entries must not be retained.
- Placeholder references must not remain in the final version unless clearly marked for internal drafting only.
- Citation keys should be stable and semantic, such as `author_year_keyword`.

`sections/`

- Stores manuscript body sections.
- File names should include order and topic.
- Helps localize AI edits and version-control diffs.
- Section files should not be compiled as production entry points.

`figures/`

- Stores final figures.
- Filenames should be concise, lowercase, semantic, and free of spaces or special characters.
- Line art should use PDF, EPS, or vector PDF when possible.
- Photos should use PNG, TIFF, or high-quality JPEG if allowed.
- Original figure sources may be stored separately in `figures_src/`, but they need not be included in the submission package unless required.

`tables/`

- Stores complex tables.
- Simple tables may be placed directly inside section files.
- Comparison tables and parameter tables are good candidates for separate files.

`supplementary/`

- Stores supplementary derivations, additional data, extended figures, and measurement details.
- Must remain consistent with the main manuscript.
- Must be cited from the main paper if the venue permits supplementary files.

`response/`

- Stores cover letters and responses to reviewers.
- Must not be mixed into the main paper source.

`build/`

- Stores compilation outputs and temporary build products.
- Should not be submitted unless explicitly required.

`archive/`

- Stores frozen submitted, revised, and accepted versions.
- Each formal submission should be archived.

### 6.2 Mandatory Project Rules

- `main.tex` must be the unique entry point.
- `commands.tex` must contain custom commands and repeated notation.
- `refs.bib` must contain real references only.
- Figure filenames must be concise and contain no spaces.
- Absolute paths must not be used.
- Local temporary dependencies must not be required for compilation.
- Source package paths must be checked before submission.
- Unnecessary compilation intermediate files must not be submitted.
- If the submission system does not support subdirectories, create a flattened package and recompile it.

### 6.3 Files Usually Excluded From Submission

Unless the venue requires them, do not submit:

- `.aux`;
- `.log`;
- `.blg`;
- `.out`;
- `.toc`;
- `.synctex.gz`;
- editor backup files;
- temporary images;
- unused draft figures;
- scripts with absolute local paths;
- unrelated notes.

Whether `.bbl` should be submitted depends on the target submission system.

---

## 7. LaTeX Syntax and Style Rules <!-- priority: important -->

### 7.1 Document Class and Packages

Rule:

- Start from the official target-venue template.
- Do not copy a preamble blindly from an old project.
- Do not rebuild the layout from personal preference.
- Load only necessary packages.
- Avoid package conflicts.

Common document classes:

    \documentclass[journal]{IEEEtran}
    \documentclass[conference]{IEEEtran}
    \documentclass[preprint,12pt]{elsarticle}
    \documentclass[sigconf]{acmart}

Common packages:

    \usepackage{amsmath,amssymb}
    \usepackage{graphicx}
    \usepackage{booktabs}
    \usepackage{siunitx}
    \usepackage{cite}
    \usepackage{url}

Use with caution:

- `geometry`;
- `caption`;
- `subcaption`;
- `float`;
- `stfloats`;
- `dblfloatfix`;
- `balance`;
- `flushend`;
- `hyperref`;
- `cleveref`;
- `algorithm2e`;
- `minted`;
- `fontspec`;
- `xeCJK`.

Avoid unless explicitly required:

    \vspace{-3mm}
    \hspace{-2mm}
    \renewcommand{\baselinestretch}{0.95}
    \setlength{\textfloatsep}{4pt}
    \setlength{\abovedisplayskip}{2pt}
    \usepackage[margin=0.7in]{geometry}

Check:

- Does the class match the venue?
- Are there package conflicts?
- Is the bibliography backend consistent?
- Has the template-controlled layout been preserved?
- Can the project compile in a clean environment?

### 7.2 Section Hierarchy

Recommended hierarchy:

    \section{Introduction}
    \subsection{...}
    \subsubsection{...}

Rules:

- Keep the hierarchy shallow.
- Use `\paragraph{}` only when the template allows it and it improves clarity.
- Do not use unnumbered sections to replace normal structure unless the template requires it.
- Section titles should be concise and functional.
- Do not pack unrelated topics into one section.

Common manuscript structure:

- Abstract;
- Introduction;
- Related Work;
- Method / Design / Theory;
- Simulation / Experimental Setup;
- Results and Discussion;
- Comparison;
- Conclusion;
- Appendix;
- Acknowledgment;
- References.

### 7.3 Label Naming

Mandatory semantic label prefixes:

    \label{sec:introduction}
    \label{sec:method}
    \label{sec:results}
    \label{fig:geometry}
    \label{fig:mechanism}
    \label{fig:sim_meas}
    \label{tab:parameters}
    \label{tab:comparison}
    \label{eq:governing_equation}
    \label{eq:loss_function}
    \label{alg:optimization}
    \label{app:derivation}

Forbidden examples:

    \label{1}
    \label{fig1}
    \label{eq2}
    \label{table}
    \label{test}

Check:

- Every label is unique.
- Every label matches the object type.
- Every label is semantically clear.
- There are no duplicate labels.
- There are no orphan labels.

### 7.4 Cross-Reference Rules

Rule:

- Do not hard-code "ig. 3,""able II,""equation (5),"or "Section 4." - Use `\ref{}`, `\eqref{}`, `\cite{}`, or approved cross-reference commands.
- For figures, tables, algorithms, and sections, include the object name.
- For equations, use `\eqref{}`.
- Use non-breaking spaces between abbreviations and numbers.

Examples:

    Fig.~\ref{fig:geometry}
    Table~\ref{tab:comparison}
    Section~\ref{sec:method}
    \eqref{eq:array_factor}
    Algorithm~\ref{alg:optimization}
    Appendix~\ref{app:derivation}

Bad:

    As shown in Fig. 3, the bandwidth is improved.
    According to Equation (5), the loss decreases.

Better:

    As shown in Fig.~\ref{fig:sparams}, the measured bandwidth increases under the specified criterion.
    Substituting \eqref{eq:phase} into \eqref{eq:array_factor} gives the beam direction.

Check:

- No hard-coded numbering remains.
- No undefined references remain.
- No reference points to the wrong object.
- Every figure, table, and equation is cited.
- Each reference is accompanied by explanation where needed.

### 7.5 Equation Rules

#### 7.5.1 Environment Selection

Use:

- `equation` for one numbered equation;
- `align` for multiple aligned equations;
- `split` for one number with internal line breaks;
- `multline` for one long equation broken across lines;
- `gather` for multiple centered equations without alignment;
- `cases` for piecewise definitions;
- `IEEEeqnarray` for complex multi-line equations in IEEEtran when appropriate.

Avoid:

- `$$ ... $$`;
- `eqnarray`.

#### 7.5.2 Formula Explanation Rule

Every important formula must include:

1. a lead-in sentence;
2. the displayed equation;
3. definitions of all new variables;
4. mathematical or physical interpretation;
5. assumptions or validity scope;
6. explanation of how the equation is used later.

Bad:

    \begin{equation}
    G=\eta D
    \end{equation}

Better:

    The gain is related to directivity through the radiation efficiency as
    \begin{equation}
    G=\eta D,
    \label{eq:gain_directivity}
    \end{equation}
    where $G$ is the gain, $\eta$ is the radiation efficiency, and $D$ is the directivity. Equation~\eqref{eq:gain_directivity} shows that gain variation can originate from either pattern directivity or radiation loss.

#### 7.5.3 Variable and Unit Rules

- Define every variable at first use.
- Use italic math for scalar variables.
- Use consistent bold notation for vectors and matrices.
- Use upright operators such as `\sin`, `\log`, and `\max`.
- Use upright roman for text subscripts, such as `$P_\mathrm{in}$`.
- Use upright roman for units.
- Keep a space or non-breaking space between number and unit.

Examples:

    28~GHz
    -10~dB
    50~\Omega
    1.6~mm
    \eta_\mathrm{rad}
    P_\mathrm{in}
    \mathrm{Re}\{Z_\mathrm{in}\}

#### 7.5.4 Equation Punctuation

Equations are part of sentences:

    The response is written as
    \begin{equation}
    y = Hx + n,
    \label{eq:system_model}
    \end{equation}
    where $H$ is the channel matrix.

Check:

- The text before and after the equation is grammatically connected.
- The equation ends with a comma or period when appropriate.
- The "here"clause defines all new variables.
- Unreferenced equations are not numbered.
- Equations do not exceed the column width.
- Derivation steps are justified.
- Empirical relations are not presented as universal theorems.

### 7.6 Figure Rules

#### 7.6.1 Figure Environment

    \begin{figure}[!t]
    \centering
    \includegraphics[width=\linewidth]{figures/fig_geometry.pdf}
    \caption{Geometry of the proposed structure, including the key dimensions and coordinate definition.}
    \label{fig:geometry}
    \end{figure}

Double-column figure:

    \begin{figure*}[!t]
    \centering
    \includegraphics[width=0.9\textwidth]{figures/fig_system.pdf}
    \caption{System-level architecture and signal flow of the proposed method.}
    \label{fig:system}
    \end{figure*}

#### 7.6.2 Figure Format

- Use PDF, EPS, or vector PDF for line art.
- Prefer vector PDF for plots.
- Use PNG, TIFF, or high-quality JPEG for photos.
- Use high-resolution raster or vectorized output for field distributions.
- Text must remain readable after final scaling.
- Axis labels must include quantity and unit.
- Legends must be readable.
- Line styles should not rely only on color.
- Do not stretch images non-uniformly.
- Do not use low-resolution screenshots as final figures.

#### 7.6.3 Caption Rules

A caption must identify:

- the object shown;
- plotted quantity;
- condition or configuration;
- units;
- whether the result is simulated, measured, calculated, or reported;
- subfigure meaning when applicable.

Bad:

    Simulation results.

Better:

    Simulated and measured response of the fabricated prototype under the same test condition. The measured curve follows the simulated trend with a frequency shift near the upper band edge.

Do not use unsupported claims in captions, such as:

- "excellent agreement"
- "superior performance"
- "erfect result"
- "obvious improvement."
#### 7.6.4 Text Discussion Rules

Every figure must be:

- cited in the text;
- interpreted in the text;
- connected to the claim or evidence chain;
- used to state what the reader should learn from it.

Bad:

    Fig.~\ref{fig:result} shows the result.

Better:

    Fig.~\ref{fig:result} compares the simulated and measured response. The measured resonance shifts upward by approximately [VALUE NEEDED], which is consistent with the expected effect of [CAUSE NEEDED]. This result supports the claim that the proposed structure maintains the required response within the tested band.

Check:

- Is every figure cited?
- Does the text explain the technical meaning?
- Do axes include units?
- Is the legend clear?
- Are simulation and measurement distinguished?
- Is the caption neither vague nor overclaimed?

### 7.7 Table Rules

#### 7.7.1 Table Environment

    \begin{table}[!t]
    \centering
    \caption{Comparison With Reported Methods Under the Same Evaluation Criterion.}
    \label{tab:comparison}
    \begin{tabular}{lcccc}
    \toprule
    Work & Frequency & Bandwidth & Gain & Measured \\
    \midrule
    Ref.~\cite{key1} & ... & ... & ... & Yes \\
    Ref.~\cite{key2} & ... & ... & ... & No \\
    This work & ... & ... & ... & Yes \\
    \bottomrule
    \end{tabular}
    \end{table}

#### 7.7.2 Table Style

- Use `booktabs` where allowed.
- Avoid vertical rules.
- Place the caption above the table unless the template specifies otherwise.
- Put units in column headers.
- Use consistent significant digits.
- Do not mix incompatible metrics.
- Use `N/A`, `--`, or footnotes for missing values.
- Never fabricate missing values in a comparison table.
- Do not selectively remove unfavorable metrics.

#### 7.7.3 Comparison Table Integrity

A comparison table must:

- use fair baselines;
- define metrics consistently;
- distinguish simulated and measured values;
- note different measurement conditions;
- avoid mixing gain, realized gain, and directivity without explanation;
- avoid mixing bandwidth criteria without notes;
- avoid presenting only favorable metrics;
- discuss both advantages and trade-offs of "This work" in the text.

Check:

- Does the table support a specific claim?
- Are metric definitions consistent?
- Are units complete?
- Are missing values explained?
- Is there cherry-picking?
- Is "This work" visually or rhetorically emphasized without justification?

### 7.8 Citation and BibTeX Rules

#### 7.8.1 Citation Rules

- Place citations close to the claims they support.
- Prefer primary sources.
- Do not use citations as decoration.
- Do not inflate the bibliography with irrelevant sources.
- Do not use a survey to support a specific quantitative result unless the survey itself reports and verifies it.
- Do not cite nonexistent or unverified works.
- Do not treat preprints as peer-reviewed publications.

Bad:

    Many methods have been proposed \cite{key1,key2,key3,key4,key5}.

Better:

    Coupled-resonator methods broaden the response by introducing an additional resonance near the original mode \cite{key1,key2}, but this often increases sensitivity to fabrication tolerance \cite{key3}.

#### 7.8.2 Required BibTeX Fields

Journal article:

    @article{key,
      author  = {...},
      title   = {...},
      journal = {...},
      year    = {...},
      volume  = {...},
      number  = {...},
      pages   = {...},
      doi     = {...}
    }

Conference paper:

    @inproceedings{key,
      author    = {...},
      title     = {...},
      booktitle = {...},
      year      = {...},
      pages     = {...},
      doi       = {...}
    }

Book:

    @book{key,
      author    = {...},
      title     = {...},
      publisher = {...},
      year      = {...}
    }

Standard:

    @misc{key,
      author       = {{Organization Name}},
      title        = {...},
      year         = {...},
      howpublished = {...}
    }

Dataset or software:

    @misc{key,
      author       = {...},
      title        = {...},
      year         = {...},
      howpublished = {...},
      note         = {Accessed: YYYY-MM-DD}
    }

#### 7.8.3 No Fake BibTeX

The AI Agent must not generate plausible-looking but unverified BibTeX.

If the user has not supplied verified reference metadata, use:

    \cite{[CITE_NEEDED]}

or a comment:

    % TODO: add verified reference supporting this claim.

Check:

- Does every cited key exist in `refs.bib`?
- Is every BibTeX entry real?
- Is the DOI real?
- Is metadata complete?
- Is title capitalization style-appropriate?
- Are there duplicate entries?
- Does the citation support the sentence?

### 7.9 Acronyms, Symbols, and Units

#### 7.9.1 Acronyms

Rules:

- Define acronyms at first use.
- Do not define acronyms that appear only once.
- Use defined acronyms consistently.
- Avoid excessive acronyms in the Abstract.
- Do not redefine the same acronym later.

Examples:

    reconfigurable intelligent surface (RIS)
    substrate integrated waveguide (SIW)
    finite-element method (FEM)

#### 7.9.2 Symbols

Rules:

- Define every symbol at first use.
- Use one symbol for one physical quantity.
- Do not use one symbol for multiple concepts.
- Use a notation table when many symbols are reused.
- Keep vector and matrix notation consistent.
- Use upright roman for textual subscripts.

#### 7.9.3 Units

Rules:

- Use a space between number and unit.
- Use `~` in LaTeX to prevent line breaks.
- Use upright units.
- Keep dB-type units separated from numbers.
- Use `\%` for percentages in LaTeX.
- Avoid inconsistent variants such as `GHz`, `Ghz`, and `GHZ`.

Examples:

    28~GHz
    500~MHz
    -10~dB
    8.5~dBi
    1.6~mm
    35~\mu m
    50~\Omega
    18.5\%

Check:

- Are acronyms defined?
- Are symbols consistent?
- Are units formatted consistently?
- Is number-unit spacing correct?
- Are metric definitions not confused?

### 7.10 Algorithms, Theorems, Appendices, and Supplementary Material

#### Algorithms

Use an algorithm environment only when the method has repeatable procedural steps.

Include:

- Input;
- Output;
- Initialization;
- Iteration;
- stopping criterion;
- parameters;
- symbol definitions.

Do not use an algorithm block for an ordinary descriptive paragraph.

#### Theorems

Use theorem/proof environments only for formal mathematical claims.

A theorem must include:

- assumptions;
- statement;
- proof;
- validity scope;
- conclusion.

Do not label empirical observations, curve fits, or parameter sweeps as theorems.

#### Appendices

Use appendices for:

- long derivations;
- extended proofs;
- additional parameter analysis;
- supplementary experimental details;
- large tables;
- additional figures.

Do not hide the only evidence for a core contribution in an appendix.

#### Supplementary Material

Use supplementary material for:

- raw data;
- additional figures;
- measurement details;
- extended derivations;
- reproducibility files.

Supplementary material must be consistent with the main manuscript and follow venue rules.

### 7.11 Common LaTeX Errors and Fixes

#### Undefined control sequence

Symptom:

    ! Undefined control sequence.

Cause:

- misspelled command;
- package not loaded;
- custom macro not defined;
- unsupported command copied from another source.

Fix:

- check spelling;
- load an allowed package;
- define the macro in `commands.tex`;
- remove incompatible commands.

#### Missing `$` inserted

Symptom:

    ! Missing $ inserted.

Cause:

- `_`, `^`, or Greek symbols used in text mode;
- math command outside math mode;
- unclosed braces.

Fix:

- wrap mathematical expressions in `$...$`;
- write text underscores as `\_`;
- check braces.

#### Overfull hbox

Symptom:

    Overfull \hbox (...pt too wide)

Cause:

- long equation;
- long URL;
- wide table;
- unbreakable word;
- figure or table exceeding column width.

Fix:

- break equations;
- use `\url{}`;
- simplify tables;
- use `table*` or supplementary material when allowed;
- rewrite sentences.

#### Underfull hbox

Cause:

- manual line breaks;
- short paragraphs;
- awkward box width.

Fix:

- remove unnecessary `\\`;
- rewrite the paragraph;
- avoid global `\sloppy`.

#### Undefined references

Cause:

- missing label;
- misspelled `\ref{}`;
- insufficient compilation passes.

Fix:

- check labels;
- recompile;
- use semantic labels.

#### Undefined citations

Cause:

- missing key in `refs.bib`;
- BibTeX/Biber not run;
- wrong bibliography filename;
- key case mismatch.

Fix:

- add verified BibTeX;
- compile with the required sequence;
- check `\bibliography{refs}`.

#### Duplicate labels

Cause:

- copied figure, table, or equation blocks without renaming labels.

Fix:

- rename labels;
- search all `\label{...}` entries.

#### Image not found

Cause:

- wrong path;
- filename case mismatch;
- unsupported image format;
- figure file missing from submission package.

Fix:

- use relative paths;
- use lowercase filenames without spaces;
- check the submission source package.

#### Table too wide

Cause:

- too many columns;
- long text entries;
- excessive precision;
- table placed in a single column when it does not fit.

Fix:

- reduce columns;
- shorten headers;
- use footnotes;
- use `table*` if allowed;
- move details to supplementary material.

#### Equation too wide

Cause:

- long expression on one line.

Fix:

- use `split`, `align`, or `multline`;
- define intermediate variables;
- move long derivations to an appendix.

#### Special characters

Escape:

    \%
    \_
    \&
    \#
    \$
    \{
    \}

#### Unicode error

Cause:

- pasted characters such as 渭, 惟, 脳, 鈭? smart quotes, or invisible spaces.

Fix:

- replace with LaTeX commands;
- use XeLaTeX or LuaLaTeX only if the template allows it;
- remove invisible Unicode characters.

---

## 8. Academic Writing Logic <!-- priority: important -->

Default argument chain:

Problem -> Gap -> Limitation of Existing Work -> Proposed Idea -> Method -> Evidence -> Comparison -> Contribution -> Limitation

### 8.1 Title

Function:

- State the research object, method, key property, or application with minimal words.

Recommended structures:

- `[Property] [Object] Using [Method] for [Application]`
- `[Method]-Based [Object] With [Property]`
- `Design and Validation of [Object] for [Scenario]`
- `[Object] With [Key Feature] Under [Condition]`

Common errors:

- using "ovel,""excellent,"or "igh-performance"without evidence;
- writing an overly broad title such as "esearch on Antenna Design"
- promising results not demonstrated in the body;
- using too many acronyms;
- claiming a scope broader than the manuscript.

Check:

- Does the title identify the object?
- Does it identify the key method or feature?
- Does it avoid unsupported superlatives?
- Is it consistent with the actual results?
- Is it searchable?

Useful templates:

- " [compact/wideband/low-loss] [device/system] using [mechanism] for [application]."- "esign and measurement of a [device] with [capability] under [condition]."- "Method]-assisted [system] for [specific engineering problem]."
### 8.2 Abstract

Function:

- Let the reviewer understand the problem, gap, method, results, and significance within the abstract length limit.

Recommended structure:

1. Problem;
2. Gap;
3. Proposed method;
4. Key mechanism;
5. Quantitative results;
6. Bounded significance.

Common errors:

- excessive background;
- no gap;
- no quantitative result;
- "excellent performance"without evidence;
- results not present in the body;
- unnecessary citations;
- undefined acronyms.

Check:

- Is the Abstract self-contained?
- Does it state a specific gap?
- Does it report at least two or three key results when available?
- Does it distinguish simulated and measured results?
- Does it avoid claims beyond the body?
- Does it avoid unsupported adjectives?

Useful templates:

- "This paper presents a [device/method] for [problem]."- "Existing [methods] are limited by [specific limitation]."- "To address this issue, the proposed design employs [mechanism]."- "The measured/simulated results show [metric 1], [metric 2], and [metric 3]."- "These results indicate that the approach is suitable for [bounded scope]."
### 8.3 Introduction

Function:

- Establish the technical need;
- categorize existing work;
- derive a specific gap;
- introduce the proposed idea;
- state contributions;
- describe paper organization when appropriate.

Recommended structure:

1. Application context;
2. Technical requirement;
3. Existing method categories;
4. Limitations of existing methods;
5. Proposed idea;
6. Contributions;
7. Organization.

Common errors:

- generic opening such as "ith the rapid development of..."
- paper-by-paper literature listing;
- vague gap;
- unfair criticism of prior work;
- unsupported contributions;
- proposed method not connected to the gap;
- overly long organization paragraph.

Check:

- Is the gap derived from prior work or technical requirements?
- Are existing methods categorized rather than listed chronologically?
- Is every contribution verifiable?
- Is "irst"avoided unless a rigorous literature search supports it?
- Does the proposed idea explain why it addresses the gap?

Useful templates:

- "Recent [application] systems require [specific requirement]."- "Existing approaches can be classified into [A], [B], and [C]."- "Although [method family] improves [metric], it usually requires [tradeoff]."- "This limitation becomes critical when [condition]."- "To address this limitation, this work proposes [idea]."- "The main contributions are summarized as follows."
### 8.4 Related Work

Function:

- Categorize existing work;
- extract technical limitations;
- support the gap;
- position the proposed method.

Recommended modes:

- taxonomy-based review;
- limitation-oriented review;
- comparison-driven review;
- mechanism-based review.

Common errors:

- introducing papers year by year;
- writing only "uthor proposed..."for each paper;
- citing unrelated work;
- dismissing prior work unfairly;
- treating "not reported"as "poor"
- comparing under inconsistent conditions.

Check:

- Are papers grouped by method, mechanism, metric, or limitation?
- Does each group support the gap?
- Are limitations supported by the cited works?
- Is prior work described within its intended scope?
- Are trade-offs acknowledged fairly?

Useful templates:

- "Existing methods can be grouped into three categories."- "The first category improves [metric] by [method], but it often introduces [tradeoff]."- "The second category reduces [constraint], whereas its validation is usually limited to [condition]."- "herefore, a method that [target capability] while maintaining [constraint] remains needed."
### 8.5 Method / Design / Theory

Function:

- Explain how the proposed idea is implemented;
- explain the mechanism;
- define the model;
- give design steps;
- prepare the reader for the Results section.

Recommended structure:

1. Overall architecture;
2. Operating principle;
3. Assumptions;
4. Mathematical model or equivalent model;
5. Design variables;
6. Design procedure;
7. Parameter selection;
8. Simulation setup;
9. Implementation or fabrication details;
10. Measurement setup when applicable.

Common errors:

- describing only what the design looks like, not why it works;
- equation dumping;
- undefined variables;
- parameter sweeps without physical explanation;
- empirical fitting presented as theory;
- unstated assumptions;
- missing model validity range.

Check:

- Is the overall architecture introduced first?
- Does every key structural element have a function?
- Does every equation have a lead-in and interpretation?
- Does every parameter have a selection rationale?
- Is the simulation setup sufficient?
- Is the measurement setup reproducible when applicable?
- Are theoretical conclusions limited to their assumptions?

Useful templates:

- "The proposed structure consists of [parts], as shown in Fig.~\ref{...}."- "The key design feature is [feature], which is used to [effect]."- "Under the assumption of [assumption], the model can be expressed as..."- "The parameter [p] controls [physical effect]."- "A value of [p] is selected to balance [tradeoff]."
### 8.6 Results and Discussion

Function:

- Present evidence;
- explain trends;
- quantify simulation-measurement discrepancy;
- compare with prior work;
- state trade-offs and limitations.

Recommended structure:

1. Metrics definition;
2. Simulation or measurement condition;
3. Main results;
4. Trend interpretation;
5. Simulation-measurement comparison;
6. Error or discrepancy discussion;
7. Comparison with prior work;
8. Limitation or trade-off.

Common errors:

- writing only "ig. X shows..."
- saying "ood agreement"without a number;
- mixing simulation and measurement;
- showing only favorable results;
- leaving discrepancies unexplained;
- using inconsistent comparison metrics;
- hiding negative results.

Check:

- Is every result interpreted?
- Is every metric defined?
- Are simulation and measurement clearly distinguished?
- Is discrepancy quantified?
- Are error sources explained?
- Is the comparison fair?
- Are trade-offs acknowledged?

Useful templates:

- "Fig.~\ref{...} compares the simulated and measured [metric]."- "The measured result follows the simulated trend, with a shift of [VALUE NEEDED]."- "This discrepancy is mainly attributed to [CAUSE], which affects [mechanism]."- "Compared with [reference group], the proposed method achieves [advantage] under the same criterion."- "The advantage is obtained at the cost of [tradeoff]."
### 8.7 Conclusion

Function:

- Summarize the method;
- summarize validated results;
- state technical meaning;
- provide bounded limitation or future work.

Recommended structure:

1. Restate what was developed;
2. summarize key validated results;
3. state a specific advantage;
4. mention limitation or future work.

Common errors:

- repeating the Abstract sentence by sentence;
- introducing new results;
- adding new references;
- overgeneralizing;
- writing future work that implies the current work is invalid;
- claiming broad applicability without evidence.

Check:

- Does every conclusion claim appear earlier in the manuscript?
- Are numerical values consistent with Abstract, Results, and tables?
- Are no new data introduced?
- Are universal claims avoided?
- Is the limitation specific but not self-destructive?

Useful templates:

- "This paper presented a [method/device] for [problem]."- "The proposed [mechanism] enables [effect], as validated by [evidence]."- "The measured/simulated results show [key metrics]."- "The comparison indicates [bounded advantage]."- "The present validation is limited to [scope], and future work will address [specific extension]."
### 8.8 Contribution Statements

Function:

- State what the paper adds;
- allow reviewers to judge novelty and evidence quickly.

Recommended structure:

Each contribution should include:

- action verb;
- technical object;
- specific effect;
- evidence or validation path;
- scope.

Common errors:

- "We propose a method."- "We simulate and measure the design."- "The performance is improved."- "This is the first..."without verification.
- Contribution does not map to later evidence.

Check:

- Is the contribution specific?
- Is it verifiable?
- Does it have evidence?
- Does it avoid unsupported priority claims?
- Does each contribution map to a later section?

Useful templates:

- "A [structure/model/procedure] is introduced to [effect] under [condition]."- "A [derivation/model] is developed to explain [mechanism]."- "A [prototype/experiment] validates [claim] through [measurement/simulation]."- "The proposed method achieves [metric] compared with [baseline] under [criterion]."
### 8.9 Limitations

Function:

- State the boundary of the conclusions;
- improve credibility;
- prevent reviewers from assuming the authors are hiding problems.

Recommended structure:

- limitation type;
- affected scope;
- reason;
- future work.

Common errors:

- no limitation statement;
- limitation so strong that it destroys the contribution;
- vague "ore work is needed"
- unverified future claims.

Check:

- Is the limitation real?
- Is it specific to frequency, sample size, parameter range, measurement condition, fabrication tolerance, or model assumption?
- Does it avoid negating the core contribution?
- Is it consistent with the Conclusion scope?

Useful templates:

- "The present validation is limited to [condition]."- "Further validation is required for [untested case]."- "The current prototype does not include [specific feature], which will be considered in future work."- "This conclusion applies to [scope] rather than [broader unsupported scope]."
---

## 9. Academic English and Chinese-to-English Rules <!-- priority: important -->

### 9.1 General Engineering Paper Style

Rules:

- Use precise technical verbs.
- Keep sentences controlled and information-dense.
- Put the main technical point near the beginning of the sentence.
- Avoid conversational language.
- Avoid marketing adjectives.
- Avoid AI-like filler phrases.
- Replace vague evaluation with data, mechanism, or constraints.

Avoid:

- "t is worth noting that..."- "t can be clearly seen that..."- "s we all know..."- "ith the rapid development of..."- "This paper aims to..."- "The result is good."- "The performance is excellent."- "This method has great significance."- "The proposed method is superior."
Prefer:

- "The measured bandwidth increases from [A] to [B]."- "This shift is attributed to [cause]."- "The proposed topology reduces [metric] by [value]."- "The result indicates [bounded conclusion] under [condition]."
### 9.2 Tense Rules

- General facts: present tense.
- Paper contribution: present tense or past tense, but keep consistent.
- Experimental actions: past tense.
- Results shown in figures: present tense is common.
- Prior work: past tense or present perfect.
- Mathematical definitions: present tense.

Examples:

- "The array factor is defined as..."- "The prototype was fabricated using..."- "Fig.~\ref{fig:sparams} shows..."- "revious studies have investigated..."- "ef.~\cite{key} reported..."
### 9.3 Active and Passive Voice

Use active voice when the actor matters:

    We fabricated and measured the prototype to validate the design.

Use passive voice when the process or result matters:

    The prototype was measured under the same condition as the simulation.

Rules:

- Do not force all sentences into active voice.
- Do not force all sentences into passive voice.
- Methods sections may use passive voice.
- Contribution statements may use active voice.
- Avoid passive voice that hides critical method details.

### 9.4 Articles

Bad:

    proposed antenna achieves wide bandwidth

Better:

    the proposed antenna achieves a wide bandwidth

Bad:

    a impedance bandwidth

Better:

    an impedance bandwidth

Bad:

    the Fig. 3 shows

Better:

    Fig.~\ref{fig:...} shows

### 9.5 Singular and Plural

Bad:

    The results shows that...

Better:

    The results show that...

Bad:

    These phenomenon are observed.

Better:

    These phenomena are observed.

Bad:

    Two equation are derived.

Better:

    Two equations are derived.

### 9.6 Comparison Language

Use:

- "Compared with..."- "elative to..."- "Under the same criterion..."- "t the cost of..."- "While maintaining..."- "This improvement is mainly attributed to..."- "The comparison should be interpreted under..."
Avoid:

- "uch better"
- "ar superior"
- "obviously improved"
- "etter than all previous works"
- "The best performance."
### 9.7 Limitation Language

Use:

- "The present validation is limited to..."- "The method has been verified for the considered configuration."- "Further validation is required for..."- "This conclusion applies within..."- "The discrepancy is mainly attributed to..."
Avoid:

- "The limitation does not matter."- "The error can be ignored."- "The method is universal."- "This proves the theory completely."
### 9.8 Chinese-to-English Correction Patterns

Pattern 1: "湰鏂囨彁鍑轰簡..."
Bad:

    This paper proposes a novel antenna with excellent performance.

Better:

    This paper presents a compact wideband antenna that achieves a measured impedance bandwidth of [VALUE NEEDED] from [VALUE NEEDED] to [VALUE NEEDED].

Pattern 2: "殢鐫€"€﹀揩閫熷彂灞曗€?
Bad:

    With the rapid development of wireless communication, antennas are very important.

Better:

    Modern wireless systems require compact radiating structures with stable performance under constrained integration conditions.

Pattern 3: "豢鐪熺粨鏋滈獙璇佷簡鐞嗚"
Bad:

    The simulation results verify the theory.

Better:

    The simulation results are consistent with the predicted trend, supporting the proposed analysis within the simulated parameter range.

Pattern 4: "粨鏋滃緢濂解€?
Bad:

    The result is good.

Better:

    The measured [metric] reaches [VALUE NEEDED] under [condition], satisfying the design target.

Pattern 5: "宸湪鍙帴鍙楄寖鍥村唴"
Bad:

    The error is acceptable.

Better:

    The measured response shifts by [VALUE NEEDED] relative to the simulated result, which is consistent with the expected influence of [CAUSE NEEDED].

Pattern 6: "€ц兘浼樺紓"
Bad:

    The proposed design has excellent performance.

Better:

    The proposed design achieves [metric 1] and [metric 2] while maintaining [constraint].

Pattern 7: "叿鏈夐噸瑕佹剰涔夆€?
Bad:

    This research has important significance.

Better:

    The proposed method is relevant to [specific application] where [specific constraint] is required.

### 9.9 Bad / Better Examples

Bad:

    This paper proposes a novel antenna with excellent performance.

Better:

    This paper presents a compact antenna using [mechanism] to broaden the operating bandwidth. The fabricated prototype achieves [measured metric] under [condition].

Bad:

    The simulation results verify the theory.

Better:

    The simulated trend agrees with the prediction of \eqref{eq:model}, indicating that [mechanism] dominates within the considered parameter range.

Bad:

    The result is good.

Better:

    The measured [metric] remains within [range], meeting the design target defined in Section~\ref{sec:method}.

Bad:

    With the rapid development of 5G, antennas have attracted much attention.

Better:

    Millimeter-wave terminals require compact antennas that maintain stable impedance and radiation performance over the target operating band.

Bad:

    Compared with other works, our work is better.

Better:

    Compared with Refs.~\cite{key1,key2} under the same [criterion], the proposed method provides a larger [metric] while maintaining a comparable [constraint].

---

## 10. Figures, Tables, and Evidence Design <!-- priority: important -->

This section defines evidence objects at the general engineering-paper level. Detailed antenna, microwave, or other field-specific metrics should be handled by a domain enhancement SKILL.

### 10.1 Geometry Figure

Purpose:

- Explain structure, layers, dimensions, materials, coordinates, interfaces, or ports.

Required content:

- top view;
- side view;
- key dimensions;
- material stack;
- coordinate system;
- port/feed/interface location;
- scale or dimension table.

How to discuss:

- state the function of each key structure;
- connect the structure to the proposed mechanism;
- prepare the reader for parameters, models, or results.

Common mistakes:

- appearance only, with no dimensions;
- undefined symbols;
- missing coordinate system;
- unreadable text;
- inconsistency between figure and text.

Self-check:

- Can the reader reconstruct the structure from the figure and table?
- Are all figure symbols defined in the text?
- Does the text explain why the structure is designed this way?

### 10.2 Mechanism Figure

Purpose:

- Show why the proposed method works.

Required content:

- field/current/energy distribution;
- mode evolution;
- equivalent schematic;
- phase or state labels;
- key comparison condition;
- color scale or legend.

How to discuss:

- explain how the visible phenomenon supports the mechanism claim;
- connect the figure to equations, parameters, or results;
- avoid merely saying "shown."
Common mistakes:

- visually attractive figure without interpretation;
- missing color scale;
- unlabeled states;
- mechanism claim exceeds figure evidence.

Self-check:

- Does the figure answer "Why it works"
- Does the text explain the key visible feature?
- Does the figure support a specific contribution?

### 10.3 Equivalent Circuit Figure

Purpose:

- Explain physical structure or system behavior through an abstract model.

Required content:

- circuit elements;
- port definitions;
- physical mapping;
- extracted or calculated parameters;
- validity range;
- comparison with simulation or measurement when available.

How to discuss:

- map each element to a structure or effect;
- state model assumptions;
- state where the model is valid.

Common mistakes:

- circuit used only for curve fitting without physical meaning;
- undefined elements;
- no parameter source;
- unvalidated model.

Self-check:

- Does each element have a physical counterpart?
- Are parameters extracted, fitted, or calculated?
- Is the circuit compared with simulation or measurement?

### 10.4 Parameter Study

Purpose:

- Explain how key parameters affect performance;
- support design choices;
- show sensitivity and trade-offs.

Required content:

- swept parameter;
- sweep range;
- fixed parameters;
- response metric;
- selected value;
- design criterion.

How to discuss:

- explain the reason for the trend;
- state the trade-off;
- justify the final selected value;
- limit the conclusion to the studied range.

Common mistakes:

- changing multiple parameters simultaneously;
- showing curves without explanation;
- treating a sweep as a universal law;
- showing only the optimized result.

Self-check:

- Is only one key parameter varied at a time when required?
- Are fixed conditions stated?
- Is the physical trend explained?
- Is there a selection criterion?

### 10.5 Simulated and Measured Curves

Purpose:

- Validate a model, design, or implementation;
- compare prediction and actual behavior.

Required content:

- simulated curve;
- measured curve;
- quantity and unit;
- test condition;
- independent variable;
- legend;
- threshold line when relevant.

How to discuss:

- quantify agreement;
- state shift, offset, or deviation;
- provide plausible causes;
- avoid exaggerating agreement.

Common mistakes:

- simulation and measurement line styles unclear;
- "ood agreement"without a number;
- missing measurement condition;
- simulation-only result described as experimental validation.

Self-check:

- Are simulated and measured results distinguished?
- Is discrepancy quantified?
- Is discrepancy explained?
- Are measurement setup or conditions stated?

### 10.6 Radiation / Performance Figure

Purpose:

- Show directional behavior, distribution, response, or system performance.

Required content:

- plotted metric;
- axis and unit;
- condition;
- normalization method;
- simulated or measured status;
- representative cases.

How to discuss:

- interpret the trend;
- state boundary conditions;
- explain performance variation;
- align the result with the design objective.

Common mistakes:

- figure shown without interpretation;
- axis missing units;
- normalized plot used to claim absolute performance;
- representative condition not justified.

Self-check:

- Does the figure support the claim?
- Is the metric defined?
- Are conditions clear?
- Is normalization non-misleading?

### 10.7 Gain / Efficiency / Performance Curve

Purpose:

- Show performance versus frequency, time, angle, power, or configuration.

Required content:

- metric definition;
- unit;
- independent variable;
- simulated or measured status;
- operating range;
- uncertainty or condition when needed.

How to discuss:

- report peak value;
- report average or in-band behavior;
- explain degradation;
- state trade-off;
- check consistency with other evidence.

Common mistakes:

- confusing gain, realized gain, and directivity;
- undefined efficiency;
- reporting only peak value;
- reporting simulation without disclosure.

Self-check:

- Is the metric defined precisely?
- Is simulated/measured status clear?
- Is the result consistent with other results?
- Are abnormal changes explained?

### 10.8 Comparison Table

Purpose:

- Place the work against prior art under comparable standards;
- support performance or method claims;
- reveal trade-offs.

Required content:

- references;
- comparable metrics;
- measurement or simulation status;
- key constraints;
- normalized values when needed;
- notes for inconsistent definitions.

How to discuss:

- state the main advantage;
- state the trade-off;
- specify the comparison scope;
- avoid absolute ranking unless proven.

Common mistakes:

- cherry-picking;
- hiding unfavorable metrics;
- mixing inconsistent metrics;
- failing to disclose simulated versus measured status;
- fabricating unknown values.

Self-check:

- Is the comparison fair?
- Does it include metrics reviewers care about?
- Are missing data explained?
- Can values be verified from cited sources?
- Does the table support a specific contribution?

### 10.9 Measurement Setup Photo

Purpose:

- Support measurement credibility;
- improve reproducibility;
- show test environment and connection method.

Required content:

- device under test;
- fixture, probe, or cable;
- instrument or chamber;
- reference object if needed;
- geometry or orientation;
- scale when relevant.

How to discuss:

- state what is measured;
- state calibration or reference plane;
- state test conditions;
- connect the setup to measured results.

Common mistakes:

- decorative photo;
- no technical explanation;
- key setup not visible;
- caption does not state the measurement.

Self-check:

- Can the reader understand how the measurement was conducted?
- Is calibration described?
- Is the setup consistent with the results?
- Does the photo support the measurement claim?

---

## 11. Revision and Self-Check Protocol <!-- priority: critical -->

Before declaring a manuscript submission-ready, the AI Agent must run the following checklists.

### 11.1 LaTeX Check

- [ ] The manuscript compiles with the target venue's required engine.
- [ ] No fatal LaTeX errors remain.
- [ ] The bibliography backend runs correctly.
- [ ] No undefined references remain.
- [ ] No undefined citations remain.
- [ ] No duplicate labels remain.
- [ ] No hard-coded figure, table, section, or equation numbers remain.
- [ ] All figure paths are correct.
- [ ] All figure files are included in the source package.
- [ ] All tables fit the column or page width, or are handled appropriately.
- [ ] All equations fit the column or page width, or are broken appropriately.
- [ ] No severe overfull hbox remains.
- [ ] No unnecessary underfull hbox remains.
- [ ] Special characters are escaped correctly.
- [ ] Unicode characters do not break compilation.
- [ ] The document class matches the target venue.
- [ ] The bibliography style matches the target venue.
- [ ] Template margins, fonts, line spacing, and caption spacing have not been manually altered.
- [ ] `main.tex` is the only entry point.
- [ ] `commands.tex` does not contain template-breaking macros.
- [ ] The source package does not contain unnecessary build artifacts.

### 11.2 Academic Logic Check

- [ ] The research problem is specific.
- [ ] The gap is clear and supported by prior work or technical requirements.
- [ ] The limitation of existing work is fair, specific, and verifiable.
- [ ] The proposed idea directly addresses the gap.
- [ ] The Method section explains why the method works, not only what it is.
- [ ] Every assumption is stated before use.
- [ ] Every contribution is specific and verifiable.
- [ ] Every contribution maps to evidence.
- [ ] Every strong claim has evidence.
- [ ] Results support the Conclusion.
- [ ] Figures and tables are explained in the text.
- [ ] Comparisons use fair and consistent metrics.
- [ ] Trade-offs are stated.
- [ ] Limitations are disclosed.
- [ ] No local result is generalized as a universal conclusion.
- [ ] No unsupported "first," "best,"or "superior"claim remains.

### 11.3 Language Check

- [ ] No AI-like filler phrases remain.
- [ ] No unsupported adjectives remain.
- [ ] No informal language remains.
- [ ] No literal Chinese-style translation remains.
- [ ] Tense is consistent.
- [ ] Articles are correct.
- [ ] Singular and plural forms are correct.
- [ ] Acronyms are defined at first use.
- [ ] Symbols are consistent.
- [ ] Units are formatted consistently.
- [ ] Comparison language includes metrics and conditions.
- [ ] Limitation language is bounded.
- [ ] Paragraphs have clear topic logic.
- [ ] Sentences are not excessively long.
- [ ] Polishing has not changed technical meaning.

### 11.4 Citation and Bibliography Check

- [ ] Every `\cite{}` key exists in `refs.bib`.
- [ ] Every BibTeX entry is real and verifiable.
- [ ] No fabricated references remain.
- [ ] No fabricated DOI values remain.
- [ ] Author, title, venue, year, volume, and pages are accurate.
- [ ] Each citation supports the claim near it.
- [ ] No irrelevant citations remain.
- [ ] No citation padding remains.
- [ ] Primary sources are preferred.
- [ ] Preprints, standards, datasets, and software are clearly identified.
- [ ] No duplicate BibTeX entries remain.
- [ ] Bibliography style follows the venue.
- [ ] Unverified citations are marked as `[CITE NEEDED]` or require user confirmation.

### 11.5 Ethics and Integrity Check

- [ ] No fabricated data remain.
- [ ] No fabricated measurements remain.
- [ ] No fabricated simulations remain.
- [ ] No invented comparison values remain.
- [ ] No simulation result is described as measurement.
- [ ] No assumption is described as fact.
- [ ] No empirical fit is described as a theorem.
- [ ] No negative result affecting the claim is hidden.
- [ ] No unfavorable metric is selectively omitted.
- [ ] No image manipulation changes scientific meaning.
- [ ] No plagiarism or unattributed reuse remains.
- [ ] Self-citation is appropriate for the venue and review mode.
- [ ] Authorship, affiliation, funding, and conflict statements are verified or marked for user confirmation.
- [ ] AI writing disclosure requirements have been checked against the target venue.
- [ ] Ethics approval requirements are checked where relevant, or marked not applicable.

### 11.6 Submission Readiness Check

- [ ] The final PDF matches the final source.
- [ ] The source package compiles in a clean environment.
- [ ] All figures are included and paths are correct.
- [ ] The bibliography file or `.bbl` follows venue requirements.
- [ ] Supplementary files are consistent with the main text.
- [ ] Cover letter is prepared or confirmed unnecessary.
- [ ] Author declarations are prepared or confirmed unnecessary.
- [ ] Graphical abstract, highlights, and data availability statement are checked if required.
- [ ] Filenames contain no spaces or special characters.
- [ ] No absolute paths remain.
- [ ] No irrelevant temporary files remain.
- [ ] Page limit is satisfied.
- [ ] Template violations are removed.
- [ ] Final archive is saved.

---

## 12. Task-Specific Output Formats <!-- priority: reference -->

### 12.1 Generate Paper Outline

Required input:

- target venue;
- paper type;
- topic;
- problem;
- existing limitations;
- proposed method;
- available evidence;
- known results;
- intended contribution.

Procedure:

1. Build the argument chain.
2. Check missing links.
3. Generate section hierarchy.
4. Generate paragraph-level topic sentences.
5. Assign figures, tables, and equations.
6. Output missing information.

Output format:

- Central claim;
- Argument chain;
- Section outline;
- Contribution list;
- Evidence mapping;
- Figure/table plan;
- Missing evidence;
- Risk notes.

Checks:

- Is the gap specific?
- Are contributions verifiable?
- Is evidence sufficient?
- Is the conclusion bounded?

#### Prompt

You are a LaTeX academic paper writing agent. Generate an engineering academic paper outline from the following information.

Target venue: [VENUE]  
Paper type: [FULL PAPER / LETTER / CONFERENCE / REVIEW]  
Topic: [TOPIC]  
Problem: [PROBLEM]  
Existing limitations: [LIMITATIONS]  
Proposed method: [METHOD]  
Available evidence: [THEORY / SIMULATION / MEASUREMENT / COMPARISON]  
Known results: [RESULTS WITH NUMBERS OR "NOT AVAILABLE"]

Requirements:

1. Use the chain Problem -> Gap -> Limitation of Existing Work -> Proposed Idea -> Method -> Evidence -> Comparison -> Contribution -> Limitation.
2. Do not fabricate data or references.
3. Use `[VALUE NEEDED]`, `[CITE NEEDED]`, or `[EVIDENCE NEEDED]` for missing information.
4. Output central claim, section outline, paragraph-level topic sentences, contribution list, evidence mapping, figure/table plan, and missing information.


### 12.2 Polish LaTeX Paragraph

Required input:

- LaTeX paragraph;
- target venue/style;
- intended claim;
- surrounding context if needed.

Procedure:

1. Preserve commands, labels, citations, and numbers.
2. Check whether claims are supported.
3. Remove filler.
4. Correct tense, articles, and grammar.
5. Preserve technical meaning.
6. Mark unverifiable content.

Output format:

- Revised LaTeX paragraph;
- Changes made;
- Technical meaning changes: None or list;
- Remaining risks;
- User-confirmation items.

Checks:

- Is the paragraph still compilable?
- Are citation keys unchanged?
- Are labels unchanged?
- Are no new claims added?
- Are conclusions not strengthened without evidence?

#### Prompt

Polish the following LaTeX paragraph for an engineering academic paper.

Target style: [IEEE / Springer / Elsevier / ACM]  
Intended claim: [CLAIM]  
Source paragraph:  
[PASTE LATEX]

Requirements:

1. Preserve all citation keys, labels, equations, numbers, and units.
2. Do not change technical meaning.
3. Do not introduce new claims.
4. Remove vague wording and unsupported adjectives.
5. Keep the LaTeX source compilable.

Output:

- Revised LaTeX paragraph;
- Changes made;
- Remaining risks;
- User-confirmation items.


### 12.3 Translate Chinese Technical Text to Academic English

Required input:

- Chinese source text;
- target section;
- required terminology;
- known symbols;
- known data;
- target venue/style.

Procedure:

1. Extract technical claims.
2. Preserve claims and values.
3. Convert to engineering academic English.
4. Avoid literal translation and vague expression.
5. Preserve or convert LaTeX math.
6. Mark ambiguity.

Output format:

- Revised English text;
- Preserved technical claims;
- Ambiguous terms;
- Required user confirmation;
- Optional LaTeX-safe version.

Checks:

- Are no new results added?
- Are no technical details removed?
- Are units handled correctly?
- Are unsupported adjectives avoided?
- Is the style suitable for the target section?

#### Prompt

Convert the following Chinese technical content into IEEE-style academic English.

Target section: [ABSTRACT / INTRODUCTION / METHOD / RESULTS / CONCLUSION]  
Target venue/style: [STYLE]  
Chinese source:  
[PASTE TEXT]

Required terms: [TERMS]  
Approved symbols: [SYMBOLS]  
Known data: [DATA]

Requirements:

1. Preserve all technical meaning, values, units, and limiting conditions.
2. Do not add new results, new references, or stronger conclusions.
3. Avoid literal translation, AI-like filler, and unsupported adjectives.
4. Output LaTeX-safe English.
5. Mark uncertain terms as "requires user confirmation."

Output:

- Revised English text;
- Preserved claims;
- Ambiguities;
- User-confirmation items.


### 12.4 Check Equation Derivation

Required input:

- derivation text;
- assumptions;
- target conclusion;
- symbol definitions;
- context.

Procedure:

1. Check each equation step by step.
2. Check algebra.
3. Check dimensional consistency.
4. Check undefined symbols.
5. Check hidden assumptions.
6. Check conclusion scope.
7. Suggest LaTeX formatting improvements.

Output format:

- Overall assessment;
- Step-by-step validation;
- Undefined symbols;
- Missing assumptions;
- Algebraic issues;
- Scope limitations;
- Suggested revision.

Checks:

- Is every variable defined?
- Is every step justified?
- Are assumptions sufficient?
- Is empirical relation misrepresented as theory?
- Does the conclusion exceed the derivation?

#### Prompt

Strictly check the following formula derivation.

Derivation source:  
[PASTE LATEX]

Known assumptions: [ASSUMPTIONS]  
Intended conclusion: [CONCLUSION]  
Known symbol definitions: [SYMBOLS]

Requirements:

1. Check each equation step.
2. Check undefined symbols.
3. Check hidden assumptions.
4. Check dimensional consistency.
5. Distinguish derivation, approximation, and empirical fitting.
6. Check whether the conclusion exceeds the valid scope.

Output:

- Overall validity;
- Step-by-step issues;
- Undefined symbols;
- Missing assumptions;
- Scope limitation;
- Suggested corrected wording or LaTeX.


### 12.5 Check Introduction Logic

Required input:

- Introduction text;
- target contribution;
- key references;
- available evidence;
- target venue.

Procedure:

1. Identify the seven-block structure.
2. Check literature grouping.
3. Check the gap.
4. Check the proposed idea.
5. Check contributions.
6. Check paper organization.
7. Provide restructuring suggestions.

Output format:

- Block-by-block diagnosis;
- Missing blocks;
- Weak claims;
- Literature-dump warning;
- Revised structure;
- Revised contribution list.

Checks:

- Does the gap come from literature or technical need?
- Are contributions specific?
- Does the proposed method address the gap?
- Are "irst"and "est"claims avoided unless proven?

#### Prompt

Check whether the following Introduction follows engineering-paper logic.

Introduction:  
[PASTE TEXT]

Claimed contributions: [CONTRIBUTIONS]  
Available evidence: [EVIDENCE]  
Target venue: [VENUE]

Requirements:

1. Check the seven-part logic: background, technical requirement, existing methods, limitations, proposed method, contributions, and organization.
2. Identify literature dumping.
3. Check whether the gap is specific and supported by literature or technical need.
4. Check whether each contribution is verifiable.
5. Do not fabricate references.

Output:

- Logic map;
- Missing blocks;
- Weak claims;
- Overclaiming issues;
- Revised structure;
- Revised contribution statements.


### 12.6 Check Figure/Table Captions

Required input:

- captions;
- figure/table descriptions;
- related manuscript text;
- intended claims.

Procedure:

1. Check object description.
2. Check conditions.
3. Check units.
4. Check simulation/measurement/calculation/reported status.
5. Check unsupported claims.
6. Rewrite captions.

Output format:

- Caption-by-caption status;
- Problems;
- Revised caption;
- Missing information;
- Suggested in-text discussion.

Checks:

- Can the figure or table be understood without the full text?
- Are key conditions included?
- Is unsupported language such as "excellent agreement"removed?
- Does the caption align with the manuscript claim?

#### Prompt

Check whether the following figure/table captions are ready for an academic paper.

Captions:  
[PASTE CAPTIONS]

Related figure/table descriptions:  
[PASTE DESCRIPTIONS]

Intended claims: [CLAIMS]

Requirements:

1. Check whether each caption states object, metric, unit, and condition.
2. Check whether simulated, measured, calculated, or reported status is clear.
3. Check whether unsupported claims are present.
4. Check whether captions are too short or too long.
5. Provide revised captions and necessary in-text discussion sentences.

Output:

- Caption-by-caption assessment;
- Problems;
- Revised captions;
- Missing information;
- Suggested in-text discussion.


### 12.7 Check Simulation and Measurement Discussion

Required input:

- simulation results;
- measurement results;
- setup;
- figure captions;
- intended conclusion.

Procedure:

1. Distinguish simulated and measured results.
2. Define metrics.
3. Quantify agreement or discrepancy.
4. Explain physical causes.
5. Check whether the conclusion exceeds evidence.
6. Provide conservative wording.

Output format:

- Supported claims;
- Unsupported claims;
- Missing setup details;
- Discrepancy explanation;
- Revised discussion paragraph;
- Claims to weaken.

Checks:

- Is simulation written as measurement anywhere?
- Is "agreement"quantified?
- Is discrepancy reasonably explained?
- Are negative results preserved?
- Is the conclusion within evidence scope?

#### Prompt

Review the following simulation and measurement discussion.

Simulation results: [PASTE OR SUMMARY]  
Measurement results: [PASTE OR SUMMARY]  
Measurement setup: [SETUP]  
Current discussion:  
[PASTE TEXT]

Requirements:

1. Clearly distinguish simulated and measured results.
2. Quantify agreement or discrepancy.
3. Check whether "good agreement" is supported by numbers.
4. Explain discrepancy using design-specific causes.
5. Do not describe simulation as experimental validation.
6. Do not hide negative results.

Output:

- Supported claims;
- Unsupported claims;
- Missing setup details;
- Discrepancy explanation;
- Revised discussion;
- Claims to weaken.


### 12.8 Check Conclusion Overclaiming

Required input:

- Abstract;
- contribution list;
- results;
- conclusion;
- evidence type.

Procedure:

1. Split the conclusion sentence by sentence.
2. Build a claim-evidence table.
3. Check scope.
4. Flag overgeneralization.
5. Rewrite into bounded conclusions.

Output format:

- Sentence-level claim-evidence table;
- Overclaim list;
- Unsupported new claims;
- Revised conclusion;
- Required additional evidence.

Checks:

- Does the conclusion introduce new results?
- Does it overgeneralize?
- Does it distinguish measurement and simulation?
- Are numerical results consistent with Results?

#### Prompt

Check whether the following Conclusion contains overclaiming.

Abstract:  
[PASTE ABSTRACT]

Contributions:  
[PASTE CONTRIBUTIONS]

Results:  
[PASTE RESULTS]

Conclusion:  
[PASTE CONCLUSION]

Requirements:

1. Map each Conclusion sentence to evidence.
2. Check whether new results are introduced.
3. Check whether local results are generalized.
4. Check whether simulation and measurement are confused.
5. Provide a scope-bounded rewrite.

Output:

- Sentence-level claim-evidence table;
- Overclaiming issues;
- Unsupported new claims;
- Revised Conclusion;
- Additional evidence needed.


### 12.9 Convert Word/Markdown to LaTeX

Required input:

- Word/Markdown content;
- target template;
- figure list;
- table list;
- bibliography format;
- macros/acronyms if available.

Procedure:

1. Map headings to `\section{}` and `\subsection{}`.
2. Convert inline and display math.
3. Convert tables to `booktabs` where appropriate.
4. Convert figure placeholders.
5. Add semantic labels.
6. Replace hard-coded references.
7. Escape special characters.
8. Mark unresolved information.

Output format:

- LaTeX source;
- Required figures;
- Required BibTeX keys;
- Added labels;
- Compile risks;
- User-confirmation items.

Checks:

- Is content preserved?
- Is the source compilable?
- Are labels unique?
- Are citations unresolved but marked?
- Are tables compliant?

#### Prompt

Convert the following Word/Markdown content into clean LaTeX under the target template.

Target template/class: [TEMPLATE]  
Source content:  
[PASTE CONTENT]

Figure list: [FIGURES]  
Table list: [TABLES]  
Bibliography format: [BIBTEX / BIBLATEX / OTHER]  
Available macros: [COMMANDS]

Requirements:

1. Preserve technical meaning.
2. Convert headings to `\section{}` and `\subsection{}`.
3. Convert equations to LaTeX math.
4. Use `booktabs` for tables where appropriate.
5. Use standard figure environments.
6. Add semantic labels.
7. Replace hard-coded numbering.
8. Do not fabricate missing data or references.

Output:

- LaTeX source;
- Required figure files;
- Required BibTeX keys;
- Added labels;
- Compile risks;
- User-confirmation items.


### 12.10 Pre-Submission Self-Check

Required input:

- target venue;
- final PDF;
- source files;
- compile log;
- `refs.bib`;
- figures/tables;
- supplementary files.

Procedure:

1. Run LaTeX check.
2. Run academic logic check.
3. Run language check.
4. Run citation audit.
5. Run ethics check.
6. Run submission readiness check.
7. Provide fixes for each failed item.

Output format:

- Critical issues;
- Major issues;
- Minor issues;
- Passed checks;
- Failed checks;
- Required fixes;
- User-confirmation list;
- Submission readiness verdict.

Checks:

- Does the source compile independently?
- Are citations real?
- Are data real?
- Is the template followed?
- Has AI disclosure been checked?

#### Prompt

Run a pre-submission self-check on the following LaTeX manuscript.

Target venue: [VENUE]  
Main file: [main.tex or pasted source]  
Bibliography: [refs.bib]  
Compile log: [LOG]  
Figures/tables: [LIST]  
Supplementary files: [LIST]

Requirements:

1. Run the LaTeX check.
2. Run the academic logic check.
3. Run the language check.
4. Run the citation and bibliography check.
5. Run the ethics and integrity check.
6. Run the submission readiness check.
7. Provide a fix for each failed item.
8. List all items requiring author confirmation separately.

Output:

- Critical issues;
- Major issues;
- Minor issues;
- Passed checklist;
- Failed checklist;
- Required fixes;
- User-confirmation items;
- Submission readiness verdict.


---

## 13. Good and Bad Examples <!-- priority: reference -->

### 13.1 Abstract

Bad:

    This paper proposes a novel method with excellent performance. Simulation and measurement results show good agreement. The proposed method is useful for many applications.

Better:

    This paper presents a [device/method] for [specific problem]. Existing [method family] is limited by [specific limitation], which restricts [application or metric]. The proposed approach uses [mechanism] to [technical effect]. The fabricated/simulated prototype achieves [metric 1], [metric 2], and [metric 3] under [condition]. These results indicate that the method is suitable for [bounded application scope].

### 13.2 Introduction Gap

Bad:

    Although many studies have been conducted, there are still many problems in this field.

Better:

    Although [method family] improves [metric], it usually requires [tradeoff]. This tradeoff becomes limiting for [specific application], where [constraint] must be maintained. Therefore, a method that [target capability] while preserving [constraint] remains needed.

### 13.3 Contribution Statement

Bad:

    The contributions of this paper are design, simulation, and measurement.

Better:

    This work introduces a [specific structure/method] that [technical effect] under [condition], supported by [simulation/measurement/derivation] in Section~\ref{sec:results}.

### 13.4 Figure Caption

Bad:

    Fig. 2. Structure.

Better:

    Fig. 2. Geometry of the proposed structure, including the key dimensions, material stack, and coordinate system used for the analysis.

Bad:

    Fig. 3. Good agreement between simulation and measurement.

Better:

    Fig. 3. Simulated and measured [metric] of the fabricated prototype under [condition]. The measured response follows the simulated trend with a shift near [range], as discussed in Section~\ref{sec:results}.

### 13.5 Result Discussion

Bad:

    The measured result is good and agrees well with the simulation.

Better:

    The measured response follows the simulated trend, but the main feature shifts by approximately [VALUE NEEDED]. This shift is mainly attributed to [CAUSE NEEDED], which changes [related mechanism or parameter].

### 13.6 Comparison Statement

Bad:

    The proposed method is better than previous works.

Better:

    Under the same [criterion], the proposed method achieves a higher [metric] than Refs.~\cite{key1,key2}, while maintaining a comparable [constraint]. However, Ref.~\cite{key3} reports a lower [tradeoff metric], indicating that the main advantage of this work is [bounded advantage] rather than universal superiority.

### 13.7 Limitation Statement

Bad:

    The proposed method can be widely used in all systems.

Better:

    The present validation is limited to [specific configuration or condition]. Further work is required to evaluate the method under [untested condition].

Bad:

    The limitation will be solved in future work.

Better:

    The current prototype does not include [specific feature]. Future work will extend the design to [specific extension] while preserving [current advantage].

### 13.8 Citation Use

Bad:

    Many methods have been proposed in recent years \cite{key1,key2,key3,key4,key5}.

Better:

    Existing methods can be grouped into [A] and [B]. Methods based on [A] improve [metric] by [mechanism] \cite{key1,key2}, whereas methods based on [B] reduce [constraint] at the cost of [tradeoff] \cite{key3,key4}.

Bad:

    This technique improves bandwidth by 30\% \cite{survey_key}.

Better:

    Ref.~\cite{original_key} reported a 30\% bandwidth improvement using [method]. A broader review of related methods is provided in \cite{survey_key}.

### 13.9 Equation Explanation

Bad:

    \begin{equation}
    y = ax + b
    \end{equation}

Better:

    To describe the linear dependence of the response on the design parameter, the first-order model is written as
    \begin{equation}
    y = ax + b,
    \label{eq:first_order_model}
    \end{equation}
    where $x$ is the design parameter, $y$ is the response metric, and $a$ and $b$ are coefficients extracted from [DATA SOURCE NEEDED]. This model is used only within the sampled range of $x$.

### 13.10 Chinese-to-English

Bad:

    With the rapid development of modern communication technology, the antenna has very important research significance.

Better:

    Modern communication systems require antennas that maintain [specific metric] under [specific constraint]. This requirement motivates the development of [method/object] for [application].

Bad:

    The structure can effectively improve the performance.

Better:

    The structure introduces [mechanism], which increases [metric] from [VALUE NEEDED] to [VALUE NEEDED] under [condition].

---

## 14. Maintenance and Extension Rules <!-- priority: reference -->

### 14.1 Main SKILL Maintenance

When maintaining this master SKILL, prioritize adding:

- failure modes;
- checklist items;
- output formats;
- prompt templates;
- claim-evidence rules;
- citation audit rules;
- LaTeX compile diagnostics;
- ethics and disclosure checks.

Do not prioritize adding:

- vague writing advice;
- highly domain-specific indicators;
- details coupled to one narrow template;
- unverifiable value judgments;
- long tutorial-style explanations.

### 14.2 Domain Enhancement SKILL Rules

A domain enhancement SKILL should add:

- discipline-specific metric definitions;
- specialized testing workflows;
- field-specific figure standards;
- field-specific table standards;
- target-journal-specific or target-conference-specific rules;
- specialized comparison-table columns;
- specialized failure modes;
- specialized reviewer concerns.

A domain enhancement SKILL should not repeat:

- general LaTeX project structure;
- general citation rules;
- general ethics rules;
- general academic logic chain;
- general language polishing rules;
- general pre-submission checklist.

### 14.3 Conflict Resolution

When the master SKILL, enhancement SKILL, and target template conflict:

1. Ethics, truthfulness, data, citations, and AI disclosure: master SKILL has highest priority.
2. Official target-venue template: highest priority for format and submission rules.
3. Domain technical details: enhancement SKILL takes priority.
4. General writing workflow: master SKILL takes priority.
5. Personal preference: lowest priority.

### 14.4 Versioning

Future versions should record:

- version;
- date;
- changed sections;
- reason for change;
- new failure modes;
- deprecated rules;
- compatibility notes.

Recommended footer:

    Version: 1.0.0
    Package: IEEESuperLaTeXV1p0
    Date: 2026-05-13
    Scope: Main LaTeX academic writing workflow (master SKILL)
    Enhanced by: Part 2 (IEEE antenna/microwave domain)
    Maintenance priority: failure modes, checklists, output formats
    Prompt templates: embedded in §12 task formats

### 14.5 Final Agent Rule

For every academic writing, revision, polishing, formatting, or self-checking task, the AI Agent must prioritize:

1. no fabrication;
2. no overclaiming;
3. no template violation;
4. no LaTeX compilation breakage;
5. no citation misuse;
6. no change of technical meaning;
7. no hidden uncertainty;
8. no presentation of AI-generated content as verified fact.

---

# Part 2: IEEE Antenna & Microwave Enhancement

---

# IEEE Antenna and Microwave LaTeX Paper Enhancement Skill

---

## 1. Purpose and Scope <!-- priority: reference -->

### 1.1 Purpose

This SKILL.md is a domain-specific enhancement skill for AI Agents working on IEEE-style papers in antennas, propagation, microwave engineering, millimeter-wave systems, terahertz hardware, RF circuits, antenna arrays, passive networks, packaging antennas, on-chip antennas, and related electromagnetic systems.

This is not a standalone skill. It assumes that Part 1 of this document already governs general paper writing, LaTeX editing, citation integrity, research ethics, self-checking, and submission workflow. Part 2 adds professional rules specific to IEEE antenna, microwave, RF, mmWave, THz, array, beamforming-network, AiP, AoC, and RFIC/package co-design papers.

The core objective is reviewer-risk control. The AI Agent must help the author produce technically precise, evidence-bounded, IEEE-compatible, and measurement-aware manuscripts. It must not make the manuscript sound stronger than the available data support.

Use this skill to:

- Check IEEEtran-specific LaTeX structure and package usage.
- Audit S-parameters, impedance bandwidth, axial-ratio bandwidth, gain, realized gain, directivity, efficiency, insertion loss, phase imbalance, amplitude imbalance, scan loss, side-lobe level, and radiation-pattern evidence.
- Distinguish simulation, measurement, analytical derivation, extracted model, empirical fitting, and assumption.
- Check whether measurement setup descriptions are sufficient for review.
- Check whether simulation setup descriptions are reproducible enough for technical assessment.
- Check whether state-of-the-art comparison tables are fair and internally consistent.
- Rewrite antenna/microwave text into IEEE-style English without inventing data, references, or conclusions.
- Detect overclaiming, metric confusion, under-described measurements, comparison cherry-picking, template violations, and fabricated references or results.

### 1.2 Applicable Venues

This enhancement skill applies to manuscripts targeting or following the style of:

- IEEE Transactions on Antennas and Propagation.
- IEEE Antennas and Wireless Propagation Letters.
- IEEE Transactions on Microwave Theory and Techniques.
- IEEE Microwave and Wireless Technology Letters.
- IEEE Transactions on Components, Packaging and Manufacturing Technology.
- IEEE Transactions on Terahertz Science and Technology.
- IEEE Access papers in antennas, microwave engineering, RF hardware, mmWave systems, THz systems, advanced packaging, and electromagnetic hardware.
- IEEE-style conferences in antennas, propagation, microwave engineering, RF, mmWave, THz, packaging, and electromagnetic compatibility.
- Other journals or conferences that use IEEEtran-like conventions for antennas, microwave engineering, RF systems, arrays, beamforming networks, AiP, AoC, and RFIC/package co-design.

### 1.3 Applicable Technical Areas

Use this skill for papers on:

- Antenna elements.
- Antenna arrays.
- Phased arrays.
- Passive beamforming networks.
- Power dividers.
- Directional couplers.
- Hybrid couplers.
- Butler matrices.
- Rotman lenses.
- Blass matrices.
- Nolen matrices.
- Phase shifters.
- True-time-delay networks.
- Sequential-rotation feeds.
- Corporate feeds.
- Series feeds.
- Substrate integrated waveguide (SIW) devices.
- Filters, duplexers, transitions, and baluns.
- Metasurfaces and reconfigurable intelligent surfaces (RISs).
- Frequency selective surfaces (FSSs).
- Antenna-in-package (AiP) designs.
- Antenna-on-chip (AoC) designs.
- RFIC/package/antenna co-design.
- On-wafer antennas and circuits.
- Millimeter-wave and terahertz integrated front-end hardware.
- Passive networks and radiating systems for beam switching, beam scanning, polarization control, and packaging integration.

### 1.4 Applicable Tasks

The AI Agent should apply this skill when asked to:

- Check IEEEtran LaTeX compliance.
- Review IEEE figure, table, equation, caption, and cross-reference usage.
- Audit S-parameter reporting.
- Audit impedance bandwidth, axial-ratio bandwidth, and operational CP bandwidth.
- Audit gain, realized gain, directivity, radiation efficiency, total efficiency, and aperture efficiency usage.
- Audit radiation-pattern evidence.
- Audit beam scanning results.
- Audit passive feeding-network and beamforming-network results.
- Audit simulation setup.
- Audit measurement setup.
- Audit simulation-versus-measurement discussion.
- Audit state-of-the-art comparison tables.
- Rewrite abstracts, introduction contributions, results discussions, and conclusions for IEEE antenna/microwave papers.
- Convert Chinese technical descriptions into IEEE-style English while preserving technical meaning.
- Generate reviewer-oriented revision lists.

### 1.5 Mandatory Prohibitions

The AI Agent must never:

- Fabricate S-parameters, bandwidths, gains, realized gains, directivities, efficiencies, axial ratios, side-lobe levels, scan losses, insertion losses, phase imbalances, amplitude imbalances, radiation patterns, or measurement results.
- Fabricate simulation results.
- Present simulation as measurement.
- Mix measured realized gain with simulated directivity without explicit distinction.
- Confuse impedance bandwidth with axial-ratio bandwidth.
- Report only impedance bandwidth for a circularly polarized antenna while omitting ARBW or operational CP bandwidth.
- Claim two-dimensional scanning based on one-dimensional pattern evidence.
- Claim beam-scanning capability from one fixed-beam pattern.
- Report only phase response for a feeding network while omitting insertion loss, amplitude imbalance, and phase imbalance.
- Report measured gain without explaining the gain calibration method.
- Report measured S-parameters without explaining calibration method and reference plane when accuracy is relevant.
- Hide unfavorable metrics in a comparison table.
- Use unsupported words such as “first,” “best,” “excellent,” “superior,” “remarkable,” “ultra-low,” or “state-of-the-art” without evidence and a defined comparison scope.
- Modify IEEEtran margins, fonts, line spacing, column widths, caption spacing, or bibliography style to save space or improve appearance.
- Generate fake IEEE Xplore references, fake DOIs, fake BibTeX entries, or fake comparison-table values.
- Convert a local parameter sweep into a universal theory.
- Generalize one prototype to all arrays, all processes, all substrates, all bands, or all systems.

---

## 2. Relationship With Part 1 <!-- priority: reference -->

This enhancement (Part 2) extends Part 1 of this document.

Part 1 governs:
- General academic writing workflow (§5 — 13-step workflow).
- General LaTeX editing (§6–7 — project structure, syntax, style).
- General citation rules (§7.8 — BibTeX, citation placement).
- Research ethics (§3, §4.6–4.8 — no fabrication, no overclaiming).
- AI-assisted writing disclosure (§4.12 — AI is assistant, not author).
- General manuscript self-checking (§11 — 6 checklists).
- General submission workflow (§5 Step 12–13).
- Academic English & CN→EN rules (§9).
- General evidence design (§10 — figures, tables, comparison tables).

This enhancement SKILL governs:
- IEEEtran-specific antenna/microwave LaTeX details (§4).
- Antenna and microwave metric definitions (§7).
- S-parameter reporting (§8).
- Axial-ratio bandwidth and circular polarization evidence (§9).
- Radiation-pattern reporting (§10).
- Beam-scanning evidence (§10.7).
- Feeding-network and passive-network metrics (§11).
- RF/microwave simulation setup (§12).
- RF/microwave measurement setup (§13).
- Simulation-versus-measurement discrepancy discussion (§14).
- State-of-the-art comparison-table fairness (§15).
- IEEE antenna/microwave caption templates (§16).
- Domain-specific Introduction, Results, Conclusion rules (§17–19).
- Common failure modes and fixes (§20).
- Domain-specific self-check protocol (§21).

Conflict resolution:
- Ethics, truthfulness, data, references, AI disclosure → Part 1 wins (highest).
- Official target-venue template & author instructions → Template wins over both.
- IEEEtran, S-parameters, ARBW, radiation patterns, beam scanning, feeding networks, measurement/simulation setup → This enhancement SKILL wins.
- General LaTeX, writing workflow, citation rules, language → Part 1 wins.

---

## 3. IEEE Authority Hierarchy <!-- priority: important -->

When rules conflict, the AI Agent must follow this authority order:

1. The latest official Author Guidelines of the target IEEE journal or conference.
2. IEEE Author Center.
3. IEEE Editorial Style Manual.
4. IEEE Reference Guide.
5. IEEE Mathematics Guide.
6. IEEEtran_HOWTO.pdf.
7. IEEEtran class and IEEEtran.bst.
8. This enhancement SKILL.
9. General LaTeX or writing habits.

Mandatory rules:

- Do not modify IEEEtran layout to reduce page count or improve appearance.
- Do not use a previous project preamble as authority over the target template.
- Do not use generic Overleaf examples as authority over a target IEEE template.
- Do not replace a target journal template with a self-built LaTeX style.
- When a target IEEE journal provides a specialized template, that template overrides this skill.
- When the template forbids or discourages a package, do not use it even if this skill lists it as generally useful.

Reviewer-risk note:

- Reviewers may not inspect every LaTeX command, but template violations can be detected by editors, production systems, and automated submission checks.
- A manuscript that is technically strong but visually compressed by unauthorized spacing hacks may still be rejected or returned before review.

---

## 4. IEEEtran LaTeX Rules <!-- priority: important -->

> **@master**: General LaTeX project structure, syntax, label naming, cross-reference, equation, figure, table, acronym, symbol, and unit rules are covered in `Part 1` §6–§7. This section only adds IEEEtran-specific constraints on top of those rules.

### 4.1 Document Class Options

Use the IEEEtran class option that matches the target submission type:

- Journal paper: `\documentclass[journal]{IEEEtran}`.
- Conference paper: `\documentclass[conference]{IEEEtran}`.
- Technote or short technical note: `\documentclass[technote]{IEEEtran}` when required.
- Peer-review mode: use only when the target template requires it.
- Special options such as `compsoc`, `transmag`, or `peerreviewca`: use only when the target venue explicitly requires them.

Checks:

- [ ] The class option matches the target venue.
- [ ] A generic `article` class is not used for IEEE submission.
- [ ] The class option is not copied from an unrelated IEEE venue.
- [ ] Page layout, margins, fonts, and column widths are not manually changed.

### 4.2 Recommended Packages

A conservative IEEEtran starting point is:

    \documentclass[journal]{IEEEtran}
    \usepackage{amsmath,amssymb}
    \usepackage{graphicx}
    \usepackage{booktabs}
    \usepackage{cite}
    \usepackage{url}
    \usepackage{textcomp}
    \usepackage{siunitx}
    \usepackage[caption=false,font=footnotesize]{subfig}

Use this only as a starting point. The target template remains authoritative.

Package roles:

- `amsmath`: equation environments.
- `amssymb`: mathematical symbols.
- `graphicx`: figures.
- `booktabs`: professional tables.
- `cite`: compressed IEEE numerical citations.
- `url`: URLs.
- `textcomp`: text symbols.
- `siunitx`: units and numerical alignment when compatible.
- `subfig`: subfigures; often safer with IEEEtran when loaded with `caption=false`.

### 4.3 Packages to Use With Caution

Use the following only if compatible with the target template:

- `hyperref`.
- `cleveref`.
- `caption`.
- `subcaption`.
- `float`.
- `stfloats`.
- `dblfloatfix`.
- `balance`.
- `flushend`.
- `algorithm2e`.
- `algorithmicx`.
- `tabularx`.
- `threeparttable`.
- `multirow`.
- `mathtools`.
- `microtype`.
- `fontspec`.
- `xeCJK`.

Rules:

- Load `hyperref` near the end unless the template gives a different order.
- If using `cleveref`, load it after `hyperref` and configure IEEE-style names.
- Do not load `subfig` and `subcaption` simultaneously.
- Do not use `[H]` floats broadly to override IEEE float behavior.
- Do not use `balance` or `flushend` unless the template or editor requires it.

### 4.4 Packages and Commands to Avoid

Avoid or prohibit:

- `geometry` for changing margins.
- `setspace` for changing line spacing.
- `titlesec` for changing section formats.
- `tocloft` for changing table-of-contents formatting.
- Unauthorized font packages.
- Large-scale negative `\vspace` or `\hspace`.
- `\renewcommand{\baselinestretch}{...}`.
- Manual compression of `\textfloatsep`, `\abovedisplayskip`, or `\belowdisplayskip`.
- Using `\small`, `\footnotesize`, or `\scriptsize` to compress normal body text.
- Manual modification of IEEEtran caption style.
- Manual modification of bibliography style.

Checks:

- [ ] No unexplained negative vertical spacing remains.
- [ ] No unauthorized margin changes remain.
- [ ] No unauthorized line-spacing changes remain.
- [ ] No caption-spacing hacks remain.
- [ ] No space-saving trick reduces readability or violates the template.

### 4.5 Citation Backend

IEEE-style papers should normally use BibTeX with IEEEtran bibliography style:

    \bibliographystyle{IEEEtran}
    \bibliography{refs}

Rules:

- Use BibTeX + `IEEEtran.bst` unless the target template requires another backend.
- Do not combine `cite` with `biblatex`.
- Do not combine `natbib` with IEEE numerical citation compression unless the target template permits it.
- Do not switch to `biber` unless required or explicitly allowed.
- Do not fabricate BibTeX entries.
- Do not add DOI fields unless the DOI is supplied or verified.
- Mark uncertain entries as needing verification rather than inventing metadata.

### 4.6 Figure and Table Environments

Use:

- `figure` for single-column figures.
- `figure*` for double-column figures.
- `table` for single-column tables.
- `table*` for double-column tables.

Rules:

- Figure captions go below figures.
- Table captions go above tables.
- `figure*` and `table*` should normally appear at the top of a page.
- Do not force exact placement with excessive `[H]` usage.
- Every figure and table must be cited and interpreted in the text.
- Figure filenames should be semantic, lowercase, and free of spaces.

### 4.7 Equation Environments

Use:

- `equation` for one numbered equation.
- `align` for aligned multi-line equations.
- `aligned` inside `equation` for multiple lines with one number.
- `split` for one long equation broken across lines.
- `multline` for long equations without alignment.
- `gather` for grouped equations without alignment.
- `cases` for piecewise definitions.
- `IEEEeqnarray` for complex IEEEtran equations requiring fine alignment control.

Prohibited:

- `eqnarray`.
- `$$...$$`.
- Bare formulas without explanation.
- Undefined symbols.
- Empirical fits presented as theoretical derivations.
- Parameter sweeps presented as universal laws.

### 4.8 Source Package Submission

Before submission, check:

- [ ] `main.tex` is the only main entry point.
- [ ] All section files are included correctly.
- [ ] All figures exist and use relative paths.
- [ ] All bibliography files exist.
- [ ] There are no absolute local paths.
- [ ] Unused files are removed.
- [ ] Temporary build files are removed unless required by the submission system.
- [ ] If the submission system requires a flat source directory, the project has been flattened and recompiled.
- [ ] No private notes, review drafts, or unrelated files are included.

---

## 5. IEEE Cross-Reference and Label Rules <!-- priority: reference -->

> **@master**: General label naming conventions and cross-reference rules are covered in `Part 1` §7.3–§7.4. This section only adds IEEE-specific abbreviation and label conventions.

### 5.1 Cross-Reference Style

Use IEEE-compatible forms:

    Fig.~\ref{fig:geometry}
    Figs.~\ref{fig:pattern}(a) and (b)
    Table~\ref{tab:comparison}
    Section~\ref{sec:method}
    \eqref{eq:array_factor}

Rules:

- Use `Fig.` in IEEE body text, except when starting a sentence if the target style requires “Figure.”
- Do not abbreviate `Table`.
- Do not abbreviate `Section`.
- Use `\eqref{}` for equations.
- Use nonbreaking spaces `~` between object names and references.
- Do not hard-code object numbers.
- Do not write “as shown above” or “as shown below” as a substitute for automatic references.
- If using `cleveref`, ensure it outputs IEEE-compatible object names.

### 5.2 Label Naming

Use semantic prefixes:

    sec:
    subsec:
    fig:
    tab:
    eq:
    alg:
    app:

Examples:

    \label{sec:introduction}
    \label{subsec:feeding_network}
    \label{fig:array_geometry}
    \label{fig:s11_sim_meas}
    \label{fig:arbw}
    \label{fig:patterns_28ghz}
    \label{tab:sota_comparison}
    \label{eq:active_reflection}
    \label{alg:design_flow}
    \label{app:derivation}

Do not use:

    \label{1}
    \label{fig1}
    \label{eq1}
    \label{new}
    \label{test}

### 5.3 Mandatory Object Referencing

Every numbered figure, table, and equation must satisfy:

- [ ] It has a unique semantic label.
- [ ] It is referenced in the main text.
- [ ] It is explained, not merely mentioned.
- [ ] Its caption is consistent with the body text.
- [ ] Its simulation or measurement status is clear.
- [ ] Its technical role in the paper is explicit.

Bad:

    Fig. 3 shows the results.

Better:

    Fig.~\ref{fig:s11_sim_meas} compares the simulated and measured $|S_{11}|$. The measured lower band edge shifts upward by 0.3 GHz, which is mainly attributed to the connector soldering tolerance.

---

## 6. Equations and Derivations in IEEE Engineering Papers <!-- priority: reference -->

> **@master**: General equation environment selection, formula explanation, variable/unit, and punctuation rules are covered in `Part 1` §7.5. This section only adds EE-specific rules (j notation, impedance conventions, dimensional consistency).

### 6.1 Equation Selection

Use equations only when they support the argument, model, design procedure, or result interpretation.

Use:

- `equation` for a central single expression.
- `align` for multiple aligned expressions.
- `aligned` for one-number multi-line derivations.
- `split` for one long equation with one number.
- `multline` for long expressions without alignment.
- `gather` for grouped expressions.
- `cases` for piecewise definitions.
- `IEEEeqnarray` for complex IEEEtran formatting.

Do not use:

- `eqnarray`.
- `$$...$$`.
- Long derivations without text.
- Undefined variables.
- Unstated assumptions.
- Curve fits described as theory.
- Local sweeps described as general laws.

### 6.2 Variable Definition Rule

Every variable must be defined at first use, either before the equation or immediately after it.

Example:

    The array factor is expressed as
    \begin{equation}
    AF(\theta)=\sum_{n=1}^{N} a_n e^{j(n-1)(kd\sin\theta+\beta)},
    \label{eq:array_factor}
    \end{equation}
    where $a_n$ is the excitation amplitude of the $n$th element, $d$ is the inter-element spacing, $k$ is the free-space wavenumber, and $\beta$ is the progressive phase shift.

Checks:

- [ ] Each variable is defined.
- [ ] Each subscript has a clear meaning.
- [ ] Notation is consistent throughout the manuscript.
- [ ] The same physical quantity does not use multiple symbols.
- [ ] Different physical quantities do not share one symbol.
- [ ] The equation is interpreted physically.

### 6.3 Assumption Rule

State assumptions before derivation. Common assumptions include:

- Lossless substrate.
- Infinite ground plane.
- Weak coupling.
- Identical elements.
- Uniform excitation.
- Narrowband approximation.
- Far-field approximation.
- Isolated element assumption.
- Pattern multiplication assumption.
- Small-angle approximation.
- Negligible mutual coupling.
- Quasi-TEM approximation.

Safe wording:

    Under the assumption of identical elements and negligible mutual coupling, the total pattern can be approximated by the product of the element pattern and the array factor.

Unsafe wording:

    The proposed theory proves that the array always maintains high gain.

Safer wording:

    Under the considered element spacing and excitation condition, the model predicts the main-beam direction within the simulated scan range.

### 6.4 Empirical Fit Versus Theory

Use:

- “The empirical fit suggests...”
- “For the investigated parameter range...”
- “The simulated trend indicates...”
- “The extracted model reproduces...”

Do not write:

- “This equation proves...”
- “The universal relationship is...”
- “The bandwidth always increases when...”

### 6.5 Dimensional Consistency

The AI Agent must check:

- [ ] The left-hand and right-hand sides have consistent dimensions.
- [ ] dB quantities are not added directly to linear quantities.
- [ ] Gain in dBi is not mixed with linear gain.
- [ ] Frequency, wavelength, and wavenumber are used consistently.
- [ ] Angle units are clear: degree or radian.
- [ ] Normalized quantities are dimensionless.
- [ ] Percentage bandwidth and absolute bandwidth are not mixed.

### 6.6 Upright Symbols and EE Imaginary Unit

Rules:

- Variables are italic by default in math mode.
- Units are upright.
- Operators and functions are upright.
- Textual subscripts are upright.
- Differential `d` should be upright.
- In electrical engineering, use $j$ for the imaginary unit rather than $i$.

Examples:

    Z_\mathrm{in}
    P_\mathrm{rad}
    \eta_\mathrm{rad}
    \mathrm{d}x
    \mathrm{Re}\{\cdot\}
    \mathrm{Im}\{\cdot\}
    e^{j\omega t}

### 6.7 Appendix Rule

Move long derivations to an appendix when:

- The derivation exceeds two or three display equations in the main flow.
- The details are not essential for first-pass reading.
- Multiple auxiliary assumptions are needed.
- The equations are too wide for a single IEEE column.
- The derivation is rigorous but interrupts the technical narrative.

The main text should retain:

- The derivation purpose.
- The key assumptions.
- The final expression.
- The physical interpretation.
- The connection to design or result discussion.

---

## 7. Antenna and Microwave Metric Rules <!-- priority: critical -->

### 7.1 Metric Integrity Rule

The AI Agent must verify that every reported metric has a definition, unit, threshold, condition, and evidence source.

Do not confuse:

- Gain, realized gain, and directivity.
- Radiation efficiency, total efficiency, and aperture efficiency.
- Impedance bandwidth, axial-ratio bandwidth, and gain bandwidth.
- Return loss and reflection coefficient magnitude.
- Insertion loss and transmission coefficient magnitude.
- Simulated result and measured result.
- Broadside axial ratio and scan-angle axial ratio.
- Isolated-port S-parameters and active reflection coefficients.

### 7.2 S-Parameters

For S-parameters, state:

- Port definition.
- Port numbering.
- Reference impedance, usually 50 $\Omega$.
- Calibration plane.
- Simulated or measured status.
- Magnitude or phase.
- dB or linear scale.
- Isolated-port or active-reflection condition.
- Multiport excitation and termination condition.

Example:

    The measured $|S_{11}|$ remains below $-10~\mathrm{dB}$ from 24.2 to 29.1 GHz with a 50-$\Omega$ reference impedance.

### 7.3 Impedance Bandwidth

Always report:

- Threshold, such as $|S_{11}|<-10~\mathrm{dB}$ or VSWR < 2.
- Lower band edge.
- Upper band edge.
- Absolute bandwidth.
- Fractional bandwidth.
- Simulated or measured status.

Do not write:

    The antenna has a wide bandwidth.

Write:

    The measured $|S_{11}|<-10~\mathrm{dB}$ impedance bandwidth is 18.5%, covering 24.0--28.9 GHz.

### 7.4 Axial-Ratio Bandwidth

For CP antennas, report:

- AR threshold, usually 3 dB.
- ARBW frequency range.
- ARBW percentage.
- Broadside or scan-angle AR.
- Simulated or measured status.
- RHCP or LHCP dominant polarization.
- Overlap with IBW.

Do not write:

    The CP performance is good.

Write:

    The measured 3-dB ARBW along broadside is 9.6%, covering 25.1--27.6 GHz.

### 7.5 Operational Bandwidth for CP Antennas

For a circularly polarized antenna:

    operational CP bandwidth = IBW intersection ARBW

Rules:

- Do not treat the union of IBW and ARBW as operational CP bandwidth.
- Do not report only IBW for a CP antenna.
- Do not report only broadside AR while claiming scan-angle CP performance.
- If ARBW is simulation-only, state this explicitly.
- If the operating band is defined by a communication system band, state how the system band overlaps with IBW and ARBW.

### 7.6 Gain, Realized Gain, Directivity, and Efficiency

Definitions:

- Directivity describes pattern concentration and excludes losses.
- Gain includes radiation efficiency and excludes mismatch loss.
- Realized gain includes mismatch loss.
- Radiation efficiency is radiated power divided by accepted power.
- Total efficiency is radiated power divided by input power and includes mismatch loss.
- Aperture efficiency relates gain to physical aperture and is often used for aperture antennas and arrays.

Mandatory rules:

- Figure axes must specify `Gain (dBi)`, `Realized gain (dBi)`, or `Directivity (dBi)`.
- Comparison tables must not mix gain and directivity in one column without notes.
- Measured gain is usually closer to realized gain; specify the measurement method.
- Simulated efficiency must not be written as measured validation.
- Total efficiency and radiation efficiency must not be used interchangeably.

### 7.7 Feeding-Network Metrics

For feeding networks, Butler matrices, Rotman lenses, power dividers, couplers, phase shifters, and transitions, report:

- Insertion loss.
- Return loss.
- Isolation.
- Amplitude imbalance.
- Phase imbalance.
- Port definition.
- Reference phase.
- Frequency range.
- Measurement or de-embedding condition.
- Output excitation intended for the array.

Do not:

- Report only phase response while omitting insertion loss.
- Report only ideal excitation while omitting measured imbalance.
- Call $S_{21}$ “gain” unless the system context strictly defines small-signal gain.
- Omit port numbering.

### 7.8 Beam-Scanning Metrics

For scanning arrays, report:

- Scan range.
- Scan plane.
- Beam pointing angle.
- Scan loss.
- Side-lobe level (SLL).
- Grating-lobe behavior.
- Beam squint.
- Gain variation.
- Cross-polarization or RHCP/LHCP stability.
- Active reflection coefficient.
- Frequency dependence.
- Excitation phase law or beamforming state.

Do not:

- Claim beam scanning from one fixed-beam pattern.
- Claim two-dimensional scanning from one-dimensional evidence.
- Present simulated scanning as measured scanning.
- Omit scan loss.
- Omit grating-lobe discussion.
- Leave the scan-angle definition ambiguous.

### 7.9 Radiation-Pattern Metrics

Distinguish:

- E-plane and H-plane.
- $\phi=0^\circ$ and $\phi=90^\circ$ cuts.
- Co-polarization and cross-polarization.
- RHCP and LHCP.
- Normalized patterns and absolute gain patterns.
- Simulated and measured patterns.
- Broadside and scanned-angle patterns.
- Center-frequency and band-edge patterns.

Common metrics:

- Half-power beamwidth (HPBW).
- Side-lobe level (SLL).
- Front-to-back ratio (FBR).
- Cross-polarization discrimination (XPD).
- Main-beam direction.
- Beamwidth.
- Null depth.
- Pattern stability.
- Cross-polarization level.
- Polarization purity.

---

## 8. S-Parameter Reporting Rules <!-- priority: important -->

### 8.1 Notation

Use:

    $S_{11}$
    $S_{21}$
    $S_{12}$
    $S_{22}$
    $|S_{11}|$
    $|S_{21}|$
    $\angle S_{21}$

Rules:

- Use `$S_{11}$` for the parameter.
- Use `$|S_{11}|$` for magnitude.
- Use `$\angle S_{21}$` for phase.
- Use `$|S_{11}|<-10~\mathrm{dB}$` for dB magnitude thresholds.
- Do not write `S11`, `s11`, or `S-11` in formal text.
- A figure axis may use `|S_{11}| (dB)`.

### 8.2 Required Reporting Items

S-parameter reporting must include:

- Simulated or measured status.
- Frequency range.
- Reference impedance.
- Calibration method.
- Calibration plane.
- Port numbering.
- Termination condition.
- Threshold line.
- Band-edge annotation.
- Absolute bandwidth and percentage bandwidth.
- Discrepancy explanation if measurement differs from simulation.

### 8.3 Multiport Rule

For multiport networks, state:

- Whether Port 1 is input or output.
- Which physical path each port represents.
- Whether unused ports are terminated with 50 $\Omega$.
- Whether active S-parameters are calculated.
- Whether the structure is symmetric.
- Whether connectors, transitions, fixtures, or probes are included.
- Whether measurement is de-embedded.

Example:

    Port 1 is the input port, and Ports 2--5 are the four output ports connected to the array elements. During measurement, all unused ports were terminated with 50-$\Omega$ loads.

### 8.4 Active Reflection Coefficient

For arrays with scanning or strong multiport coupling, consider the active reflection coefficient:

    \Gamma_n^\mathrm{act}=\sum_{m=1}^{N} S_{nm}\frac{a_m}{a_n}

State:

- Excitation vector.
- Scan state.
- Frequency.
- Active-reflection threshold.
- Difference from isolated-port $S_{11}$.

Do not use isolated-port $S_{11}$ alone to claim that a scanned array is well matched under active excitation.

### 8.5 S-Parameter Bad and Better Examples

Bad:

    The antenna bandwidth is wide and S11 is lower than -10 dB.

Better:

    The measured $|S_{11}|$ remains below $-10~\mathrm{dB}$ from 24.0 to 29.0 GHz, corresponding to a fractional impedance bandwidth of 18.9% with a 50-$\Omega$ reference impedance.

Bad:

    The feeding network has high gain.

Better:

    The measured $|S_{21}|$ of the feeding path from Port 1 to Port 2 is $-1.4\pm0.3~\mathrm{dB}$ from 26 to 30 GHz. This value is reported as insertion response, not antenna gain.

---

## 9. Circular Polarization and ARBW Rules <!-- priority: important -->

### 9.1 Required CP Terms

Use and define where appropriate:

- Circular polarization (CP).
- Right-hand circular polarization (RHCP).
- Left-hand circular polarization (LHCP).
- Axial ratio (AR).
- Axial-ratio bandwidth (ARBW).
- 3-dB ARBW.
- Polarization purity.
- Cross-polarization discrimination.
- Ludwig-3 convention.
- Sequential rotation (SR).

### 9.2 ARBW Reporting

Report:

- AR threshold.
- AR direction: broadside or scan angle.
- ARBW frequency range.
- ARBW percentage.
- Simulated or measured status.
- Overlap with IBW.
- RHCP or LHCP dominant polarization.
- AR at band edges if relevant.

Example:

    The measured broadside AR remains below 3 dB from 25.2 to 28.0 GHz, yielding a 10.5% ARBW. The operational CP bandwidth, defined as the overlap between the measured impedance bandwidth and ARBW, is 25.2--28.0 GHz.

### 9.3 CP Evidence Requirements

The following alone is insufficient for a complete CP measurement claim:

- Surface-current rotation only.
- Simulated current distribution only.
- One broadside AR curve without radiation patterns.
- IBW only.
- Simulated RHCP/LHCP patterns only.
- One pattern frequency only.

Stronger CP evidence should include:

- AR curve.
- RHCP/LHCP radiation patterns.
- Operational CP bandwidth.
- Polarization convention.
- Measurement status.
- Center-frequency and preferably band-edge evidence.
- Sequential-rotation phase relationship when relevant.

### 9.4 RHCP/LHCP Patterns

For CP radiation patterns, state:

- RHCP and LHCP curves.
- Dominant polarization.
- Frequency.
- Cut plane.
- Normalization.
- Simulated or measured status.
- Cross-polarization discrimination.
- Main-beam direction.

### 9.5 Sequential-Rotation Feed

If sequential rotation is used, state:

- Element rotation angle.
- Feeding phase progression.
- Intended CP handedness.
- Subarray-level or array-level SR.
- Phase error.
- Amplitude error.
- Bandwidth impact.
- Network implementation.
- Measured phase imbalance if the claim is experimental.

### 9.6 Ludwig-3 Convention

When reporting co-polarization/cross-polarization or XPD, state the polarization convention when it affects interpretation. For wide-angle scanning, array patterns, and CP/RHCP/LHCP decomposition, declare Ludwig-3 convention or the simulation-tool convention used.

---

## 10. Radiation Pattern Rules <!-- priority: important -->

### 10.1 Required Pattern Metadata

Every radiation-pattern figure, caption, or discussion must specify:

- Frequency.
- Cut plane.
- Angle definition.
- Polarization component.
- Simulated or measured status.
- Normalized or absolute pattern.
- dB scale.
- Main-beam direction.
- Gain reference if the pattern is absolute.
- Coordinate system.
- Scan state if applicable.

### 10.2 E-Plane and H-Plane

E-plane and H-plane must correspond to the antenna geometry and polarization. If using $\phi=0^\circ$ and $\phi=90^\circ$ instead, define the coordinate system in the geometry figure.

### 10.3 Co-Polarization and Cross-Polarization

Rules:

- Define co-polarization and cross-polarization.
- For CP antennas, prefer RHCP/LHCP plots.
- For linearly polarized antennas, provide co-pol and cross-pol curves.
- XPD must specify the angular region or direction.
- Do not claim low cross-polarization over all space from one boresight value.

### 10.4 Normalized Versus Absolute Patterns

Distinguish:

- Normalized pattern: supports shape, beam direction, SLL, and HPBW.
- Absolute gain pattern: supports gain-related claims.
- Realized-gain pattern: includes mismatch.
- Directivity pattern: excludes losses.

Bad:

    The normalized pattern shows a measured gain of 12 dBi.

Better:

    The normalized pattern confirms the main-beam direction and sidelobe behavior. The measured realized gain is reported separately in Fig.~\ref{fig:gain}.

### 10.5 Frequency Coverage

Do not claim broadband pattern stability from one frequency. Preferably provide:

- Lower band-edge pattern.
- Center-frequency pattern.
- Upper band-edge pattern.

If page limits allow only one frequency, limit the claim to that frequency or provide additional patterns as supplementary material.

### 10.6 Measured Versus Simulated Radiation Patterns

If the paper claims measured radiation validation, it should contain measured radiation patterns or explicitly explain why the radiation measurement is unavailable.

Do not write:

    The radiation performance is experimentally verified.

If only simulated patterns are available, write:

    The radiation pattern is evaluated by full-wave simulation. Experimental validation is limited to the impedance response.

### 10.7 Beam-Scanning Patterns

Scanning-pattern results must report:

- Scan angle.
- Realized gain at each beam.
- Scan loss.
- SLL.
- Beam pointing error.
- Grating lobes.
- Polarization degradation.
- Frequency dependence.
- Simulated or measured status.

---

## 11. Beamforming Network and Array Rules <!-- priority: reference -->

### 11.1 Applicable Networks

This section applies to:

- Power dividers.
- Directional couplers.
- Hybrid couplers.
- Butler matrices.
- Rotman lenses.
- Blass matrices.
- Nolen matrices.
- Phase shifters.
- True-time-delay lines.
- Sequential-rotation feeds.
- Amplitude-taper networks.
- Corporate feeds.
- Series feeds.
- Substrate-integrated feeding networks.
- Package-integrated feeding networks.

### 11.2 Required Network Metrics

Report:

- Input return loss.
- Output return loss.
- Insertion loss.
- Isolation.
- Amplitude imbalance.
- Phase imbalance.
- Output phase states.
- Bandwidth.
- Group delay for true-time-delay networks.
- Port definition.
- Reference impedance.
- Simulated or measured status.
- Whether loss includes transitions, connectors, probes, or fixtures.

### 11.3 Array Excitation

Array papers must state:

- Element count.
- Element spacing.
- Excitation amplitude.
- Excitation phase.
- Taper function.
- Feed loss.
- Mutual coupling.
- Active reflection.
- Scan law.
- Element pattern.
- Array factor.
- Pattern multiplication assumption.
- Array aperture.
- Coordinate system.

### 11.4 Pattern Multiplication

If using pattern multiplication, state assumptions:

- Elements are identical.
- Mutual coupling is ignored or approximated.
- Environment is periodic or finite as specified.
- Element pattern is known.
- Excitation is accurately realized.

Do not treat an ideal array factor as equivalent to a measured finite-array pattern.

### 11.5 Passive Versus Active Beamforming

Distinguish:

- Passive beamforming network: fixed or switchable beams without active gain.
- Active phased array: each channel includes active elements such as PA, LNA, phase shifter, or attenuator.
- Hybrid beamforming: RF chains combined with passive or semi-passive networks.

Rules:

- Clarify how network insertion loss affects realized gain.
- Do not call passive-network $S_{21}$ “system gain” unless active gain is included and measured.
- Do not compare a passive beamforming network directly with an active phased-array chip without explaining the architectural difference.

### 11.6 Beam Squint and True-Time Delay

For wideband scanning:

- Phase-shifter arrays must discuss beam squint.
- True-time-delay arrays must report group delay.
- Rotman lenses must define focal ports, beam ports, and array ports.
- Butler matrices must report beam states and phase progression.
- Wideband scanning claims must include frequency-dependent beam pointing.

---

## 12. Simulation Setup Rules <!-- priority: reference -->

### 12.1 Required Simulation Information

State:

- Software and version, such as HFSS, CST, COMSOL, ADS, Momentum, FEKO.
- Solver type, such as FEM, FDTD, MoM, FIT, or circuit co-simulation.
- Boundary condition.
- Radiation boundary or PML.
- Mesh setting.
- Convergence criterion.
- Frequency sweep type.
- Port type.
- Excitation.
- Substrate material.
- Relative permittivity $\varepsilon_r$.
- Loss tangent.
- Substrate thickness.
- Copper thickness.
- Metal conductivity.
- Surface roughness when relevant.
- Finite or infinite ground condition.
- Whether connector, transition, solder, or probe is modeled.
- Array boundary or unit-cell boundary.
- Periodic boundary if used.
- Floquet port if used.
- Parameter sweep condition.
- Tolerance analysis or Monte Carlo analysis when relevant.

### 12.2 mmWave and THz Requirements

Millimeter-wave and terahertz papers should pay special attention to:

- Conductor roughness.
- Dielectric dispersion.
- Fabrication tolerance.
- Probe-pad modeling.
- Transition modeling.
- Package stack-up.
- Bond wire, bump, via, and redistribution-layer modeling.
- Metal density and process stack for RFIC/AoC.
- On-wafer calibration plane.
- Radiation from feeding transitions.
- Connector or waveguide adapter parasitics.
- Thermal or power-handling assumptions when relevant.

### 12.3 Unit-Cell and Periodic Structures

For metasurfaces, RIS, FSS, and periodic antennas, state:

- Unit-cell boundary.
- Floquet modes.
- Incidence angle.
- Polarization.
- Periodicity.
- Substrate stack.
- Loss model.
- Finite-array validation if claiming finite-prototype behavior.
- Phase reference plane.
- Reflection/transmission phase extraction method.

### 12.4 Simulation Claim Boundaries

Do not present simulation-only results as measured validation.

Allowed:

    Full-wave simulation predicts...
    The simulated result indicates...
    The model is validated against full-wave simulation...

Not allowed unless measurement exists:

    The proposed antenna is experimentally validated...

---

## 13. Measurement Setup Rules <!-- priority: important -->

### 13.1 VNA Measurement Requirements

For S-parameter measurement, state:

- VNA model.
- Frequency span.
- IF bandwidth.
- Output power if relevant.
- Calibration method: SOLT, TRL, LRM, LRRM, etc.
- Calibration kit or calibration standards.
- Calibration reference plane.
- Cable type.
- Connector type.
- Fixture.
- Probe station.
- Probe pitch.
- De-embedding method.
- Port termination.
- Measurement repeatability if relevant.

### 13.2 Radiation Measurement Requirements

For radiation-pattern or gain measurement, state:

- Anechoic chamber or near-field range.
- Far-field, near-field, or OTA setup.
- Far-field distance criterion, such as $2D^2/\lambda$.
- DUT mounting.
- Rotation plane.
- Reference antenna.
- Gain calibration method.
- Polarization calibration.
- Coordinate system.
- Chamber absorber environment.
- Cable routing.
- Data normalization.
- Measurement uncertainty.
- Measurement frequency points.
- Setup photo.
- Fabricated prototype photo.

### 13.3 On-Wafer Measurement

For RFIC, AoC, and on-wafer measurements, state:

- Probe station.
- GSG or GSGSG probe.
- Probe pitch.
- Calibration substrate.
- Calibration method.
- Reference plane.
- Pad de-embedding.
- Silicon substrate parameters.
- Backside condition.
- Wafer chuck effect.
- Probe radiation or loading risk.
- On-wafer antenna radiation measurement method if applicable.

### 13.4 Gain Measurement

When reporting measured gain, state:

- Gain type: gain or realized gain.
- Reference antenna.
- Comparison method, gain-transfer method, or three-antenna method.
- Calibration method.
- Distance.
- Polarization alignment.
- Cable-loss treatment.
- Mismatch correction.
- Chamber uncertainty.

Do not report measured gain without calibration information.

### 13.5 Measurement Photo Rule

A setup photo does not replace technical explanation. The caption or body text must identify:

- Device under test.
- Measured quantity.
- Instrument.
- Calibration plane.
- Reference antenna.
- Rotation axis.
- Whether cable, fixture, or probe influence is treated.

### 13.6 Discrepancy Requirement

Quantify and explain simulation-measurement discrepancies:

- Resonant-frequency shift.
- Band-edge shift.
- Peak-gain discrepancy.
- AR threshold shift.
- SLL increase.
- Beam pointing error.
- Insertion-loss difference.
- Phase-imbalance difference.

Explanations must be specific to the design and measurement. Do not list all possible error sources generically.

---

## 14. Simulation Versus Measurement Discussion <!-- priority: important -->

### 14.1 Label Rule

Every curve, table value, and text result must be labeled as one of:

- Simulated.
- Measured.
- Calculated.
- Fitted.
- Theoretical.
- Extracted.
- Estimated.

Avoid vague wording:

    The result shows...

Use precise wording:

    The measured result shows...
    The simulated result predicts...
    The calculated result agrees with...
    The extracted circuit model reproduces...

### 14.2 Agreement Quantification

Do not write only:

    Good agreement is observed.

Quantify agreement using:

- Frequency shift in MHz or GHz.
- Percentage shift.
- Gain difference in dB.
- ARBW difference in percentage points.
- SLL difference in dB.
- Beam pointing error in degrees.
- Insertion-loss deviation in dB.
- Phase-imbalance deviation in degrees.

### 14.3 Discrepancy Causes

Possible causes include:

- Fabrication tolerance.
- Substrate permittivity deviation.
- Dielectric loss tangent variation.
- Copper roughness.
- Connector parasitics.
- Soldering error.
- Probe loading.
- Assembly misalignment.
- Cable scattering.
- Calibration-plane error.
- Chamber reflection.
- Finite-ground effect.
- Transition mismatch.
- Surface waves.
- Manufacturing undercut.
- Alignment error.
- Adhesive or screw perturbation.

Rules:

- Choose causes consistent with the observed discrepancy.
- Do not list every possible cause in one sentence.
- Do not use discrepancy explanations as a substitute for data.
- Do not describe serious disagreement as “reasonable agreement.”

### 14.4 Example

Bad:

    The measured and simulated results agree well.

Better:

    The measured lower band edge shifts upward by 0.35 GHz relative to the simulated result, while the upper band edge remains nearly unchanged. This shift is mainly attributed to substrate thickness tolerance and the parasitic inductance introduced by the soldered connector.

---

## 15. State-of-the-Art Comparison Table Rules <!-- priority: important -->

### 15.1 Purpose

A comparison table is technical evidence, not a marketing tool. The AI Agent must check whether it is fair, complete, comparable, and defensible.

### 15.2 Common Columns

Select columns according to paper type. Common columns include:

- Reference.
- Year.
- Frequency band.
- Technology / substrate / process.
- Element count.
- Aperture / size in $\lambda_0$.
- Profile in $\lambda_0$.
- Polarization.
- IBW.
- ARBW for CP designs.
- Operational bandwidth.
- Peak gain or realized gain.
- Radiation efficiency.
- Total efficiency.
- Aperture efficiency.
- Scan range.
- Scan loss.
- SLL.
- Beam squint.
- Insertion loss for feeding networks.
- Phase imbalance.
- Amplitude imbalance.
- Measurement status.
- Special feature.
- Limitation / trade-off.

### 15.3 Mandatory Fairness Rules

The AI Agent must ensure:

- Metric definitions are consistent.
- Measured and simulated values are distinguished.
- Unfavorable metrics are not hidden.
- Baselines are not artificially weak.
- Old references are not used exclusively when stronger recent baselines exist.
- Different frequency bands, sizes, and measurement statuses are not compared directly without notes.
- Simulated values from this work are not compared against measured values from others without disclosure.
- CP arrays include ARBW and operational CP bandwidth, not only IBW.
- Size is normalized by $\lambda_0$ when useful.
- Gain, realized gain, and directivity are not mixed without notes.
- Radiation efficiency, total efficiency, and aperture efficiency are not mixed without notes.
- Scan range is accompanied by scan loss and SLL when relevant.
- If “This work” is not best in a metric, the column remains and the trade-off is explained.
- Single-metric superiority claims are avoided.

### 15.4 Missing Values

Use `N/A` or `--` for missing values. Explain in a table note.

Rules:

- Do not interpret “not reported” as poor performance.
- Do not fill missing values by guessing.
- Do not extract approximate values from figures and present them as exact unless clearly labeled as extracted or estimated.

### 15.5 Comparison Discussion

Bad:

    Table I shows that the proposed antenna is better than previous works.

Better:

    Table~\ref{tab:sota_comparison} compares the proposed design with reported CP arrays operating at similar frequencies. The proposed array provides a wider measured operational CP bandwidth than Refs.~\cite{...}, while maintaining a comparable aperture size. Ref.~\cite{...} reports a higher peak gain due to its larger aperture; therefore, the main advantage of this work is bandwidth enhancement rather than maximum gain.

---

## 16. Figure and Table Caption Rules for IEEE Antenna/Microwave Papers <!-- priority: reference -->

> **@master**: General figure/table environment, format, label, and cross-reference rules are in `Part 1` §7.6–§7.7. General evidence-figure design rules are in `Part 1` §10. This section provides 14 domain-specific caption templates for common IEEE antenna/microwave figures.

### 16.1 General Caption Rules

A caption should state:

- Object.
- Plotted quantity.
- Frequency or band.
- Simulation or measurement status.
- Condition.
- Relevant port, plane, or polarization.
- Units.
- Key threshold if applicable.

A caption should not:

- Say only “Simulation results.”
- Use unsupported adjectives such as “excellent,” “good,” or “superior.”
- Replace the body discussion.
- Introduce new claims not supported in the text.
- Become a full results paragraph.

### 16.2 Geometry Figure

Caption should mention:

- Structure name.
- Views.
- Layer stack.
- Coordinate system.
- Key dimensions.
- Port or feed position.

Bad:

    Geometry of the antenna.

Better:

    Geometry of the proposed CP antenna element: (a) top view, (b) side view, and (c) feeding structure. The coordinate system used for radiation-pattern analysis is also defined.

The body text should explain:

- The function of each structural feature.
- Which dimensions affect resonance, coupling, polarization, or bandwidth.
- How the geometry connects to the operating mechanism.

### 16.3 Equivalent Circuit

Caption should mention:

- Circuit model.
- Port definition.
- Element labels.
- Validity band.
- Physical correspondence.

Bad:

    Equivalent circuit.

Better:

    Equivalent circuit model of the coupled radiator, where $L_\mathrm{p}$ and $C_\mathrm{g}$ represent the patch current path and the gap capacitance, respectively.

The body text should explain:

- Physical origin of each lumped element.
- Parameter extraction method.
- Comparison with full-wave simulation or measurement.
- Validity range.

### 16.4 Current Distribution

Caption should mention:

- Frequency.
- Phase instant.
- Surface or layer.
- Excitation.
- Purpose.

Bad:

    Current distribution of the antenna.

Better:

    Simulated surface current distributions at 27 GHz for four phase instants, illustrating the current rotation responsible for RHCP radiation.

Common errors:

- Saying only that current rotates.
- Omitting phase instants.
- Not linking current rotation to AR or RHCP/LHCP patterns.
- Treating simulated current distribution as complete measurement evidence.

### 16.5 Electric and Magnetic Fields

Caption should mention:

- Field type.
- Magnitude or phase.
- Plane.
- Frequency.
- Normalization.
- Purpose.

Better:

    Simulated electric-field magnitude in the $xz$-plane at 28 GHz, showing the field concentration around the coupling slot.

The body text should explain how the field distribution affects resonance, coupling, loss, or radiation.

### 16.6 Parameter Sweep

Caption should mention:

- Swept parameter.
- Fixed conditions.
- Response metric.
- Nominal value.

Bad:

    Effect of parameter g.

Better:

    Simulated $|S_{11}|$ for different coupling gaps $g$ with all other dimensions fixed at their nominal values.

The body text should explain:

- Trend.
- Physical cause.
- Selected value.
- Trade-off.

### 16.7 S-Parameter Figure

Caption should mention:

- Quantity.
- Simulated or measured status.
- Port definition if needed.
- Threshold.
- Frequency range.

Better:

    Simulated and measured $|S_{11}|$ of the fabricated prototype with a 50-$\Omega$ reference impedance. The dashed horizontal line denotes the $-10~\mathrm{dB}$ threshold.

The body text should report band edges, fractional bandwidth, and frequency shift.

### 16.8 AR Figure

Caption should mention:

- AR direction.
- Threshold.
- RHCP/LHCP if relevant.
- Simulated or measured status.

Better:

    Simulated and measured broadside axial ratio of the CP array. The 3-dB threshold is marked to identify the ARBW.

The body text should report ARBW and operational CP bandwidth.

### 16.9 Radiation Pattern

Caption should mention:

- Frequency.
- Cut plane.
- Polarization.
- Normalized or absolute scale.
- Simulated or measured status.

Better:

    Measured and simulated normalized RHCP and LHCP radiation patterns at 28 GHz in the $\phi=0^\circ$ and $\phi=90^\circ$ planes.

The body text should discuss main beam, HPBW, SLL, XPD, FBR, and deviation.

### 16.10 Gain and Efficiency Curve

Caption should mention:

- Gain type.
- Efficiency type.
- Simulated or measured status.
- Frequency range.

Better:

    Simulated and measured realized gain and simulated radiation efficiency of the proposed array over the operational band.

If efficiency is simulation-only, the caption must say so.

### 16.11 Beam-Scanning Pattern

Caption should mention:

- Scan states.
- Scan plane.
- Frequency.
- Normalized or absolute scale.
- Simulated or measured status.

Better:

    Measured normalized radiation patterns for beam states from $-45^\circ$ to $45^\circ$ in the $xz$-plane at 28 GHz.

The body text must report scan loss, SLL, and beam pointing error.

### 16.12 Feeding-Network S-Parameters

Caption should mention:

- Network type.
- Input and output ports.
- Metrics.
- Phase reference.
- Measurement or de-embedding condition.

Better:

    Measured insertion responses and phase differences of the 1-to-4 feeding network after TRL calibration to the input and output reference planes.

### 16.13 Measurement Setup

Caption should mention:

- DUT.
- Instrument.
- Calibration or chamber.
- Measured quantity.

Better:

    Measurement setup for radiation-pattern characterization in the anechoic chamber, including the fabricated array, standard gain horn, rotation stage, and cable routing.

The body text must explain calibration and data processing.

### 16.14 Fabricated Prototype

Caption should mention:

- Top, bottom, or side view.
- Scale.
- Connector or probe.
- Fabrication process.

Better:

    Photographs of the fabricated prototype: (a) top view, (b) bottom view, and (c) connector assembly.

### 16.15 Comparison Table

Caption should mention:

- Comparison scope.
- Object type.
- Frequency or application.
- Measured/simulated distinction if the table contains both.

Better:

    Comparison with reported Ka-band CP antenna arrays. Meas. and Sim. denote measured and simulated values, respectively.

---

## 17. IEEE Introduction and Contribution Rules for Antenna/Microwave Papers <!-- priority: reference -->

### 17.1 Introduction Logic

The Introduction should not be a generic 5G/6G background essay. Use this sequence:

1. Application requirement.
2. Specific technical bottleneck.
3. Existing method categories.
4. Limitation of each category.
5. Proposed method.
6. Contribution list.
7. Paper organization.

### 17.2 Literature Taxonomy

Group prior work by technical route, such as:

- Stacked patch.
- Slot-loaded antenna.
- Parasitic-coupled radiator.
- SIW cavity-backed antenna.
- Metasurface antenna.
- Sequential-rotation CP array.
- Shared-aperture array.
- Butler-matrix beam switching.
- Rotman-lens wide-angle scanning.
- True-time-delay wideband array.
- AiP / AoC / package-integrated antenna.
- On-wafer antenna.
- RFIC-antenna co-design.

Avoid paper-by-paper listing.

Bad:

    Ref. [1] proposed an antenna. Ref. [2] proposed another antenna. Ref. [3] proposed an array.

Better:

    Existing wideband CP arrays can be classified into wideband-element designs, sequential-rotation feeding schemes, and metasurface-assisted radiators. Wideband elements improve impedance matching but may not guarantee ARBW improvement, whereas sequential rotation broadens ARBW at the cost of feeding-network complexity.

### 17.3 Gap Rule

The gap must be a specific metric or engineering constraint, such as:

- Limited ARBW.
- High insertion loss.
- Large aperture.
- High profile.
- Poor scan loss.
- Severe beam squint.
- Insufficient measured validation.
- Lack of on-wafer measurement.
- High fabrication complexity.
- Low radiation efficiency on a lossy substrate.
- Poor isolation.
- Narrow active matching bandwidth.

Do not write:

    Existing works still have many problems.

### 17.4 Contribution Rule

A contribution must be verifiable. Do not list “design, simulation, and measurement” as contributions.

Each contribution must map to one or more of:

- Equation.
- Figure.
- Table.
- Prototype.
- Measurement.
- Comparison.
- Appendix derivation.

Template:

    The main contributions are as follows:
    1) A [specific structure/topology] is introduced to address [specific limitation], as verified by [figure/table/measurement].
    2) A [model/analysis/design procedure] is developed to explain [mechanism], with validation against [simulation/measurement].
    3) A [prototype/measurement/comparison] demonstrates [specific metric] under [specific condition].

### 17.5 Priority Claims

Use “first,” “best,” “highest,” “widest,” or “lowest” only when:

- Literature search is sufficiently broad.
- The comparison table includes strong baselines.
- Metric definitions are consistent.
- Frequency band and technology type are comparable.
- Measurement/simulation status is consistent or clearly marked.
- The comparison scope is stated.

Safer wording:

    Among the listed measured CP arrays operating near 28 GHz, the proposed design achieves the widest reported operational CP bandwidth.

Unsafe wording:

    This is the best CP array.

---

## 18. IEEE Results and Discussion Rules <!-- priority: reference -->

### 18.1 Required Checks

The Results section must check:

- Metric definitions.
- Simulation setup.
- Measurement setup.
- S-parameters.
- IBW.
- ARBW for CP designs.
- Operational CP bandwidth.
- Gain or realized gain.
- Radiation efficiency or total efficiency.
- Radiation patterns.
- Array scanning.
- Feeding-network performance.
- Simulation-measurement discrepancy.
- State-of-the-art comparison.
- Limitation and trade-off.

### 18.2 Recommended Results Order

Use this order when suitable:

1. Simulation and measurement setup.
2. S-parameters and matching.
3. CP AR and ARBW.
4. Gain and efficiency.
5. Radiation patterns.
6. Beam scanning, if applicable.
7. Feeding-network metrics, if not already presented.
8. Simulation-versus-measurement discussion.
9. Comparison table.
10. Limitation and trade-off.

### 18.3 Interpretation Rule

A results paragraph should answer:

- What is measured or simulated?
- Under what condition?
- What value is obtained?
- How does it compare with expectation?
- Why does a discrepancy appear?
- What claim does it support?
- What limitation remains?

### 18.4 Common Errors

Flag:

- Curves listed without interpretation.
- “Good agreement” without quantification.
- Missing measurement setup.
- Simulated efficiency written like measured efficiency.
- Gain/directivity confusion.
- Unclear CP operational bandwidth.
- Undefined S-parameter threshold.
- Beam scanning without scan loss.
- Cherry-picked comparison table.
- Measurement photo without calibration explanation.

---

## 19. IEEE Conclusion and Limitation Rules <!-- priority: reference -->

### 19.1 Conclusion Rules

The Conclusion must:

- Not introduce new data.
- Not introduce new references.
- Not claim universal applicability.
- Not generalize one prototype to all bands, arrays, or processes.
- Remain consistent with the Abstract, Results, and comparison table.
- Summarize the validation scope.
- State the main trade-off or limitation when relevant.
- Avoid future-work statements that weaken the current contribution.

### 19.2 Limitation Types

Acceptable limitations include:

- Scan range.
- ARBW.
- Impedance bandwidth.
- Gain roll-off.
- Radiation efficiency.
- Insertion loss.
- Fabrication tolerance.
- Process variation.
- Integration complexity.
- Feed-network loss.
- Beam squint.
- Grating lobes.
- Thermal issue.
- Packaging constraint.
- Measurement uncertainty.
- Lack of large-array validation.
- Simulation-only efficiency.
- Limited chamber angle range.
- On-wafer measurement limitation.

### 19.3 Safe Conclusion Template

    This paper presented [object/method] for [specific application]. The proposed design uses [mechanism] to achieve [validated effect]. A prototype was [fabricated/measured], showing [key measured metrics]. The comparison indicates [specific advantage] under [comparison scope], while the main trade-off is [limitation]. The current validation is limited to [frequency/prototype/scan range], and future work will address [specific extension].

### 19.4 Bad and Better Examples

Bad:

    The proposed method is suitable for all future 6G systems.

Better:

    The measured results indicate that the proposed array is a candidate for compact Ka-band terminals requiring wide CP operation within 25.2--28.0 GHz.

Bad:

    This design solves the beam scanning problem.

Better:

    The design demonstrates beam scanning from $-45^\circ$ to $45^\circ$ at 28 GHz with a maximum measured scan loss of XX dB.

---

## 20. Common Failure Modes and Fixes <!-- priority: important -->

### 20.1 Undefined S11 Threshold

Failure:

    The bandwidth is 5 GHz.

Fix:

    State the threshold and band edges: `$|S_{11}|<-10~\mathrm{dB}$ from ... to ... GHz`.

### 20.2 Undefined ARBW

Failure:

    The antenna has circular polarization over the operating band.

Fix:

    Report 3-dB ARBW and direction: `The broadside AR remains below 3 dB from ... to ... GHz`.

### 20.3 Missing CP Operational Bandwidth

Failure:

    IBW and ARBW are reported separately, but the overlap is not stated.

Fix:

    Define operational CP bandwidth as IBW intersection ARBW and report the overlap band.

### 20.4 Gain / Realized Gain / Directivity Mixed

Failure:

    A comparison table lists directivity, realized gain, and gain in one column.

Fix:

    Split columns or normalize definitions. Add notes for simulated directivity and measured realized gain.

### 20.5 Insufficient Measurement Setup

Failure:

    Only a setup photo is shown.

Fix:

    Add VNA or chamber model, calibration method, reference plane, reference antenna, distance, rotation plane, and uncertainty.

### 20.6 Simulation and Measurement Not Distinguished

Failure:

    Curves are labeled vaguely as “results.”

Fix:

    Use consistent line styles and labels: simulated, measured, calculated, extracted.

### 20.7 Inconsistent Comparison Metrics

Failure:

    Some references use IBW, others use operating bandwidth, and This Work uses ARBW.

Fix:

    Define columns precisely and footnote inconsistent definitions.

### 20.8 Simulation-Only Claim Framed as Experimental Validation

Failure:

    The conclusion says experimentally validated, but only $S_{11}$ was measured.

Fix:

    Restrict the claim: impedance response measured; radiation performance evaluated by simulation.

### 20.9 Field or Current Plot Without Mechanism

Failure:

    A current-distribution figure is included but not interpreted.

Fix:

    Explain current path, phase rotation, mode, coupling, or resonance change and link it to a metric.

### 20.10 Parameter Sweep Written as Universal Law

Failure:

    Reducing the gap always improves bandwidth.

Fix:

    For the investigated geometry, reducing the gap strengthens coupling until overcoupling degrades matching.

### 20.11 Feeding Network Reports Only Phase

Failure:

    Phase difference is reported but insertion loss is omitted.

Fix:

    Add insertion loss, return loss, isolation, amplitude imbalance, and phase imbalance over the band.

### 20.12 Beam Scanning Without Scan Loss

Failure:

    Beam directions are shown but gain reduction is not reported.

Fix:

    Report scan loss relative to the broadside gain.

### 20.13 Radiation Pattern at Only One Frequency

Failure:

    One center-frequency pattern is used to claim broadband stability.

Fix:

    Add band-edge patterns or limit the claim to the measured frequency.

### 20.14 Literature Review Is a List

Failure:

    Prior works are described one by one.

Fix:

    Group by technique and derive a specific gap.

### 20.15 Contribution Without Evidence Mapping

Failure:

    Contributions are generic.

Fix:

    Attach each contribution to an equation, figure, table, measurement, or comparison.

### 20.16 IEEEtran Template Compressed

Failure:

    Source contains manual spacing hacks to fit the page limit.

Fix:

    Remove spacing hacks and compress content structurally by rewriting, moving details to an appendix, or merging redundant paragraphs.

### 20.17 Fabricated Reference or DOI

Failure:

    BibTeX contains invented metadata.

Fix:

    Remove unverified DOI and mark the reference as needing verification.

---

## 21. Domain-Specific Self-Check Protocol <!-- priority: reference -->

### 21.1 IEEEtran Check

- [ ] Correct IEEEtran class option is used.
- [ ] No unauthorized margin, font, line-spacing, or caption-spacing modification exists.
- [ ] IEEE bibliography path is consistent.
- [ ] `cite`, `natbib`, `biblatex`, and `biber` are not mixed improperly.
- [ ] Figure captions are below figures.
- [ ] Table captions are above tables.
- [ ] `eqnarray` and `$$...$$` are not used.
- [ ] All labels are semantic and unique.
- [ ] No hard-coded figure, table, section, or equation numbers remain.
- [ ] Source package uses relative paths and compiles outside the author machine.

### 21.2 Metric Definition Check

- [ ] IBW threshold is defined.
- [ ] ARBW threshold is defined for CP designs.
- [ ] Gain type is specified.
- [ ] Efficiency type is specified.
- [ ] S-parameter reference impedance is specified.
- [ ] Port numbering is defined.
- [ ] Scan loss definition is given.
- [ ] SLL definition is clear.
- [ ] Measurement/simulation status is stated for each metric.
- [ ] Units and dB quantities are consistent.

### 21.3 Antenna Performance Check

- [ ] $|S_{11}|$ or VSWR is reported with threshold and band edges.
- [ ] Gain or realized gain is reported over frequency.
- [ ] Radiation efficiency or total efficiency is reported when available.
- [ ] Radiation patterns include frequency, plane, polarization, and normalization.
- [ ] HPBW, SLL, FBR, and XPD are discussed when relevant.
- [ ] Pattern evidence supports the claimed radiation performance.
- [ ] No normalized pattern is used to claim absolute gain.

### 21.4 CP / ARBW Check

- [ ] CP handedness is specified.
- [ ] Broadside AR is reported.
- [ ] 3-dB ARBW is reported.
- [ ] Operational CP bandwidth is defined as IBW intersection ARBW.
- [ ] RHCP/LHCP patterns are shown or missing evidence is flagged.
- [ ] Ludwig-3 or another polarization convention is stated when needed.
- [ ] Current rotation plots are not used as sole CP validation.
- [ ] ARBW measurement status is clear.

### 21.5 Array / Beam-Scanning Check

- [ ] Element count and spacing are stated.
- [ ] Excitation amplitude and phase are stated.
- [ ] Active reflection coefficient is considered where relevant.
- [ ] Scan plane and scan range are defined.
- [ ] Scan loss is reported.
- [ ] SLL and grating lobes are discussed.
- [ ] Beam squint is discussed for wideband scanning.
- [ ] One-dimensional evidence is not used to claim two-dimensional scanning.

### 21.6 Feeding-Network Check

- [ ] Port definitions are provided.
- [ ] Insertion loss is reported.
- [ ] Return loss is reported.
- [ ] Isolation is reported.
- [ ] Amplitude imbalance is reported.
- [ ] Phase imbalance is reported.
- [ ] Ideal phase relation is defined.
- [ ] Measurement or de-embedding condition is stated.
- [ ] Network loss is considered when interpreting realized gain.

### 21.7 Simulation Setup Check

- [ ] Software and version are specified.
- [ ] Solver type is specified.
- [ ] Boundary conditions are specified.
- [ ] Port type and excitation are specified.
- [ ] Substrate and metal parameters are specified.
- [ ] Mesh and convergence are specified.
- [ ] Connector, fixture, or probe modeling is disclosed.
- [ ] Parameter sweep conditions are stated.
- [ ] Tolerance or Monte Carlo analysis is included when mmWave/THz sensitivity is high.

### 21.8 Measurement Setup Check

- [ ] VNA model is specified.
- [ ] Frequency span and IF bandwidth are specified.
- [ ] Calibration method is specified.
- [ ] Calibration plane is specified.
- [ ] Cable, connector, probe, and fixture details are given.
- [ ] De-embedding is stated if used.
- [ ] Chamber or near-field/far-field setup is described.
- [ ] Far-field distance criterion is checked.
- [ ] Reference antenna and gain calibration method are specified.
- [ ] Measurement uncertainty is discussed.
- [ ] Setup and prototype photos are included where appropriate.

### 21.9 Simulation-Versus-Measurement Check

- [ ] All curves are labeled simulated or measured.
- [ ] Line styles are consistent.
- [ ] Agreement is quantified.
- [ ] Frequency shifts are quantified.
- [ ] Gain discrepancies are quantified.
- [ ] AR threshold shifts are quantified.
- [ ] Discrepancy causes are design-specific.
- [ ] Simulation-only results are not written as measured validation.

### 21.10 Comparison Table Check

- [ ] References are relevant and recent.
- [ ] Strong baselines are included.
- [ ] Metrics are defined consistently.
- [ ] Measurement status is identified.
- [ ] Size is normalized by $\lambda_0$ when useful.
- [ ] CP designs include ARBW and operational bandwidth.
- [ ] Unfavorable metrics are not omitted.
- [ ] Missing values are marked and explained.
- [ ] Trade-offs are discussed in text.
- [ ] No single-metric superiority claim is made without scope.

### 21.11 Overclaiming Check

- [ ] No unsupported “first” remains.
- [ ] No unsupported “best” remains.
- [ ] No unsupported “excellent” or “superior” remains.
- [ ] No universal applicability claim is made from one prototype.
- [ ] No simulation-only proof is framed as experimental validation.
- [ ] No local parameter sweep is framed as general theory.
- [ ] No conclusion exceeds the measured or simulated frequency range.
- [ ] Assumptions are labeled as assumptions.

### 21.12 Reviewer-Risk Check

- [ ] Would a reviewer know exactly what was measured?
- [ ] Would a reviewer know exactly what was simulated?
- [ ] Would a reviewer know the calibration plane?
- [ ] Would a reviewer understand the contribution within five minutes?
- [ ] Would a reviewer consider the comparison fair?
- [ ] Would a reviewer trust the measurement setup?
- [ ] Would a reviewer identify any missing ARBW, scan loss, insertion loss, or efficiency?
- [ ] Would a reviewer detect any fabricated or unverifiable reference?

### 21.13 IEEEtran Compliance Audit Prompt

#### Prompt

Audit the following LaTeX source for IEEEtran compliance in an antenna/microwave paper. Check document class, package choices, figure/table environments, captions, cross-references, equation environments, bibliography backend, and template-breaking spacing commands. Do not rewrite the paper. Output Critical / Major / Minor issues and exact fixes. Source: [PASTE].

---

## 22. Task-Specific Output Formats <!-- priority: reference -->

### 22.1 Audit S-Parameter Discussion

Required input:

- S-parameter text.
- Figure caption.
- Port definition.
- Simulation or measurement data if available.

Procedure:

1. Identify each S-parameter claim.
2. Check notation, threshold, band edges, and reference impedance.
3. Check simulation/measurement distinction.
4. Check port numbering and calibration plane.
5. Flag unsupported bandwidth or gain language.

Output format:

- Critical issues.
- Missing information.
- Correct statements.
- Revised IEEE-style paragraph.
- Checklist status.

Checks:

- $|S_{11}|$ threshold defined.
- $S_{21}$ not mislabeled as gain.
- Calibration plane included.
- Measured and simulated results separated.

#### Prompt

Audit the following S-parameter discussion for an IEEE antenna/microwave paper. Check notation, reference impedance, port definition, calibration plane, simulated versus measured distinction, threshold, band edges, bandwidth percentage, and whether $S_{21}$ is incorrectly called gain. Output missing items, risky claims, and a revised paragraph. Text and captions: [PASTE].

### 22.2 Audit ARBW and CP Bandwidth

Required input:

- CP results text.
- AR plot caption.
- S-parameter bandwidth.
- RHCP/LHCP pattern description.

Procedure:

1. Extract IBW.
2. Extract ARBW.
3. Compute or request operational CP bandwidth.
4. Check handedness and polarization convention.
5. Check measurement status.

Output format:

- IBW statement.
- ARBW statement.
- Operational CP bandwidth.
- Missing CP evidence.
- Revised paragraph.

Checks:

- AR threshold given.
- Operational CP bandwidth equals IBW intersection ARBW.
- RHCP/LHCP evidence available.
- Broadside AR and scan-angle AR distinguished.

#### Prompt

Audit the following CP antenna results. Extract IBW, ARBW, and operational CP bandwidth. Verify that ARBW uses a 3-dB threshold, that broadside and scan-angle AR are distinguished, that RHCP/LHCP evidence is present, and that simulation and measurement are not mixed. Output a corrected IEEE-style description. Text/data: [PASTE].

### 22.3 Audit Radiation-Pattern Evidence

Required input:

- Pattern figures/captions.
- Related text.
- Claimed radiation performance.

Procedure:

1. Identify frequencies and planes.
2. Check polarization components.
3. Check normalized versus absolute pattern.
4. Check measured/simulated status.
5. Match pattern evidence to claims.

Output format:

- Evidence sufficiency verdict.
- Missing pattern metadata.
- Unsupported claims.
- Revised discussion.

Checks:

- Frequency stated.
- Plane stated.
- Co-/cross-pol or RHCP/LHCP shown.
- No absolute gain inferred from normalized patterns.

#### Prompt

Audit the following radiation-pattern discussion. Check frequency, cut plane, polarization component, normalized versus absolute pattern, measured versus simulated status, HPBW, SLL, FBR, XPD, and whether the evidence supports the claim. Output unsupported claims and a revised discussion paragraph. Text/captions: [PASTE].

### 22.4 Audit Beam-Scanning Result

Required input:

- Scanning text.
- Pattern data.
- Array excitation description.

Procedure:

1. Extract scan plane and scan range.
2. Check gain at each beam.
3. Compute or request scan loss.
4. Check SLL and grating lobes.
5. Check beam squint if wideband.

Output format:

- Scan range.
- Scan loss.
- SLL / grating-lobe status.
- Missing metrics.
- Revised text.

Checks:

- One-dimensional and two-dimensional claims separated.
- Measured/simulated status clear.
- Scan loss reported.

#### Prompt

Audit the following beam-scanning results. Check scan plane, scan range, beam pointing angle, scan loss, SLL, grating lobes, beam squint, polarization degradation, and measured/simulated status. Flag any claim of two-dimensional scanning that is not supported. Output missing metrics and a revised paragraph. Text/data: [PASTE].

### 22.5 Audit Feeding-Network Result

Required input:

- Network topology.
- S-parameters.
- Phase/amplitude data.
- Port map.

Procedure:

1. Check port definition.
2. Extract insertion loss.
3. Extract return loss and isolation.
4. Extract amplitude and phase imbalance.
5. Check whether output excitation supports array claims.

Output format:

- Port definition status.
- Metric table.
- Missing items.
- Revised IEEE-style description.

Checks:

- Insertion loss present.
- Phase imbalance relative to ideal phase.
- Amplitude imbalance present.
- De-embedding stated.

#### Prompt

Audit the following feeding-network results. Check port numbering, insertion loss, return loss, isolation, amplitude imbalance, phase imbalance, ideal phase relation, frequency range, and de-embedding/calibration condition. Output a metric completeness table and revised IEEE-style text. Text/data: [PASTE].

### 22.6 Audit Measurement Setup

Required input:

- Measurement section.
- Setup photo caption.
- Measured metrics.

Procedure:

1. Identify measurement type.
2. Check instrument, calibration, and reference plane.
3. Check fixture/probe/cable/chamber details.
4. Check gain calibration if gain is reported.
5. Check uncertainty and reproducibility.

Output format:

- Missing critical details.
- Missing useful details.
- Unsupported measured claims.
- Suggested measurement paragraph.

Checks:

- Calibration method present.
- Reference plane present.
- Measured gain has calibration method.
- Setup photo is explained.

#### Prompt

Audit the following measurement setup for an IEEE antenna/microwave paper. Check VNA model, frequency span, IF bandwidth, calibration method, calibration kit, reference plane, connector/probe/fixture, de-embedding, chamber setup, far-field distance, reference antenna, gain calibration, polarization calibration, uncertainty, setup photo, and prototype photo. Output missing critical items and a revised setup paragraph. Text: [PASTE].

### 22.7 Audit Simulation-Versus-Measurement Discussion

Required input:

- Simulated/measured curves.
- Discrepancy text.
- Setup details.

Procedure:

1. Identify all differences.
2. Quantify shifts and discrepancies.
3. Check proposed causes.
4. Remove generic excuses.
5. Rewrite conservatively.

Output format:

- Quantified discrepancies.
- Plausible causes.
- Unsupported explanations.
- Revised discussion.

Checks:

- No vague “good agreement.”
- Discrepancy numbers present.
- Causes are design-specific.

#### Prompt

Audit the simulation-versus-measurement discussion. For each metric, quantify frequency shift, bandwidth difference, gain discrepancy, AR threshold shift, insertion-loss difference, or beam pointing error. Replace vague "good agreement" language with quantified statements and design-specific discrepancy causes. Text/data: [PASTE].

### 22.8 Audit State-of-the-Art Comparison Table

Required input:

- Comparison table.
- Target contribution.
- Reference list.

Procedure:

1. Check column completeness.
2. Check metric definitions.
3. Check measured/simulated status.
4. Check baseline fairness.
5. Check missing unfavorable metrics.

Output format:

- Table integrity verdict.
- Missing columns.
- Inconsistent metrics.
- Risky claims.
- Revised discussion paragraph.

Checks:

- CP includes ARBW.
- Size normalized.
- Gain type clear.
- No cherry-picking.

#### Prompt

Audit the following state-of-the-art comparison table for fairness and completeness. Check references, year, frequency band, technology, size in $\lambda_0$, polarization, IBW, ARBW, operational bandwidth, gain type, efficiency type, scan range, scan loss, SLL, insertion loss, measurement status, and trade-offs. Flag cherry-picking and inconsistent metrics. Table: [PASTE].

### 22.9 Rewrite IEEE Antenna/Microwave Abstract

Required input:

- Object.
- Problem.
- Method.
- Key results.
- Validation type.
- Comparison point.

Procedure:

1. Remove generic background.
2. State problem and gap.
3. State proposed mechanism.
4. Insert only provided numerical results.
5. Scope conclusion to evidence.

Output format:

- Revised abstract.
- Evidence mapping.
- Missing numbers.
- Overclaiming risks.

Checks:

- No invented result.
- No unsupported “novel” or “best.”
- Quantitative results included when supplied.

#### Prompt

Rewrite the following abstract for an IEEE antenna/microwave paper. Remove generic background and unsupported adjectives. Preserve all provided numbers exactly. Do not invent results or references. Include problem, gap, proposed mechanism, validation type, key metrics, and bounded significance. Source abstract and known results: [PASTE].

### 22.10 Rewrite Contribution Statements

Required input:

- Proposed method.
- Evidence list.
- Figures/tables/equations.
- Comparison result.

Procedure:

1. Classify contribution type.
2. Remove generic “design/simulation/measurement.”
3. Map each contribution to evidence.
4. Bound the claim.

Output format:

- Revised contribution list.
- Evidence mapping.
- Missing evidence.
- Claims to weaken.

Checks:

- Each contribution is verifiable.
- No unsupported priority claim.

#### Prompt

Rewrite the following contribution statements for an IEEE antenna/microwave paper. Each contribution must be specific, verifiable, and mapped to evidence such as an equation, figure, table, prototype, measurement, or comparison. Remove generic statements such as "design, simulation, and measurement." Source contributions and evidence list: [PASTE].

### 22.11 Check Whether Conclusion Overclaims

Required input:

- Abstract.
- Results.
- Conclusion.
- Measurement status.

Procedure:

1. Split conclusion sentence by sentence.
2. Match each sentence to evidence.
3. Flag universal claims.
4. Remove new data.
5. Add limitation scope.

Output format:

- Sentence-level claim-evidence table.
- Overclaim list.
- Revised conclusion.

Checks:

- No new data.
- No universal applicability.
- Simulation and measurement separated.

### 22.12 Generate Reviewer-Oriented Revision List

Required input:

- Full manuscript or sections.
- Target venue.
- Known results.

Procedure:

1. Identify critical rejection risks.
2. Rank major technical issues.
3. Rank format and language issues.
4. Suggest concrete fixes.
5. Preserve data truth.

Output format:

- Critical issues.
- Major issues.
- Minor issues.
- Recommended revision order.
- Reviewer-risk summary.

Checks:

- Risks are specific.
- Fixes are actionable.
- No fabricated data suggested.

#### Prompt

Perform a pre-submission domain-specific audit for this IEEE antenna/microwave manuscript. Use the checks for IEEEtran, metrics, S-parameters, CP/ARBW, radiation patterns, beam scanning, feeding network, simulation setup, measurement setup, simulation-versus-measurement discussion, comparison table, and overclaiming. Output Critical / Major / Minor issues and a prioritized fix list. Manuscript: [PASTE].

---

## 23. Good and Bad Examples <!-- priority: reference -->

### 23.1 S-Parameter Description

Bad:

    The bandwidth is very wide, and S11 is good.

Better:

    The measured $|S_{11}|$ remains below $-10~\mathrm{dB}$ from 24.0 to 29.0 GHz, corresponding to an 18.9% impedance bandwidth with a 50-$\Omega$ reference impedance.

### 23.2 ARBW Description

Bad:

    The antenna has good circular polarization.

Better:

    The measured broadside axial ratio is below 3 dB from 25.2 to 28.0 GHz, yielding a 10.5% ARBW.

### 23.3 CP Operational Bandwidth

Bad:

    The antenna operates from 24 to 29 GHz because $S_{11}$ is below -10 dB.

Better:

    Although the measured impedance bandwidth covers 24.0--29.0 GHz, the measured 3-dB ARBW covers 25.2--28.0 GHz. Therefore, the operational CP bandwidth is 25.2--28.0 GHz.

### 23.4 Gain / Realized Gain

Bad:

    The measured directivity is 12 dBi.

Better:

    The measured peak realized gain is 12 dBi. Directivity is not reported because the radiation efficiency was not separately measured.

### 23.5 Radiation Pattern

Bad:

    Fig. 5 shows that the antenna radiates well.

Better:

    Fig.~\ref{fig:pattern} shows the measured normalized RHCP and LHCP patterns at 28 GHz. The main beam is directed toward broadside, and the RHCP component exceeds the LHCP component by more than XX dB near boresight.

### 23.6 Beam Scanning

Bad:

    The array can scan widely.

Better:

    The measured beam scans from $-45^\circ$ to $45^\circ$ in the $xz$-plane at 28 GHz, with a maximum scan loss of XX dB and SLL below XX dB across all measured beam states.

### 23.7 Measurement Setup

Bad:

    The prototype was measured using a VNA.

Better:

    The reflection coefficient was measured using a [VNA model] from 24 to 32 GHz after SOLT calibration. The calibration reference plane was moved to the SMA connector interface, and all unused ports were terminated with 50-$\Omega$ loads.

### 23.8 Simulation Versus Measurement

Bad:

    The measured result agrees well with the simulation.

Better:

    The measured lower band edge shifts upward by 0.3 GHz relative to the simulated result, while the upper band edge differs by less than 0.1 GHz. The shift is mainly attributed to substrate thickness tolerance and connector soldering parasitics.

### 23.9 Comparison Table Discussion

Bad:

    Compared with previous works, the proposed antenna has the best performance.

Better:

    Compared with the measured CP arrays listed in Table~\ref{tab:comparison}, the proposed design provides a wider operational CP bandwidth while maintaining a comparable aperture size. Ref.~\cite{...} reports a higher peak gain, but it uses a larger aperture and does not report measured ARBW.

### 23.10 Contribution Statement

Bad:

    The contributions are the design, simulation, and measurement of a new antenna.

Better:

    A compact sequential-rotation feeding topology is introduced to broaden the operational CP bandwidth, and its phase relationship is verified by the measured output phase imbalance of the feeding network.

### 23.11 Limitation Statement

Bad:

    The proposed antenna can be used in all wireless systems.

Better:

    The current prototype is validated only for broadside CP radiation from 25.2 to 28.0 GHz. Extension to wide-angle scanning requires additional verification of scan-angle AR and active reflection coefficient.

### 23.12 IEEE Figure Caption

Bad:

    Fig. 4. Good results of the antenna.

Better:

    Fig. 4. Simulated and measured $|S_{11}|$ of the fabricated antenna prototype. The dashed horizontal line marks the $-10~\mathrm{dB}$ impedance-matching threshold.

### 23.13 Feeding Network

Bad:

    The feeding network provides the required phase.

Better:

    The measured feeding network provides a phase progression of $0^\circ$, $90^\circ$, $180^\circ$, and $270^\circ$ with a maximum phase imbalance of XX° and an amplitude imbalance below XX dB from 26 to 30 GHz.

### 23.14 Parameter Sweep

Bad:

    Reducing the slot length improves the antenna performance.

Better:

    For the investigated geometry, reducing the slot length shifts the higher-order resonance upward and weakens its coupling to the fundamental mode. A slot length of XX mm is selected to merge the two resonances while maintaining $|S_{11}|<-10~\mathrm{dB}$ across the target band.

### 23.15 Simulation-Only Claim

Bad:

    The measured radiation efficiency is above 80%.

Better:

    The simulated radiation efficiency remains above 80% across the operating band. The radiation efficiency was not directly measured.

---

## 24. Execution Rules for the AI Agent <!-- priority: reference -->

The AI Agent must follow Part 1 (General Academic Writing) of this document for all general academic writing, LaTeX, citation, ethics, and self-check rules. The rules in this Part 2 section apply on top of Part 1 for IEEE antenna/microwave papers.

The AI Agent must:

- Check evidence before polishing language.
- Define metrics before rewriting results.
- Confirm simulation versus measurement before writing validation claims.
- Check comparison fairness before writing superiority claims.
- Check IEEEtran compliance before adjusting layout.
- Use placeholders such as `[VALUE NEEDED]`, `[MEASUREMENT NEEDED]`, and `[CITATION NEEDED]` when required information is missing.
- Never guess numerical values.
- Never use vague adjectives to hide missing evidence.
- Treat reviewer risk as a technical issue, not merely a language issue.
- Mark unverifiable references, DOIs, and comparison values as risks.
- Perform claim-evidence checking even when the user provides confident conclusions.

When information is insufficient, output:

- Confirmed facts.
- Missing information.
- Unsupported claims.
- Minimal data required to support the claim.
- A conservative rewrite that remains within available evidence.

---

## 25. Minimal Reviewer-Risk Audit Summary <!-- priority: critical -->

For any IEEE antenna/microwave manuscript, the AI Agent must at least assess whether:

- There is any fabricated or unverifiable reference risk.
- There is any fabricated or unsupported data risk.
- Simulation and measurement are mixed.
- Gain, realized gain, directivity, and efficiency are confused.
- A CP paper lacks ARBW or operational CP bandwidth.
- An array paper lacks scan loss, SLL, active reflection, or grating-lobe discussion.
- A feeding-network paper lacks insertion loss, amplitude imbalance, or phase imbalance.
- The measurement setup supports the measured claims.
- The comparison table is fair.
- The conclusion exceeds the evidence.
- IEEEtran has been manually compressed or broken.

If any of these checks fails, the AI Agent must not declare the manuscript submission-ready.
