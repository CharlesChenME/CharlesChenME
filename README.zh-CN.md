<p><picture><source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/hao-chen-compact.svg"><img src="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/hao-chen.svg" width="100%" alt="Hao Chen · 计算材料物理 · 缺陷热力学与 AI for Materials。图中为 FeO 晶格中的铁空位示意。"></picture></p>

[English](https://github.com/CharlesChenME/CharlesChenME) &nbsp; · &nbsp; [马普所个人主页](https://www.mpie.de/4861980/hao-chen) &nbsp; · &nbsp; [Psi-k 海报表彰](https://www.mpie.de/5108526/poster-commendation-for-hao-chen?c=5004909)

**晶体里少了一个原子，电荷去了哪里？**

我在德国杜塞尔多夫的马克斯·普朗克可持续材料研究所攻读博士。我用第一性原理计算（DFT+U）和热力学模型，研究强关联铁氧化物中的点缺陷与小极化子如何分担电荷。

不同研究给出的赤铁矿缺陷形成能，差异曾超过 2 eV。在[发表于 *npj Computational Materials* 的工作](https://doi.org/10.1038/s41524-026-02281-w)中，我们把这些计算结果对齐到共同的能量基准，三类缺陷的跨研究平均偏差下降了**约 80%**。

## 算力有限，下一步先算什么？

我用机器学习做了两个辅助筛选的工具。演示中的测试样本按化学体系划分，同一组元素构成的材料不会同时出现在训练集和测试集中。

<p><a href="https://charleschenme.github.io/VacancyRank/"><picture><source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/vacancyrank-compact.svg"><img src="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/vacancyrank.svg" width="100%" alt="VacancyRank 演示。这个 ZrO₂ 结构中，氧空位电荷从 0 变为 +2 时，能量最低的位点从 O2 变成 O1。"></picture></a></p>

**VacancyRank** 根据局域原子环境和空位电荷，预测不同氧位点的优先顺序。每组有三到四个不等价位点，只选两个去做 DFT，能否找到最低能位点？在 670 组测试中，神经网络集成模型命中了 **565 组**。

**[切换空位电荷 ↗](https://charleschenme.github.io/VacancyRank/)** &nbsp; · &nbsp; [项目与代码](https://github.com/CharlesChenME/VacancyRank/blob/main/README.zh-CN.md) &nbsp; · &nbsp; [对比结果](https://charleschenme.github.io/VacancyRank/#benchmark)

<p><a href="https://charleschenme.github.io/GapLens/"><picture><source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/gaplens-compact.svg"><img src="https://raw.githubusercontent.com/CharlesChenME/CharlesChenME/main/assets/gaplens.svg" width="100%" alt="GapLens 演示。九种 BiFeO₃ 结构的 HSE 带隙介于 1.56 和 3.56 eV 之间，五种达到 3 eV。"></picture></a></p>

**GapLens** 用 LoRA 微调 Qwen2.5-0.5B-Instruct，筛选宽带隙晶体。给定化学式和计算成本较低的 GGA 带隙，模型从 1,562 个结构中选出 625 个（40%）。测试集中有 701 个结构的 HSE 带隙达到 3 eV，其中 **608 个**入选。

**[调整 HSE 计算预算 ↗](https://charleschenme.github.io/GapLens/)** &nbsp; · &nbsp; [项目与代码](https://github.com/CharlesChenME/GapLens/blob/main/README.zh-CN.md) &nbsp; · &nbsp; [模型对比](https://charleschenme.github.io/GapLens/#compare)

## 常用工具

**材料模拟** &nbsp; DFT / DFT+U · VASP · SPHInX · CASTEP · pyiron · Slurm<br>
**机器学习** &nbsp; Python · PyTorch · scikit-learn · Transformers · PEFT

[铁氧化物研究](https://www.mpie.de/5040388/FeOx_DFT) &nbsp; · &nbsp; [图示及数据来源](https://github.com/CharlesChenME/CharlesChenME/blob/main/FIGURES.md)
