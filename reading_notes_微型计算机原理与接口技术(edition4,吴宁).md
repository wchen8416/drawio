# Reading Notes(微型计算机原理与接口技术，four edition, 吴宁)

## Chapter 3（8086/8088指令系统）

```mermaid
---
title: 8086/8088指令系统, 按照功能分类
---
flowchart LR
    R((92种基本指令<br/>按照功能分类))
    R --> A[数据传送类]
    R --> B[算术运算类]
    R --> C[逻辑运算类和移位]
    R --> D[串操作类]
    R --> E[控制转移类]
    R --> F[处理器控制类]

    A --> G[一般数据传输类]
    G --> PUSH/POP/MOV/CBW/CWD/XCHG/XLAT
    A --> H[输入输出类]
    H --> IN/OUT
    A --> I[地址传送类]
    I --> LEA/LDS/LES
    A --> J[标志传送类]
    J --> LAHF/SAHF/PUSHF/POPF

    B --> K[加]
    K --> ADD/ADC/INC
    B --> L[减]
    L --> SUB/SBB/DEC/NEG/CMP
    B --> M[乘]
    M --> MUL/IMUL
    B --> N[除]
    N --> DIV/IDIV

    C --> AND/OR/NOT/XOR/TEST/SHL/SHR/SAR/ROL/ROR/RCL/RCR
    D --> MOVS/CMPS/SCAS/LODS/STOS
    E --> JMP/CALL/RET/LOOP/LOOPE/LOOPNE/INT/INTO/IRET
    %%F --> 

