# 许为浩 · Weihao Xu

数字电路。把通信和神经网络里的计算写成定点，再写成 RTL，并在 FPGA 上和金标对上。

清华大学信息国家研究中心 · 北京  
[xuweihao@mail.tsinghua.edu.cn](mailto:xuweihao@mail.tsinghua.edu.cn) · [GitHub](https://github.com/AllenXu-weihao) · [网页](https://allenxu-weihao.github.io/)

```mermaid
flowchart LR
  A[算法] --> B[定点与金标]
  B --> C[数字 RTL]
  B --> D[忆阻阵列]
  C --> E[时序与能量]
  D --> F[测过的误差]
```

同一类结构已知的乘加，出现在译码、波束赋形和卷积里。数字通路要求与整数金标逐位一致。阵列允许模拟误差，但误差要单独记账，不能乘进金标里再宣称一致。

## 做过的项目

| 项目 | 结果 | 代码 |
| --- | --- | --- |
| 指令化卷积加速器 | YOLOv8n，Zynq xczu7ev。16 个计算核，换网络只重编译指令。200 MHz 时序收敛，WNS 0.064 ns。单帧 60 ms，与后处理重叠后 18–19 fps。瓶颈在 DDR | 笔记待单独公开 |
| LDPC 译码器 | (38, 25)，H 为 13×38、95 条边。Min-Sum，6 轮，Q8.8。XC7A35T 已出比特流，12.5 MHz 时序收敛。50 MHz 的组合路径约 47 ns，没有收住。LUT 79%。不接忆阻器 | [仓库](https://github.com/AllenXu-weihao/LDPCjiucuobianma) |
| 128 天线波束赋形 | 16 个用户里选 8 个，128 个码字。数字 RTL 与 HE-100 共用接口，数值分开报。另有一份 xc7a100t 的实现 | [upa128](https://github.com/AllenXu-weihao/upa128-he100-beamforming) · [BF-V-Xilinx](https://github.com/AllenXu-weihao/BF-V-Xilinx) |
| 语义通信的存内计算 | 六层三值网络，两张 48×105 差分阵列。软件把硬件要替换的乘法收成一个函数。板上重建比理想数字矩阵乘大约低 3 dB | [仓库](https://github.com/AllenXu-weihao/he100-jscc-rram) |

更早做过跳频波形的 DDS，以及 55 nm 上的带隙基准和 IO。评估板上位机在 [evb-comm-tool](https://github.com/AllenXu-weihao/evb-comm-tool)，只负责把仿真打到板子上并统计误码。

## 现在的兴趣

我把上面四件事看成一道题。边上的消息传递、H 乘码本、卷积摊开的矩阵，都是稀疏或规则的线性代数。眼下要分清的是边界：哪些和必须在数字电路里做完，哪些可以交给忆阻阵列，以及一旦交给阵列，选中的用户或重建的图像会坏在哪一层。

## 未来五年

只跟一个问题。把一小类计算图，卷积层和基带里的稀疏线性代数，编译到两种载体上。数字数据通路与整数金标逐位一致。交叉阵列允许模拟误差，但误差要测过，并且能说清来自哪一层。度量不用摘要里的加速比，用布局之后的每比特或每帧能量。

## English

I build digital circuits for communication kernels and neural nets. The work is the stretch from a fixed-point specification to RTL that matches an integer golden model on an FPGA.

The same structured multiply-accumulate shows up in a decoder, a beamformer, and a convolutional codec. A digital datapath has to be bit-exact against the integer model. A resistive crossbar is allowed to be wrong, but the error has to be measured on its own and not folded into the golden vectors.

**Instruction-driven CNN accelerator.** YOLOv8n on a Zynq UltraScale+ (xczu7ev). Sixteen compute cores. Changing the network recompiles instructions and does not touch RTL. Timing closed at 200 MHz (WNS 0.064 ns). One frame takes 60 ms. Overlapped with post-processing, a camera runs at 18–19 fps. The limit is DDR bandwidth, not the multipliers.

**LDPC decoder.** A (38, 25) code. The parity-check matrix is 13×38 with 95 ones. Six iterations of min-sum, Q8.8 LLRs. On an XC7A35T the bitstream exists and timing closes at 12.5 MHz. The combinatorial min-sum path is about 47 ns, so 50 MHz does not close. LUT use is 79%. This core does not touch a memristor array.

**Beamforming, 128 antennas.** Select 8 users out of 16, over 128 DFT codewords. The digital RTL and the HE-100 resistive array share dimensions and the selection rule, and report numbers separately. A second digital packaging targets an xc7a100t.

**Semantic communication on a crossbar.** Six ternary layers mapped onto two 48×105 differential arrays. The software path isolates the one function hardware is supposed to replace. On the array, reconstruction sits about 3 dB below an ideal digital matrix-vector product.

**Now.** I am drawing the boundary between sums that must stay digital and sums that can move onto a crossbar, and finding which layer actually damages the selected users or the reconstructed image.

**Five years.** Compile a small class of graphs, convolutional layers and sparse baseband algebra, onto those two substrates. Digital results stay bit-exact. Analog error is measured and attributed. The metric is energy per bit or per frame after place-and-route, not a speedup quoted from a floating-point abstract.

## 教育

西北工业大学，软件工程，在职同等学力硕士，在读。微电子科学与工程，第二学士。西安石油大学，金属材料工程，学士。
