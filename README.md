# gpcr-af3-screen
AI tool for orphan gpcrs
# GPCR-AF3-Screen

**Automated virtual screening pipeline for GPCRs using AlphaFold3 structures.**

Most G-protein coupled receptors lack experimental structures, yet they remain
the most important drug target class (~34% of FDA-approved drugs).
GPCR-AF3-Screen bridges this gap by combining AlphaFold3 predictions,
pocket detection, and molecular docking into a single reproducible pipeline.

## Features (v0.1)

- 🧬 Fetch AlphaFold3 structures from AlphaFoldDB by UniProt ID
- 🕳 Automated pocket detection with GPCR-specific filtering
- 💊 Batch docking of small-molecule libraries (SMILES input)
- 📊 HTML reports with top hits, poses, and binding affinities

## Quick start

pip install gpcr-af3-screen

gpcr-screen run \
    --uniprot P07550 \
    --ligands examples/drugbank_100.smi \
    --output results/

## Example: ADRB2 (β2-adrenergic receptor)

[Insert screenshot of HTML report]

## Roadmap

- [ ] v0.2: MD equilibration before docking
- [ ] v0.3: ML-based re-scoring
- [ ] v0.5: Web UI
- [ ] v1.0: Multi-target orphan GPCR screening

## Citation

If you use this tool in your research, please cite:
[Preprint link, when published]

## License

MIT
