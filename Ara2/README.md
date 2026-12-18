# Ara2 单核 FP64 矩阵乘法

[论文](https://arxiv.org/abs/2311.07493) · [上游代码](https://github.com/pulp-platform/ara) · [分规模周期数](cycles.csv)

本次在 WSL2 Ubuntu 22.04 上用 Verilator 5.012 做 RTL 仿真，使用 Clang 16 和 Bender 0.23.1。VLEN 固定为 4096 位。数据来自终端截图，统计 fmatmul 内核的执行周期。各次运行在最大规模 64 × 64 处显示 Passed 和 SUCCESS。

## 64 × 64 的结果

| Lane 数 | 周期 | FLOP/cycle | 利用率 |
|---:|---:|---:|---:|
|2|136518|3.840|96.01%|
|4|70038|7.486|93.57%|
|8|41729|12.564|78.53%|
|16|31627|16.577|51.80%|

从 2 Lane 增至 16 Lane，按周期计算加速约 4.32 倍。小矩阵收益有限，4 阶和 8 阶均由 2 Lane 获得最少周期。仅凭本实验无法区分指令发射和访存等因素的贡献。

## 重跑示例

以下命令摘自 2 Lane 实验，需要先准备匹配的应用二进制和仿真器。

```bash
cd ~/ara/hardware
make simv app=fmatmul config=2_lanes vlen=4096 veril_library=build/verilator_2lane
```

原始日志、完整构建脚本和上游提交号待核对。当前仅记录单核实验。
