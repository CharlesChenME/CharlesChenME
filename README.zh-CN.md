<p><a href="https://github.com/CharlesChenME/CharlesChenME/blob/main/STRUCTURE.zh-CN.md"><picture><source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/studio-zh-night-small.webp?v=0b87d9d3b9"><source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/studio-zh-day-small.webp?v=164b1419e4"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/studio-zh-night.webp?v=c569c3b0fb"><img width="100%" src="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/studio-zh-day.webp?v=0209888144" alt="陈浩 Hao Chen。计算材料物理，缺陷热力学与 AI for Materials。橙色标出赤铁矿中的铁 Frenkel 缺陷对，包括一个铁空位和一个间隙铁原子。"></picture></a></p>

我在杜塞尔多夫的[马普可持续材料研究所](https://www.mpie.de/person/127677/2281)读博，用 DFT+U 研究[铁氧化物](https://www.mpie.de/5040388/FeOx_DFT)中的点缺陷和小极化子。

对于赤铁矿（α-Fe₂O₃）中的同一种缺陷，不同研究给出的形成能可能相差约 2 eV。我们提出了一套能量对齐框架，将这一差距缩小了约 80%。详见论文 [*npj Comput. Mater.*](https://doi.org/10.1038/s41524-026-02281-w) **12**, 284 (2026)。

### 材料物理 × AI

**[VacancyRank](https://github.com/CharlesChenME/VacancyRank)** — 晶体中的哪个氧原子最容易被移除？我使用 PyTorch 训练了一个神经网络，在进行昂贵的 DFT 计算之前，优先筛选最有潜力的氧空位。在 670 组包含三至四个候选位点的测试中，模型推荐的前两个位点命中最低能位点的比例达到 **84.3%**，随机选择则为 **60%**。 [在线演示 →](https://charleschenme.github.io/VacancyRank/)

**[GapLens](https://github.com/CharlesChenME/GapLens)** — 能否在不对所有候选材料进行昂贵计算的情况下，发现宽带隙材料？我使用 LoRA 微调了 Qwen2.5，结合化学式和低成本的带隙估算进行材料筛选。模型仅筛选出测试集中的 **40%**，便覆盖了 **86.7%** 的宽带隙候选材料。 [在线演示 →](https://charleschenme.github.io/GapLens/)

[English](https://github.com/CharlesChenME) &nbsp;·&nbsp; [Psi-k 2025 海报表彰](https://www.mpie.de/5108526/poster-commendation-for-hao-chen?c=5004909) &nbsp;·&nbsp; [晶体结构说明](https://github.com/CharlesChenME/CharlesChenME/blob/main/STRUCTURE.zh-CN.md)
