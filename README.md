# yuyu-yu-yu

目前在 **MiniMax** 从事 **AI Infra** 实习，主要负责模型管理和自动评测。

## 论文 · Publications

**[Benchmarking MCP Vulnerability Detection from a Paired Evaluation Perspective](https://doi.org/10.1145/3803437.3805534)**

Zhenghao Tang<sup>&#42;</sup>, **Zhenyu Zang**<sup>&#42;</sup>, Kaifeng Huang<br>
<sup>&#42;</sup> 共同第一作者 · Equal contribution

[LLMSC 2026](https://llmsc.github.io/) · FSE Companion ’26 · pp. 1578–1583

## 暑期学习项目 · 2026

### [mini-malloc](https://github.com/yuyu-yu-yu/mini-malloc) · C++17

参照 xv6 的内存管理机制，用 C++ 模拟了从 `malloc` 到物理页分配的完整流程，实现了堆扩展、虚拟页映射和物理页回收。

分配器用按地址排列的循环链表管理空闲块。分配时按需拆分大块，释放时合并前后相邻的空闲块，减少外部碎片。堆空间不足时，每次至少扩展 4 KiB，减少连续申请小块内存时的扩堆次数。

[分配器实现](https://github.com/yuyu-yu-yu/mini-malloc/blob/main/src/mini_malloc.cpp) · [页映射与回收](https://github.com/yuyu-yu-yu/mini-malloc/blob/main/src/virtual_memory.cpp)

### [mini-GEMM](https://github.com/yuyu-yu-yu/mini-gemm) · CUDA

实现了朴素和分块两种 FP32 矩阵乘法内核，用 CPU 参考实现校验计算结果，并通过 CUDA Event 测量内核耗时。

分块版本中，每个 16 × 16 线程块将两个输入矩阵的子块载入共享内存，供块内线程复用，减少对全局内存的重复读取。在 RTX 4060 Laptop GPU 上计算两个 2048 × 2048 矩阵的乘积时，内核平均耗时从 **18.830 ms 降至 14.403 ms**，加速比为 **1.31×**。

[分块内核](https://github.com/yuyu-yu-yu/mini-gemm/blob/main/src/tiled_gemm.cu) · [基准测试](https://github.com/yuyu-yu-yu/mini-gemm/blob/main/benchmarks/benchmark.cu)

## 开源贡献 · Open Source Contributions

我用 OpenAI Codex 辅助撰写和校验了两份英文证明，均已合并并收录于 [The Book of Statistical Proofs](https://statproofbook.github.io/)。

| 证明 | 讨论的问题 | 合并记录 |
| --- | --- | --- |
| [P584 · 简单线性回归的逐点置信区间](https://statproofbook.github.io/P/slr-meanci) | 在给定的自变量取值处，如何构造平均响应的置信区间？ | [PR #348](https://github.com/StatProofBook/StatProofBook.github.io/pull/348) |
| [P585 · 正交回归的最小二乘解](https://statproofbook.github.io/P/orthreg-ols) | 如何让数据点到直线的垂直距离平方和最小，同时涵盖竖直线？ | [PR #349](https://github.com/StatProofBook/StatProofBook.github.io/pull/349) |
