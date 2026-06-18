To further reduce the computational burden of floating-point
or integer multiplications, BitNet [4] introduces BitLinear
layers with binary (1-bit), ternary (1.58-bit), or quaternary (2-
bit) weights.By using different quantization,we can simplify multiplications in MatMul to a simple additions.For example,the MaxMul with ternary quantization can be written as:
$$
y_i = \sum_{j=1}^{m}x_jW_{ji} = 

\begin{equation}
    \begin{cases}
    -\sum_{j=1}^{m}x_j , W_{ji} = -1\\
    0,W_{ji} = 0 \\
    \sum_{j=1}^{m}x_j , W_{ji} = 1, 
    \end{cases}
\end{equation}
(i = 1,...,d)
$$

Ternary weights can store as $log_2(3) \approx 1.58$ bit .

For another quantization such as binary and quaternary,formated as 1-bit and 2-bit,are optimal for storage.

Modern computer dispose data in Bytes,which formated as bits.For ternary width(1.58-bit),we need additional circut or software supported to store it.This thesis stores ternary weights as 2-bit format.However,mordern CPU always externed weights from 1-bit or 2-bit to 32-bit or higher,which causes more performence loss.

To present different quantization,this thesis designed a core function unit:
![[Pasted image 20260330121609.png]]
According differect weights $W$,the MUX selects different data:
![[Pasted image 20260330121706.png]]
The SUM4 processes 4 inputs.These inputs processed by four AMux are handled by a adder tree shown as the figure,then resulting a 32-bit output,which means generating four 8-bit vector.

This figure shows how BNRV is implemented:
![[Pasted image 20260330122911.png]]

