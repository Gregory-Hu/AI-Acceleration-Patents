# Planar Engine

## 专利背景

包括两个计算部件的神经网络加速器：
* Neural Engine，擅长执行计算密集型操作（例如卷积运算）
* Planar Engine，擅长执行计算量轻但需高I/O速度的操作。

---
Planar Engine负责
* 池化模式，减小第二输入数据某一版本的空间尺寸
* 逐元素模式，平面引擎电路对第二输入数据执行逐元素运算
* 归约模式，张量的阶数（维度）

---
Neural processor 包括以下关键组件：
* neural task manager
* 多个 neural engines
* kernel DMA
* data processor circuit
* data processor DMA
* planar engine

<img src="US20210103803A1-20210408-D00003.png" 
     style="transform: rotate(90deg); width:300px; display:block; margin:auto;" />
---

## 专利发明内容

创新点 1：引入可复用的“平面引擎（Planar Engine）”架构
```
将 池化操作（Pooling） 和 逐元素操作（Elementwise） 集成在同一个硬件引擎中；

通过“模式切换（pooling mode / elementwise mode）”实现功能复用；
```
---

创新点 2：卷积计算与非卷积计算的功能解耦
```
卷积由专用的 neural engine 执行；

非卷积、但高频出现的操作（Pooling / Elementwise）交由 planar engine；

形成清晰的职责划分：

    * Neural engine → 高计算密度
  
    * Planar engine → 空间/逐点操作
```
这种解耦有利于:
```
提高流水线并行度

避免卷积单元被低算力操作“拖慢”
```

---
创新点 3：Planar Engine 可作用于不同数据源
```
第二输入数据可以是：

    * 卷积输出（第一输出）
    
    * 或神经处理器的原始输入数据（或其变体）

提供更灵活的数据路径和网络拓扑支持：

    * 支持跳连（skip connection）
    
    * 支持残差结构（ResNet）
    
    * 支持前/后处理融合
```

---
创新点 4：通过数据处理电路实现神经引擎与平面引擎之间的解耦

```
通过 buffer 吸收计算延迟差异；

提高系统整体吞吐率
```
---
创新点 5：支持可重构、多阶段神经网络数据流
```
Planar engine 的输出可以再次进入 neural engines；

支持复杂网络中“非卷积 → 卷积”的交替结构；

提高硬件对不同模型的适配能力。
```
---
创新点 6：减少对外部存储器（如 DRAM）的访问
```
中间结果在片内 data processor circuit 中缓冲；

避免频繁写回/读出外部存储；

降低功耗与延迟。
```

---
创新点 7：二维池化操作的分维实现（Separable Pooling）
```
将 2D pooling 拆解为两个 1D pooling 操作；

相比传统直接 2D 窗口池化：

    * 逻辑更简单
    
    * 硬件更规整
    
    * 控制更容易
```
---
创新点 8：通过中间数据实现流水线化处理
```
第一滤波电路输出 intermediate data；

第二滤波电路可与第一滤波电路形成流水；

支持连续数据流处理。
```
---
创新点 9：提高 planar engine 的可扩展性与可复用性
```
第一/第二滤波电路本质上是通用的一维滤波单元；

可复用于：

    * max pooling
    
    * average pooling
    
    * 甚至其他降采样算子
```

---
创新点 10：支持跨维度池化的行级数据重排

```
第一滤波电路通常沿一个维度（如列方向）输出数据；

第二滤波电路需要按另一个维度（如行方向）访问数据；

行缓冲完成：

  * 数据重排

  * 数据对齐
  
  * 时序匹配
```

---
创新点 11：实现两级滤波电路的解耦与流水化
```
第一滤波与第二滤波不需要严格同步；

行缓冲吸收速率差异；

支持两级电路并行工作。
```

---
创新点 12：减少对大容量片外存储的依赖
```
intermediate data 存储在片内行缓冲中；

避免写回 SRAM / DRAM；

降低延迟和功耗。
```

---
创新点 13：滤波电路的功能复用（Pooling ↔ Elementwise）
```
同一组计算单元：

  * 在 pooling mode 下执行尺寸缩减；

  * 在 elementwise mode 下执行逐点计算；

避免为 elementwise 运算单独设计硬件
```

---
创新点 14：统一的数据路径与控制机制
```
elementwise 操作沿用 pooling 时的数据通路；

不需要额外的数据重排或旁路网络；

简化控制逻辑。
```

---
创新点 15：支持多种逐元素算子而不限定具体类型
```
Claim 中未限定 elementwise operation 的具体形式；

保护范围覆盖：

  * ReLU

  * Leaky ReLU

  * 加法 / 乘法

  * 归一化

  * scale / bias
```

---
创新点 16：平面引擎具备输入数据格式自适应能力
```
不同神经引擎可能输出不同格式的数据；

或来自外部输入、跳连路径的数据布局不一致；

format converter 统一数据格式。
```
---
创新点 17：硬件级张量归约能力
```
传统方案：

    * reduction 通常由通用计算单元或软件完成；

本发明：

    * 在 planar engine 中原生支持 reduction mode。
```