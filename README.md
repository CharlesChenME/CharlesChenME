<picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/hao-chen-compact.svg">
  <img src="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/hao-chen.svg" width="100%" alt="Hao Chen · Computational materials physics · Defect thermodynamics and AI for Materials. Schematic of an iron vacancy in FeO.">
</picture>

[中文简介](https://github.com/CharlesChenME/CharlesChenME/blob/main/README.zh-CN.md) &nbsp; · &nbsp; [MPI-SusMat](https://www.mpie.de/4861980/hao-chen) &nbsp; · &nbsp; [Psi-k poster commendation](https://www.mpie.de/5108526/poster-commendation-for-hao-chen?c=5004909)

**When an atom leaves a crystal, where does the charge go?**

I’m a PhD researcher at the Max Planck Institute for Sustainable Materials in Düsseldorf. I use DFT+U and thermodynamics to study how point defects and small polarons share charge in strongly correlated iron oxides.

For hematite, published defect formation energies varied by more than 2 eV. We [aligned the energy references across studies](https://doi.org/10.1038/s41524-026-02281-w) and reduced the mean discrepancy for three defect types by **about 80%**.

## Which DFT calculation should I run next?

I built two ML tools to prioritize calculations. Try them on chemical systems held out for testing.

<a href="https://charleschenme.github.io/VacancyRank/"><picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/vacancyrank-compact.svg">
  <img src="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/vacancyrank.svg" width="100%" alt="VacancyRank demo. In this ZrO₂ structure, the lowest-energy oxygen vacancy switches from site O2 at charge 0 to O1 at +2.">
</picture></a>

**VacancyRank** uses the local atomic environment and vacancy charge to rank oxygen sites. In **565 of 670 cases** with three or four sites, the neural ensemble’s first two picks included the lowest-energy site according to DFT.

**[Explore vacancy sites ↗](https://charleschenme.github.io/VacancyRank/)** &nbsp; · &nbsp; [Code](https://github.com/CharlesChenME/VacancyRank) &nbsp; · &nbsp; [Benchmark](https://charleschenme.github.io/VacancyRank/#benchmark)

<a href="https://charleschenme.github.io/GapLens/"><picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/gaplens-compact.svg">
  <img src="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/gaplens.svg" width="100%" alt="GapLens demo. Nine BiFeO₃ structures have HSE gaps from 1.56 to 3.56 eV. Five meet the 3 eV threshold.">
</picture></a>

For **GapLens**, I fine-tuned Qwen2.5-0.5B-Instruct with LoRA to screen crystals for wide band gaps. Using chemical formulas and lower-cost GGA gaps, the model shortlisted 625 of 1,562 structures. That shortlist included **608 of the 701** with HSE gaps of at least 3 eV.

**[Adjust the HSE budget ↗](https://charleschenme.github.io/GapLens/)** &nbsp; · &nbsp; [Code](https://github.com/CharlesChenME/GapLens) &nbsp; · &nbsp; [Benchmark](https://charleschenme.github.io/GapLens/#compare)

## Tools I use

**Simulation** &nbsp; DFT / DFT+U · VASP · SPHInX · CASTEP · pyiron · Slurm<br>
**Machine learning** &nbsp; Python · PyTorch · scikit-learn · Transformers · PEFT

[Hematite paper · *npj Computational Materials*](https://doi.org/10.1038/s41524-026-02281-w) &nbsp; · &nbsp; [Iron oxides at MPI-SusMat](https://www.mpie.de/5040388/FeOx_DFT) &nbsp; · &nbsp; [Figure credits](https://github.com/CharlesChenME/CharlesChenME/blob/main/FIGURES.md)
