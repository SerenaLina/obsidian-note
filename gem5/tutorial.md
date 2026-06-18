通过下列语句创建一个system，并且设置cpu时钟频率和电压。
```python
system = System()
system.clk_domain = SrcClockDomain()
system.clk_domain.clock = '1GHz'
system.clk_domain.voltage_domain = VoltageDomain()
```
通过下列语句设置内存模式和内存大小。timing内存是异步非阻塞的，十分常用。
 
> We are going to use _timing_ mode for the memory simulation. You will almost always use timing mode for the memory simulation, except in special cases like fast-forwarding and restoring from a checkpoint.

```python
system.mem_mode = 'timing'
system.mem_ranges = [AddrRange('512MB')]
```
gem5提供单周期cpu模拟，但内存除外。gem5将内存与cpu解耦。通过下列语句创建一个x86 timing cpu实例。

> This CPU model executes each instruction in a single clock cycle to execute, except memory requests, which flow through the memory system.

```python
system.cpu = X86TimingSimpleCPU()
```


> If we wanted to use the RISCV ISA we could use `RiscvTimingSimpleCPU` or if we wanted to use the ARM ISA we could use `ArmTimingSimpleCPU`


创建一个内存数据总线：

```

```