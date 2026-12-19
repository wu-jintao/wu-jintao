<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/beijing-night.svg">
  <img src="./assets/beijing-day.svg" width="100%" alt="Jintao Wu · AI infrastructure and agent memory · Beijing">
</picture>

<p align="center"><a href="https://wu-jintao.github.io/MiniMax-H3-Ascend-Optimization/">4K demo</a> &nbsp;·&nbsp; <a href="https://github.com/wu-jintao?tab=repositories">Repos</a> &nbsp;·&nbsp; <a href="https://github.com/search?q=is%3Apr+author%3Awu-jintao&amp;type=pullrequests">PRs</a> &nbsp;·&nbsp; <a href="https://github.com/wu-jintao/wu-jintao/blob/main/README.md">中文</a></p>

Hi, I’m **Jintao** from Beihang University. I work on **AI inference** and **agent memory**. Where do two chips waste time waiting for each other? When an agent says “you told me,” can it show you the original message?

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/wu-jintao/MiniMax-H3-Ascend-Optimization"><img src="./assets/minimax.svg" width="100%" alt="MiniMax-H3-Image"></a>
<p><strong><a href="https://github.com/wu-jintao/MiniMax-H3-Ascend-Optimization">MiniMax-H3-Image</a></strong></p>
<p>My teammate and I cut the time for 15 4K images on two Ascend A3 dies by <b>32.52%</b>, from <b>297.71 s</b> to <b>200.91 s</b> across two official runs.</p>
<p><a href="https://github.com/wu-jintao/MiniMax-H3-Ascend-Optimization/tree/main/wave15a">Kernels</a> &nbsp;·&nbsp; <a href="https://wu-jintao.github.io/MiniMax-H3-Ascend-Optimization/#kernels">Data</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/wu-jintao/MemCore"><img src="./assets/memcore.svg" width="100%" alt="MemCore"></a>
<p><strong><a href="https://github.com/wu-jintao/MemCore">MemCore</a></strong></p>
<p>MemCore stores messages in SQLite and combines keyword and vector search. A source ID links each result to the original conversation.</p>
<p><a href="https://github.com/wu-jintao/MemCore/blob/main/METHOD.md">Method</a> &nbsp;·&nbsp; <a href="https://github.com/wu-jintao/MemCore#run-locally">Run</a></p>
</td>
</tr>
</table>

### Selected pull requests

<a href="https://github.com/vllm-project/vllm-omni/pull/12464"><img src="./assets/tiles.svg" width="20" height="20" align="absmiddle" alt=""></a> &nbsp;**[vLLM-Omni #12464](https://github.com/vllm-project/vllm-omni/pull/12464)**　Stitching 441 tiles<br>I kept the original strips needed where seams cross. Peak framework allocation during eager VAE decoding fell by **924.76 MiB per die**. Both fixed 4K inputs produced byte-identical PNG pairs. [Explore the tile grid ↗](https://wu-jintao.github.io/MiniMax-H3-Ascend-Optimization/#vae)

<a href="https://github.com/verl-project/verl/pull/9363"><img src="./assets/grad.svg" width="20" height="20" align="absmiddle" alt=""></a> &nbsp;**[verl #9363](https://github.com/verl-project/verl/pull/9363)**　A vanishing gradient<br>In a three-token example, FP32 cancellation rounded a gradient of about `0.001` to `0`. Rewriting the backward pass for tail-aware KL recovered the reference result.

<a href="https://github.com/Prism-Shadow/penguin-harness/pull/2321"><img src="./assets/event.svg" width="20" height="20" align="absmiddle" alt=""></a> &nbsp;**[penguin-harness #2321](https://github.com/Prism-Shadow/penguin-harness/pull/2321)**　The last event<br>The server had sent `[DONE]`, but the client still waited for another chunk. I changed the SSE parser to deliver complete events ending in a carriage return immediately.

---

<details>
<summary><b>🕹️  Bonus · a lap in Maze Car</b></summary>
<br>

I revisited [Maze Car](https://github.com/wu-jintao/maze-car), an early Pygame project. This animation follows the [second level](https://github.com/wu-jintao/maze-car/blob/main/static/maps/level2.txt). The car needs all three stars before it can claim the crown.

<a href="https://github.com/wu-jintao/maze-car"><img width="100%" src="./assets/maze-car.svg" alt="Maze Car level two solution"></a>

</details>
