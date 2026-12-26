# kineforge-portfolio (public portfolio)

> **New release, December 2026.** KineForge 2.1 is out: models and live demos are on [Hugging Face](https://huggingface.co/KineforgeLab), the code is in [kineforge](https://github.com/illiaovcharenko1/kineforge). This repository is the archive of our first report from May 2026.

**Live site:** https://illiaovcharenko1.github.io/kineforge-portfolio-/  
**Repo:** https://github.com/illiaovcharenko1/kineforge-portfolio-  
**Live demo:** https://huggingface.co/spaces/KineforgeLab/kineforge-walker (click the floor, the robot walks there)

Safe public subset — **no weights, no roots_db, no topology JSON**.

## Contents

- `demo/` — Gradio public inference mock
- `paper/` — Tech report PDF (generate locally)
- `figures/` — SVG plots from Nebius experiments
- `LICENSE`: Apache-2.0, only for the demo code, texts and figures in this repository

## Setup

```bash
pip install -r demo/requirements.txt
export PYTHONPATH=src   # only if using private submodule
python demo/gradio_app.py
```

## Build paper PDF

```bash
cd research_paper_resources/paper
# install MacTeX or use Overleaf with main.tex + appendix.tex + references.bib
pdflatex main.tex && bibtex main && pdflatex main.tex && pdflatex main.tex
cp main.pdf ../../public_kineforge/docs/kineforge_tech_report_v1.0.pdf
```

## License

Apache-2.0 here covers this archive and nothing else. It gives no rights to KineForge models, weights, interactive demos or any later release.

KineForge 2.1 has its own terms, the [KineForge Open Weights License 1.0](https://github.com/illiaovcharenko1/kineforge/blob/main/LICENSE): free for personal projects, study and non-commercial research, a paid license for commercial use (team@brightforge.ltd).

## What stays private

- proprietary prior databases, topology graphs, private runtime package
- Full private runtime package (not shipped)
- S3 credentials (use regional endpoint `storage.us-central1.nebius.cloud`)
