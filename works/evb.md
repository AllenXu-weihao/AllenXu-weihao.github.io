---
layout: default
title: 评估板拆解
---

# 评估板联调

PC 上有一份仿真 CSV。评估板通过串口连着。这个工具把数据打下去，把板子读回来的东西换算成电压、电流和误码，再导出报告。它不实现译码，也不实现波束赋形。

仓库是 [evb-comm-tool](https://github.com/AllenXu-weihao/evb-comm-tool)。译码器在 [LDPC](https://allenxu-weihao.github.io/works/ldpc.html)。

仓库里已经有一份按需求写的入门，比把代码从头讲一遍更合适。拆解只规定阅读顺序和每一步要抓住的点。

## 先要会什么

- 一次测试要能重做。重做的意思是：同一份 CSV、同一套串口参数、同一条重发规则，得到同一份统计。
- 帧的头、长度和字段顺序是协议，不是界面上的按钮。
- 「板上读数」和「MATLAB 里的数」之间还有量化、缩放和物理量换算。跳过换算，BER 没有意义。

## 按这个顺序做

### 1. 先看人怎么用，再看代码

打开 [软件使用手册](https://github.com/AllenXu-weihao/evb-comm-tool/blob/main/docs/%E8%BD%AF%E4%BB%B6%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C.md)。弄清四个标签页各自产出什么，尤其是三份表和一次批量测试的终点。

### 2. 再看每个模块为什么存在

打开 [师傅带徒弟](https://github.com/AllenXu-weihao/evb-comm-tool/blob/main/docs/%E5%B8%88%E5%82%85%E5%B8%A6%E5%BE%92%E5%BC%9F_%E4%BB%A3%E7%A0%81%E6%95%85%E4%BA%8B.md)。读的时候在纸上写：这个文件对应手册里的哪一步。对不上的文件先别改。

### 3. 协议单独读

打开 [PROTOCOL_UART](https://github.com/AllenXu-weihao/evb-comm-tool/blob/main/docs/PROTOCOL_UART.md)。帧头、字段和长度以这一篇为准。界面上显示的名字如果和协议不一致，以协议为准。

### 4. 然后才是 Sim-to-Real

打开 [SIM_TO_REAL](https://github.com/AllenXu-weihao/evb-comm-tool/blob/main/docs/SIM_TO_REAL.md)。这一步回答：CSV 的一列到了板上是什么，回来之后怎样变成误码。换算公式不要从界面代码里反推，以这篇为准。

### 5. 最后看重发和失败

打开仓库里的重发说明（`docs/RETRY_MULTI_MEASURED_FEASIBILITY.md`）。一次超时、一次校验失败、一次真正的误码，是三种结果。统计表把它们算在一起，曲线就不能用。

## 做完要能讲清的三句话

上位机保证的是「同一输入得到同一份统计」。译码对不对由 LDPC 仓库负责。协议和换算写在 `docs/`，不写在按钮的回调里。

返回 [目录](https://allenxu-weihao.github.io/)。
