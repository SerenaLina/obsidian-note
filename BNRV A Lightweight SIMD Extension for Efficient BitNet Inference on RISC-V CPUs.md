在资源受限的计算机上进行矩阵浮点乘法可能会带来巨大的性能开销。考虑权重$W \in \mathbb{R}^{d \times m}$ ,输入$x \in \mathbb{R}^{1 \times m}$  ，在全连接层和




该论文的基准线使用RV32IMC指令集、五级流水线、无缓存和指令预测器。
>The base integer ISA is named "I"(prefixed by RV32 or RV64 depending on integer register width), and contains integer computational instructions, integer loads, integer stores, and control-flow instructions. The standard integer multiplication and division extension is named "M"........The standard "C" compressed instruction extension provides narrower 16-bit forms of common instructions.

复现流程：在gem5中实例化一个RV32IMC指令集板卡，设置主频在500MHz（与论文一致）,然后在其上运行一个$128 \times 128 \times 128$的MatMul BitNet（与论文一致），随后加入BNRV指令集再次测试比较结果。

实例化MinorCPU（五级流水线）。修改src/arch/riscv/isa相关文件引入BNRV指令集