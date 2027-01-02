<p><a href="https://github.com/byhaochen/byhaochen/blob/main/STRUCTURE.md"><picture><source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/byhaochen/byhaochen/main/assets/studio-en-night-small.webp?v=5a10f1a68a"><source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/byhaochen/byhaochen/main/assets/studio-en-day-small.webp?v=b6a99c8141"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/byhaochen/byhaochen/main/assets/studio-en-night.webp?v=ae6979f8f7"><img width="100%" src="https://raw.githubusercontent.com/byhaochen/byhaochen/main/assets/studio-en-day.webp?v=043691f3d7" alt="Hao Chen. Computational Materials Physics. Defect thermodynamics and AI for Materials. An iron Frenkel pair in hematite, with the vacancy and interstitial highlighted in orange."></picture></a></p>

I’m a PhD researcher at [MPI-SusMat](https://www.mpie.de/en) in Düsseldorf. I study point defects and small polarons in [iron oxides](https://www.mpie.de/5040388/FeOx_DFT) using DFT+U.

Reported formation energies for the same defect in hematite (α-Fe₂O₃) can differ by \~2 eV. We proposed an alignment framework that reduced this discrepancy by \~80%. For details, see my paper in [*npj Comput. Mater.*](https://doi.org/10.1038/s41524-026-02281-w) **12**, 284 (2026).

### Materials Physics × AI

**[DefectTrace](https://github.com/byhaochen/DefectTrace)** — Can we compare defect energies across papers? I use Qwen3-VL to read formation-energy plots and check the proposed charges against the slopes. In one figure the model read **−2**. The rising line had a slope of **+1.9988**, consistent with **+2**. [Align three hematite studies →](https://byhaochen.github.io/DefectTrace/)

**[DefectRank](https://github.com/byhaochen/DefectRank)** — Which defects should go to DFT first? My tool generates eight kinds of defect structures. For +2 oxygen vacancies in 191 oxides, I used a charge-aware neural network to assign 38 extra calculations. At the same budget of 229 jobs, **12 crystals** missed the DFT minimum by more than 0.1 eV, down from **32** using MACE energy margins alone. [Try the demo →](https://byhaochen.github.io/DefectRank/)

**[GapLens](https://github.com/byhaochen/GapLens)** — Can we discover wide-bandgap materials without running expensive calculations on every candidate? I fine-tuned Qwen2.5 using LoRA to screen crystals from their chemical formulas and low-cost band gap estimates. By shortlisting just **40%** of the test set, the model captured **86.7%** of all wide-bandgap candidates. [Try the demo →](https://byhaochen.github.io/GapLens/)

[中文](https://github.com/byhaochen/byhaochen/blob/main/README.zh-CN.md) &nbsp;·&nbsp; [Psi-k 2025 Poster Award](https://www.mpie.de/5108526/poster-commendation-for-hao-chen?c=5004909 "Poster commendation at Psi-k 2025 in Lausanne")
