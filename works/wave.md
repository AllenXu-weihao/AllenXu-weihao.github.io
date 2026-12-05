---
layout: default
title: 波形拆解
---

# 波形发生

跳频干扰需要一组规定好的波形。原来用模拟电路扫频。这里改成 FPGA 驱动一颗 DAC：波形用台阶拟合，周期和频率由 DDS 决定，若干组波形靠硬件触发切换，而不是在软件里慢慢改寄存器。

仓库是 [wave](https://github.com/AllenXu-weihao/wave)。它和 LDPC、波束赋形、语义通信没有共同的数据格式，不要互相引用实验数字。

## 先要会什么

- 频率由相位增量决定。台阶数变了，波形形状变，频率不一定变。
- 「拟合得像」和「切换来得及」是两件事。切换若靠 CPU 一拍拍写，跳频的时刻就不稳。
- DAC 的满幅、台阶的整数和最后看到的电压之间有缩放。振幅不对时，先查缩放，再查 DDS。

## 按这个顺序做

### 1. 先读背景，确认替换的是哪一块模拟电路

打开 [波形发生器 FPGA 背景](https://github.com/AllenXu-weihao/wave/blob/main/%E6%B3%A2%E5%BD%A2%E5%8F%91%E7%94%9F%E5%99%A8FPGA%E8%83%8C%E6%99%AF.md)。读完用一句话写下：FPGA 的输出接在原来电路的哪个节点上。

### 2. 再读项目总结，列出已经定下来的数

打开 [项目总结](https://github.com/AllenXu-weihao/wave/blob/main/%E9%A1%B9%E7%9B%AE%E6%80%BB%E7%BB%93.md)。只摘四件事：器件、台阶数、波形组数、切换方式。摘不到就不要凭记忆补。

### 3. 振幅和拟合分开查

仓库里有 [输出波形振幅问题分析](https://github.com/AllenXu-weihao/wave/blob/main/%E8%BE%93%E5%87%BA%E6%B3%A2%E5%BD%A2%E6%8C%AF%E5%B9%85%E9%97%AE%E9%A2%98%E5%88%86%E6%9E%90.md) 和 [波形拟合验证](https://github.com/AllenXu-weihao/wave/tree/main/%E6%B3%A2%E5%BD%A2%E6%8B%9F%E5%90%88%E9%AA%8C%E8%AF%81)。形状不对进拟合那一页，幅度不对进振幅那一页。

### 4. 数据从哪来要能指认

仓库里同时有十六进制和二进制两套波形数据。改一版波形时，写明 Vivado 或高云工程吃的是哪一个文件。两套一起改又只编一套，板上看到的仍是旧波形。

## 做完要能讲清的三句话

DDS 决定频率，台阶表决定形状，硬件触发决定何时换一组。振幅是缩放问题。这个仓库的结论不拿去和译码器的能耗比。

返回 [目录](https://allenxu-weihao.github.io/)。
