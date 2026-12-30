# Nebula turbo-qa on Colab — runbook

1. Open: https://colab.research.google.com/github/kpprakateesh/glitch-nebula-colab/blob/main/glitch_nebula_turbo_qa_colab.ipynb
   (private repo: allow GitHub access when Colab asks — one time)
2. Runtime > Change runtime type > T4 GPU
3. Run all. The first cell places skills_corpus.txt + web_corpus.txt
   (already in this repo) where the loaders find them.
4. When the last cell prints "candidate files:", download outputs.zip
   from the file panel (or run: from google.colab import files;
   files.download('/kaggle/working/outputs.zip')).

Config: 16L/d768/4-experts-top1 MoE, QA answer-format finetune,
2500 base + 4500 QA steps, batch 16, 3.5h wall-clock cap with
best-checkpoint export (designed to finish before Colab preemption).
Candidate only — nothing is promoted.
