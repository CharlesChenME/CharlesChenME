<p><a href="https://github.com/CharlesChenME/CharlesChenME/blob/main/STRUCTURE.zh-CN.md"><picture><source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/studio-zh-night-small.webp?v=0b87d9d3b9"><source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/studio-zh-day-small.webp?v=164b1419e4"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/studio-zh-night.webp?v=c569c3b0fb"><img width="100%" src="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/studio-zh-day.webp?v=0209888144" alt="陈浩 Hao Chen。计算材料物理，缺陷热力学与 AI for Materials。橙色标出赤铁矿中的铁 Frenkel 缺陷对，包括一个铁空位和一个间隙铁原子。"></picture></a></p>

我在杜塞尔多夫的[马普可持续材料研究所](https://www.mpie.de/person/127677/2281)读博，用 DFT+U 研究[铁氧化物](https://www.mpie.de/5040388/FeOx_DFT)中的点缺陷和小极化子。

**[发表于 npj Computational Materials（2026）](https://doi.org/10.1038/s41524-026-02281-w "Universal alignment of defect thermodynamics in hematite")** ·&nbsp;第一作者、共同通讯作者

赤铁矿（α-Fe₂O₃）中同一种缺陷的形成能，在不同研究中相差超过 2 eV。我们以铁空位和间隙铁原子的形成能曲线交点为参照，统一了能量基准，将研究间的偏差缩小了约 80%。

### 下一次 DFT 计算，先算什么？

**[VacancyRank](https://github.com/CharlesChenME/VacancyRank)** 根据局域原子环境和空位电荷给氧位点排序。每组三到四个位点，只选两个去算，670 组测试中有 565 组能找到最低能位点。试着[切换 ZrO₂ 中的空位电荷](https://charleschenme.github.io/VacancyRank/)，看看最优位点怎样变化。

**[GapLens](https://github.com/CharlesChenME/GapLens)** 用来筛选宽带隙晶体。我用 LoRA 微调了 Qwen2.5-0.5B-Instruct。测试集中有 701 个晶体的 HSE 带隙不低于 3 eV。模型根据化学式和 GGA 带隙筛出测试集的 40%，其中包含 608 个目标晶体。[调整筛选预算](https://charleschenme.github.io/GapLens/)

[English](https://github.com/CharlesChenME) &nbsp;·&nbsp; [Psi-k 2025 海报表彰](https://www.mpie.de/5108526/poster-commendation-for-hao-chen?c=5004909) &nbsp;·&nbsp; [晶体结构说明](https://github.com/CharlesChenME/CharlesChenME/blob/main/STRUCTURE.zh-CN.md)
