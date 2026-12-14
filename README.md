# yuyu-yu-yu

目前在 **MiniMax** 从事 **AI Infra** 工作，主要负责模型管理和自动评测。

工作之外，我喜欢写小程序来理解操作系统和 GPU，也会给开源统计学项目贡献数学证明。

## 暑期项目 · 2026

### [mini-malloc](https://github.com/yuyu-yu-yu/mini-malloc) · C++17

**为什么调用 `free` 之后，空闲物理页并没有变多？**

我参照 xv6，用 C++ 模拟了从用户态分配器到物理页的过程。在这个模型里，`my_free` 把内存块放回空闲链表，合并相邻的块，留给下次分配。只有缩小进程地址空间、解除整页映射时，物理页才会回到页分配器。

[看空闲链表的实现](https://github.com/yuyu-yu-yu/mini-malloc/blob/main/src/mini_malloc.cpp) · [看页映射与回收](https://github.com/yuyu-yu-yu/mini-malloc/blob/main/src/virtual_memory.cpp)

### [mini-GEMM](https://github.com/yuyu-yu-yu/mini-gemm) · CUDA

**让同一个线程块复用数据，矩阵乘法能快多少？**

我先用 CPU 实现校验结果，再对比两个 CUDA 内核。分块版让 16 × 16 个线程协作，把矩阵子块载入共享内存，减少对全局内存的重复读取。

在 RTX 4060 Laptop GPU 上，两个 2048 × 2048 的 FP32 矩阵相乘，内核平均耗时从 18.830 ms 降到 14.403 ms，约 **1.31×** 加速。计时仅覆盖内核执行。

[看分块内核](https://github.com/yuyu-yu-yu/mini-gemm/blob/main/src/tiled_gemm.cu) · [看基准测试](https://github.com/yuyu-yu-yu/mini-gemm/blob/main/benchmarks/benchmark.cu)

## 开源贡献 · Open Source Contributions

我用 OpenAI Codex 辅助撰写和校验了两份英文证明，均已合并并收录于 [The Book of Statistical Proofs](https://statproofbook.github.io/)。

| 证明 | 讨论的问题 | 合并记录 |
| --- | --- | --- |
| [P584 · 简单线性回归的逐点置信区间](https://statproofbook.github.io/P/slr-meanci) | 在给定的自变量取值处，如何构造平均响应的置信区间？ | [PR #348](https://github.com/StatProofBook/StatProofBook.github.io/pull/348) |
| [P585 · 正交回归的最小二乘解](https://statproofbook.github.io/P/orthreg-ols) | 如何让数据点到直线的垂直距离平方和最小，同时涵盖竖直线？ | [PR #349](https://github.com/StatProofBook/StatProofBook.github.io/pull/349) |
