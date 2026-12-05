---
layout: default
title: LDPC 拆解
---

# LDPC 数字译码

这一个码有 38 个比特，其中 25 个是信息位，所以校验有 13 个。校验矩阵 H 是 13×38，里面 95 个 1。译码机收 38 个信道 LLR，做固定轮数的 Min-Sum，送出 38 个硬判决，并数有几个校验方程不成立。

数字译码器在 [LDPCjiucuobianma](https://github.com/AllenXu-weihao/LDPCjiucuobianma) 的 `LDPC_digital`。它不接忆阻器。阵列上的另一条映射写在同一仓库的 [MATLAB 代码流程与 HE100 端点差分映射](https://github.com/AllenXu-weihao/LDPCjiucuobianma/blob/main/docs/MATLAB%E4%BB%A3%E7%A0%81%E6%B5%81%E7%A8%8B%E4%B8%8EHE100%E7%AB%AF%E7%82%B9%E5%B7%AE%E5%88%86%E6%98%A0%E5%B0%84.md)。两条线不要合成一个结果。

把仿真打到板子上、把误码算回来，是 [评估板](https://allenxu-weihao.github.io/works/evb.html) 的工作。

## 先要会什么

- 不求 H 的逆。译码是在 Tanner 图的边上递消息。
- 95 条边就是 95 个消息。电路里保存的是这些消息，不是一整张矩阵。
- 校验节点是 Min-Sum：符号相乘，幅度取最小。这一步不是矩阵乘。
- 变量节点上的外信息和后验是稀疏加法。MATLAB 里写成 A2、A5，FPGA 里是按边把指定的几项相加。
- 当前数字工程的 LLR 接口是 Q8.8，每个 16 bit，38 个数。默认 6 轮。这些以仓库里的说明为准。

## 按这个顺序做

### 1. 先读原理，确认你面对的图有多大

打开 [LDPC 的数学原理](https://github.com/AllenXu-weihao/LDPCjiucuobianma/blob/main/LDPC_digital/LDPC%E7%9A%84%E6%95%B0%E5%AD%A6%E5%8E%9F%E7%90%86.md)。读完应能回答：变量节点几个，校验节点几个，边几条。答不上来就不要打开 Verilog。

### 2. 再读「数学到 FPGA」，只盯三件事

打开 [LDPC 数学到 FPGA](https://github.com/AllenXu-weihao/LDPCjiucuobianma/blob/main/LDPC_digital/LDPC%E6%95%B0%E5%AD%A6%E5%88%B0FPGA.md)。

- 边 e 上的 α 怎么从信道 LLR 和别的 β 加出来。
- β 怎么用其余边的符号和最小幅度写出来。
- 后验把这个比特上的 β 全部加回去，小于 0 就判成 1。

边权 0.5 用算术右移。按结合律，可以先右移，矩阵里只留 0 和 1。这是 `DEPLOYED=1` 的含义。

### 3. 文件和 MATLAB 函数对上号再仿真

[数字译码器说明](https://github.com/AllenXu-weihao/LDPCjiucuobianma/blob/main/LDPC_digital/README.md) 里有一张对照表：`ldpc_decoder.v`、`ldpc_minsum.v`、`ldpc_mvm.v`、`ldpc_syndrome.v` 各自对应哪个 MATLAB 函数。

仿真金标是 MATLAB 的 `run_ldpc_fpga_example('deployed', 6, Lch)`。Icarus 用仓库里的 `sim_iverilog.bat`。仿真没对齐之前，不要谈综合频率。

### 4. 综合数字以报告为准

实现记录在 [LDPC FPGA 实现](https://github.com/AllenXu-weihao/LDPCjiucuobianma/blob/main/LDPC_digital/LDPC_FPGA%E5%AE%9E%E7%8E%B0.md) 和 [FPGA 综合实现报告](https://github.com/AllenXu-weihao/LDPCjiucuobianma/blob/main/LDPC_digital/FPGA%E7%BB%BC%E5%90%88%E5%AE%9E%E7%8E%B0%E6%8A%A5%E5%91%8A.md)。器件是 XC7A35T。吞吐和功耗以这两份报告为准，目录页不另抄一份。

38 个 LLR 是 608 bit，不能拉到管脚上。板级顶层用 UART 灌进去。这件事的软件在评估板仓库，不在译码器仓库。

### 5. 忆阻映射单开一页

只有在数字链的整数行为已经说清之后，再打开 HE-100 那份映射笔记。那边改的是端点上的差分写法，不是 Min-Sum 的公式。两份结果不要画在同一张 BER 曲线上，除非实验记录写明用的是同一套 LLR。

## 做完要能讲清的三句话

H 有 95 条边，消息沿着边走，不走矩阵求逆。校验节点取最小幅度，变量节点做稀疏加。数字核和忆阻映射是两条线，板上的误码统计又是第三条，在评估板仓库。

返回 [目录](https://allenxu-weihao.github.io/)。
