# Ara2 单核 FP64 矩阵乘法

[论文](https://arxiv.org/abs/2311.07493) · [上游项目](https://github.com/pulp-platform/ara) · [终端记录](logs/session.txt) · [实验报告](Ara2_Results.docx) · [20 组周期数](cycles.csv)

## 实验过程

1. 在 WSL2 Ubuntu 22.04 中使用 Clang 16。Verilator 安装因缺少 help2man 中断，补装后重新执行 make install，版本为 5.012。
2. 硬件目录没有 checkout 目标。回到仓库根目录运行 `git submodule update --init --recursive hardware/deps`，再在 hardware 中执行 `make apply-patches`。
3. Bender 预编译包下载失败，改用 Cargo 安装 v0.23.1，在 hardware 下链接 bender。分层编译找不到 verilator_bin 时，确认 bin 下已有该文件，再向 share/verilator 目录添加软链接。安装 libelf-dev 后重新执行 `make verilate`。
4. [Hello World](logs/hello_world.log) 输出 Ariane says Hello! 并通过测试。安装 python3-numpy 后，先用默认 4 Lane 跑到 [32 阶](logs/4lane_32.log)，再将上限扩至 64 阶。
5. 固定 VLEN 为 4096 位，分别构建 2、8、16 Lane 的应用和独立仿真目录，与默认 4 Lane 对比。各次运行在最后一组输出 Passed 和 SUCCESS。

## 64 阶结果

| Lane | 周期 | FLOP/cycle | 利用率 | 截图 |
|---:|---:|---:|---:|---|
|[2](logs/2lane_64.log)|136518|3.840|96.01%|[查看](figures/2lane.png)|
|[4](logs/4lane_64.log)|70038|7.486|93.57%|[查看](figures/4lane.png)|
|[8](logs/8lane_64.log)|41729|12.564|78.53%|[查看](figures/8lane.png)|
|[16](logs/16lane_64.log)|31627|16.577|51.80%|[查看](figures/16lane.png)|

4、8 阶时 2 Lane 周期最少。64 阶时，16 Lane 相对 2 Lane 按内核周期计算加速约 4.32 倍。多核尚未复现。

## 复查与重跑

[终端记录](logs/session.txt) 从 Verilator 编译阶段开始，保留失败尝试，已移除登录横幅、密码提示和包含 Windows 路径的行。分次日志从该记录提取。上游提交号待核对。

以下是已运行的 2 Lane 命令，需要先完成工具链安装和硬件依赖准备。重新构建会更新对应的构建目录。

```bash
cd ~/ara/apps
make -B bin/fmatmul config=2_lanes vlen=4096 def_args_fmatmul="64 64 64"
cd ~/ara/hardware
make verilate config=2_lanes vlen=4096 veril_library=build/verilator_2lane
make simv app=fmatmul config=2_lanes vlen=4096 veril_library=build/verilator_2lane
```
