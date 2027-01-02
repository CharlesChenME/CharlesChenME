<p><a href="https://github.com/byhaochen/byhaochen/blob/main/STRUCTURE.zh-CN.md"><picture><source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/byhaochen/byhaochen/main/assets/studio-zh-night-small.webp?v=0b87d9d3b9"><source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/byhaochen/byhaochen/main/assets/studio-zh-day-small.webp?v=164b1419e4"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/byhaochen/byhaochen/main/assets/studio-zh-night.webp?v=c569c3b0fb"><img width="100%" src="https://raw.githubusercontent.com/byhaochen/byhaochen/main/assets/studio-zh-day.webp?v=0209888144" alt="陈浩 Hao Chen。计算材料物理，缺陷热力学与 AI for Materials。橙色标出赤铁矿中的铁 Frenkel 缺陷对，包括一个铁空位和一个间隙铁原子。"></picture></a></p>

我在杜塞尔多夫的[马普可持续材料研究所](https://www.mpie.de/en)读博，用 DFT+U 研究[铁氧化物](https://www.mpie.de/5040388/FeOx_DFT)中的点缺陷和小极化子。

对于赤铁矿（α-Fe₂O₃）中的同一种缺陷，不同研究给出的形成能可能相差约 2 eV。我们提出了一套能量对齐框架，将这一差距缩小了约 80%。详见论文 [*npj Comput. Mater.*](https://doi.org/10.1038/s41524-026-02281-w) **12**, 284 (2026)。

### 材料物理 × AI

**[DefectTrace](https://github.com/byhaochen/DefectTrace)** — 不同论文中的缺陷形成能能直接比较吗？我用 Qwen3-VL 读取论文里的形成能图，再用曲线斜率核对电荷态。在一张氧空位形成能图中，模型初读给出 **−2**，实测斜率为 **+1.9988**，支持 **+2**。 [对齐三篇赤铁矿论文 →](https://byhaochen.github.io/DefectTrace/?lang=zh)

**[DefectRank](https://github.com/byhaochen/DefectRank)** — 哪些缺陷构型值得优先做 DFT？我做的工具能生成八类缺陷构型。在 191 个氧化物的 +2 氧空位回测中，我用考虑电荷态的神经网络分配 38 个补算名额。同样算 229 次，相比只看 MACE 能差，漏掉最低能位点超过 0.1 eV 的晶体从 **32 个降至 12 个**。 [在线演示 →](https://byhaochen.github.io/DefectRank/?lang=zh)

**[GapLens](https://github.com/byhaochen/GapLens)** — 能否在不对所有候选材料进行昂贵计算的情况下，发现宽带隙材料？我使用 LoRA 微调了 Qwen2.5，结合化学式和低成本的带隙估算进行材料筛选。模型仅筛选出测试集中的 **40%**，便覆盖了 **86.7%** 的宽带隙候选材料。 [在线演示 →](https://byhaochen.github.io/GapLens/?lang=zh)

[English](https://github.com/byhaochen) &nbsp;·&nbsp; [Psi-k 2025 海报表彰](https://www.mpie.de/5108526/poster-commendation-for-hao-chen?c=5004909)
