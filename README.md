# IEEE Super LaTeX — Single-File SKILL for Trae

Let AI write, revise, audit, and submission-package IEEE antenna/microwave LaTeX papers. A 6645‑line single‑file SKILL designed for Trae and any editor that loads one `SKILL.md` per skill directory.

## What It Covers

**Part 1 — General academic writing:**
- 13‑step workflow (venue → argument → structure → draft → compile → self‑check)
- LaTeX syntax & style rules (document class, packages, labels, cross‑refs, equations, figures, tables)
- Citation & BibTeX integrity rules (no fabrication, primary sources, required fields)
- Research ethics & pre‑submission checklists (6 groups)
- Academic English & Chinese‑to‑English patterns (§9.8 — 7 CN→EN translation patterns)

**Part 2 — IEEE antenna / microwave domain:**
- IEEEtran‑specific LaTeX rules (class options, packages to avoid, citation backend)
- Antenna microwave metric definitions (S‑params, IBW, ARBW, gain/directivity/efficiency, CP operational BW)
- Simulation setup rules (software, solver, mesh, materials, mmWave/THz specifics)
- Measurement setup rules (VNA, chamber, calibration, on‑wafer, gain measurement)
- Simulation‑vs‑measurement discussion (discrepancy quantification, design‑specific causes)
- State‑of‑the‑art comparison table fairness rules
- 14 domain‑specific figure caption templates
- 31 common failure modes with exact fixes
- 12‑group domain self‑check protocol
- Minimal reviewer‑risk audit summary (11 critical checks)

## Installation (Trae)

```bash
# In your project:
mkdir -p .trae/skills/ieee-super-latex
cp SKILL.md .trae/skills/ieee-super-latex/
cp -r templates/ .trae/skills/ieee-super-latex/
```

Restart Trae. The skill loads automatically.

## Project Skeleton

The `templates/` directory contains a compilable IEEEtran skeleton:

```
templates/
├── main.tex          # Entry point with standard IEEEtran preamble
├── commands.tex      # Common macros
├── refs.bib          # BibTeX template with required fields
└── sections/         # 11 placeholder .tex files
```

## Trigger Examples

You can write in Chinese — the SKILL has 7 CN→EN translation patterns (§9.8):

- "帮我写一篇 28 GHz CP 天线阵列的 TAP 论文"
- "检查我的 S 参数报告是否规范"
- "审查对比表中 ARBW 是否遗漏"
- "把这段中文方法描述转成 IEEE 学术英文"

## License

MIT
