[![Wu Jintao · Engineering notes · MiniMax-H3 on Ascend](profile.png)](https://wu-jintao.github.io/MiniMax-H3-Ascend-Optimization/)

I work on **AI inference systems**. I like tracing a performance problem from a slow request down to the tensor layout, then checking that the result still holds up on real hardware.

### [MiniMax-H3-Image on Ascend A3](https://github.com/wu-jintao/MiniMax-H3-Ascend-Optimization)

With Thebearcoding, I worked on generating 4K images across two Ascend dies. Our team cut the official time for 15 images from **297.71 s to 200.91 s**. We published eight Ascend C kernels, the two-rank timing records and a Python checker.

[Interactive report](https://wu-jintao.github.io/MiniMax-H3-Ascend-Optimization/)  ·  [中文解读](https://wu-jintao.github.io/MiniMax-H3-Ascend-Optimization/zh/)  ·  [Implementation](https://github.com/wu-jintao/MiniMax-H3-Ascend-Optimization/tree/main/wave15a)

### [vLLM-Omni · PR #12464](https://github.com/vllm-project/vllm-omni/pull/12464)

I proposed a way to stitch 441 decoded tiles with fewer copies. On two fixed 4K inputs, peak framework allocation fell by **924.76 MiB per die** during eager VAE decoding. Both PNG pairs matched byte for byte.

[Explore the tile grid](https://wu-jintao.github.io/MiniMax-H3-Ascend-Optimization/#vae)  ·  [Tests and measurements](https://github.com/wu-jintao/MiniMax-H3-Ascend-Optimization/tree/main/community)
