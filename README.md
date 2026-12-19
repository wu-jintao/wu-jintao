<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/beijing-night.svg">
  <img src="./assets/beijing-day.svg" width="100%" alt="Jintao Wu · AI infrastructure and agent memory · Beijing">
</picture>

<p align="center"><a href="https://wu-jintao.github.io/MiniMax-H3-Ascend-Optimization/zh/">4K 交互报告</a> &nbsp;·&nbsp; <a href="https://github.com/wu-jintao?tab=repositories">仓库</a> &nbsp;·&nbsp; <a href="https://github.com/search?q=is%3Apr+author%3Awu-jintao&amp;type=pullrequests">我的 PR</a> &nbsp;·&nbsp; <a href="https://github.com/wu-jintao/wu-jintao/blob/main/README.en.md">English</a></p>

嗨，我是 **Jintao**，来自北京航空航天大学。我做 **AI 推理优化** 和 **智能体记忆**。两颗芯片一起生图时，哪些等待可以省掉？智能体说“你上次提过”时，能找到那句原话吗？

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/wu-jintao/MiniMax-H3-Ascend-Optimization"><img src="./assets/minimax.svg" width="100%" alt="MiniMax-H3-Image"></a>
<p><strong><a href="https://github.com/wu-jintao/MiniMax-H3-Ascend-Optimization">MiniMax-H3-Image</a></strong></p>
<p>我和队友在昇腾 A3 双芯上优化 4K 生图。15 张图的正式评测耗时从 <b>297.71 秒</b> 降到 <b>200.91 秒</b>，缩短 <b>32.52%</b>。</p>
<p><a href="https://github.com/wu-jintao/MiniMax-H3-Ascend-Optimization/tree/main/wave15a">8 个算子</a> &nbsp;·&nbsp; <a href="https://wu-jintao.github.io/MiniMax-H3-Ascend-Optimization/zh/#kernels">实测</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/wu-jintao/MemCore"><img src="./assets/memcore.svg" width="100%" alt="MemCore"></a>
<p><strong><a href="https://github.com/wu-jintao/MemCore">MemCore</a></strong></p>
<p>把原始消息存进 SQLite，合并关键词和向量两路检索结果。每条结果都带来源 ID，方便回到原对话核对。</p>
<p><a href="https://github.com/wu-jintao/MemCore/blob/main/METHOD.md">方法</a> &nbsp;·&nbsp; <a href="https://github.com/wu-jintao/MemCore#run-locally">本地运行</a></p>
</td>
</tr>
</table>

### 我提交的 PR

<a href="https://github.com/vllm-project/vllm-omni/pull/12464"><img src="./assets/tiles.svg" width="20" height="20" align="absmiddle" alt=""></a> &nbsp;**[vLLM-Omni #12464](https://github.com/vllm-project/vllm-omni/pull/12464)**　4K 图块拼接<br>拼图时只保留接缝需要的原始边条。两组固定输入的 4K PNG 均与原版逐字节一致。昇腾 A3 实测，eager VAE 解码时每颗芯片的框架峰值显存分配减少 **924.76 MiB**。 [试试 441 块拼图 ↗](https://wu-jintao.github.io/MiniMax-H3-Ascend-Optimization/zh/#vae)

<a href="https://github.com/verl-project/verl/pull/9363"><img src="./assets/grad.svg" width="20" height="20" align="absmiddle" alt=""></a> &nbsp;**[verl #9363](https://github.com/verl-project/verl/pull/9363)**　找回消失的梯度<br>在只有三个 token 的例子里，FP32 相减把约为 `0.001` 的梯度算成了 `0`。改写 KL 散度的反向计算后，结果与参考值一致。

<a href="https://github.com/Prism-Shadow/penguin-harness/pull/2321"><img src="./assets/event.svg" width="20" height="20" align="absmiddle" alt=""></a> &nbsp;**[penguin-harness #2321](https://github.com/Prism-Shadow/penguin-harness/pull/2321)**　最后一条事件<br>服务端发来 `[DONE]`，客户端却还在等下一段数据。我让 SSE 解析器在读到以回车结尾的完整事件时立即返回。

---

<details>
<summary><b>🕹️  彩蛋 · 展开看迷宫小车过关</b></summary>
<br>

这是我以前用 Pygame 写的 [迷宫小车](https://github.com/wu-jintao/maze-car)。这段像素动画按[第二关地图](https://github.com/wu-jintao/maze-car/blob/main/static/maps/level2.txt)绘制，小车要先拿到三颗星，才能去取皇冠。

<a href="https://github.com/wu-jintao/maze-car"><img width="100%" src="./assets/maze-car.svg" alt="迷宫小车第二关的通关动画"></a>

</details>
