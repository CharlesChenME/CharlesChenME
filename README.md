<p><a href="https://github.com/byhaochen/byhaochen/blob/main/STRUCTURE.md"><picture><source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/byhaochen/byhaochen/main/assets/studio-en-night-small.webp?v=5a10f1a68a"><source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/byhaochen/byhaochen/main/assets/studio-en-day-small.webp?v=b6a99c8141"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/byhaochen/byhaochen/main/assets/studio-en-night.webp?v=ae6979f8f7"><img width="100%" src="https://raw.githubusercontent.com/byhaochen/byhaochen/main/assets/studio-en-day.webp?v=043691f3d7" alt="Hao Chen. Computational Materials Physics. Defect thermodynamics and AI for Materials. An iron Frenkel pair in hematite, with the vacancy and interstitial highlighted in orange."></picture></a></p>

I’m a PhD researcher at [MPI-SusMat](https://www.mpie.de/person/127677/2281) in Düsseldorf. I study point defects and small polarons in [iron oxides](https://www.mpie.de/5040388/FeOx_DFT) using DFT+U.

Reported formation energies for the same defect in hematite (α-Fe₂O₃) can differ by \~2 eV. We proposed an alignment framework that reduced this discrepancy by \~80%. For details, see my paper in [*npj Comput. Mater.*](https://doi.org/10.1038/s41524-026-02281-w) **12**, 284 (2026).

### Materials Physics × AI

**[VacancyRank](https://github.com/byhaochen/VacancyRank)** — Which oxygen atom takes the least energy to remove from a crystal? I trained a neural network in PyTorch to identify promising vacancy sites before running expensive DFT calculations. Across 670 tests with three or four candidate sites, the model’s top two choices captured the lowest-energy site **84.3%** of the time, compared with **60%** for random selection. [Try the demo →](https://byhaochen.github.io/VacancyRank/)

**[GapLens](https://github.com/byhaochen/GapLens)** — Can we discover wide-bandgap materials without running expensive calculations on every candidate? I fine-tuned Qwen2.5 using LoRA to screen crystals from their chemical formulas and low-cost band gap estimates. By shortlisting just **40%** of the test set, the model captured **86.7%** of all wide-bandgap candidates. [Try the demo →](https://byhaochen.github.io/GapLens/)

[中文](https://github.com/byhaochen/byhaochen/blob/main/README.zh-CN.md) &nbsp;·&nbsp; [Psi-k 2025 Poster Award](https://www.mpie.de/5108526/poster-commendation-for-hao-chen?c=5004909 "Poster commendation at Psi-k 2025 in Lausanne")
