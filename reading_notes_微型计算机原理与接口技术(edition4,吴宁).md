# Reading Notes(微型计算机原理与接口技术，four edition, 吴宁)

## Chapter 3（8086/8088指令系统）

```mermaid
---
title: 指令系统按照功能分类
---
flowchart TD
    R((92种基本指令<br/>按照功能分类))
    R --> A[数据传送类]
    R --> B[算术运算类]
    R --> C[逻辑运算类和移位]
    R --> D[串操作类]
    R --> E[控制转移类]
    R --> F[处理器控制类]
