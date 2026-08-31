# Computational Antibody Design against PD-1 (Work in Progress)

> **Status:** Planning stage — no code written yet. This README documents the intended
> approach so the repo is legible from day one. Sections will be checked off and expanded
> as the pipeline actually gets built.

## Motivation

I've been wanting a hands-on project that pulls together structure prediction, generative
protein design, and developability screening into one real computational drug-design
workflow, rather than learning each tool in isolation. PD-1/PD-L1 is a good target to
practice on: it's one of the most extensively characterized immune checkpoints, well-studied
structurally, and there's a strong reference antibody (Pembrolizumab / Keytruda, PDB
[5GGS](https://www.rcsb.org/structure/5GGS)) to design against and benchmark improvements on.

This is a self-directed portfolio project, not tied to any course, competition, or team —
just something I wanted to build to get real practice in computational antibody/drug design.

The question I'm using to guide the project:

> *Can a computationally designed antibody not just bind a target, but look like a real drug candidate?*

## Planned Scope

I'm planning to approach this in two stages of increasing difficulty:

| | Stage 1 — Redesign | Stage 2 — De novo |
|---|---|---|
| Starting point | PDB 5GGS (Keytruda + PD-1 Fab complex) | Blank canvas |
| Goal | Redesign heavy-chain CDR loops (CDR-H1/H2/H3) while preserving binding | Design a full VH/VL antibody against PD-1 from scratch |
| Key evaluation | Binding pose preservation + interface confidence | Interface confidence + binding energy, no structural reference |

Stage 1 is the near-term focus — it's more tractable since there's a reference structure to
redesign against and compare to. Stage 2 (full de novo design) is the stretch goal once
Stage 1's pipeline stages are working end to end.

## Proposed Pipeline (draft)

```
[1] Reference structure & antigen prep
        │  PDB 5GGS → clean, extract PD-1 antigen chain
        ▼
[2] CDR loop redesign (Stage 1) / de novo design (Stage 2)
        │  ProteinMPNN (fixed-backbone) or RFdiffusion (backbone generation)
        ▼
[3] Structure prediction of new complex
        │  AlphaFold-Multimer / ColabFold → complex PDB + PAE matrix
        ▼
[4] Binding & interface evaluation
        │  ipSAE (interface confidence), PRODIGY (ΔG, contacts),
        │  CDR SASA, interface pLDDT
        ▼
[5] Developability screening
        │  NetSolP (solubility) — primary filter
        │  optional: CamSol, liability motif scan (deamidation/isomerization/oxidation)
        ▼
[6] Novelty check
        │  CDR-H3 identity vs. Keytruda (Stage 1) / germline (Stage 2)
        ▼
[7] Score & compare candidates
```

Each stage above is currently just a plan — none of it is implemented yet. As stages get
built they'll move from this diagram into an actual `scripts/` or `notebooks/` folder with
working code.

## Tools I'm planning to use

| Stage | Candidate tool(s) | Notes |
|---|---|---|
| Structure prediction | ColabFold / AlphaFold-Multimer | Needed for PAE output |
| Antibody-specific folding | IgFold or ABodyBuilder2 | Possible faster alternative |
| Sequence redesign (fixed backbone) | ProteinMPNN | For Stage 1 CDR redesign |
| De novo backbone generation | RFdiffusion | For Stage 2 |
| Interface confidence | ipSAE | Computed from PAE + complex PDB |
| Binding affinity | PRODIGY | ΔG + contact counts |
| Solubility | NetSolP | Primary developability filter |
| Novelty | Custom CDR-H3 alignment script (IMGT-style numbering) | Or ANARCI-assisted |

I haven't installed or tested any of these yet — this table is a shopping list, not a
confirmed toolchain.

## Repository structure (target, not yet created)

```
/
├── README.md                  ← this file
├── data/
│   └── reference/             ← PDB 5GGS and related reference files
├── notebooks/                 ← exploratory work, one per pipeline stage
├── scripts/                   ← pipeline stages once they're stable enough to modularize
├── designs/
│   ├── stage_1/
│   └── stage_2/
└── results/                    ← metrics tables, scored designs
```

## Rough milestones

- [✔️] Set up environment (ColabFold/AlphaFold-Multimer access, ProteinMPNN, PRODIGY, NetSolP)
- [✔️ ] Get PDB 5GGS cleaned and antigen chain isolated
- [ ] Run ProteinMPNN on the heavy-chain CDR loops → generate candidate sequences (Stage 1)
- [ ] Fold candidates with ColabFold, obtain PAE
- [ ] Run ipSAE + PRODIGY + CDR SASA on first candidate batch
- [ ] Run NetSolP on Fv sequences
- [ ] Write CDR-H3 novelty comparison script
- [ ] Put together a small scoring table for Stage 1 candidates
- [ ] Revisit Stage 2 (de novo, RFdiffusion) once Stage 1 pipeline is stable

## Background reading

- Tan et al. (2017), *Structural basis of pembrolizumab recognition of PD-1*, Nature Communications
- Dauparas et al. (2022), *Robust deep learning–based protein sequence design using ProteinMPNN*, Science
- Watson et al. (2023), *De novo design of protein structure and function with RFdiffusion*, Nature
- Raybould et al. (2019), *Five computational developability guidelines for therapeutic antibody profiling*, PNAS
