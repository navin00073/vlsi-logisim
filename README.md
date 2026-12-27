<p align="center"><img src="banner.svg" alt="VLSI Logisim banner" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/Tool-Logisim-8b5cf6?style=for-the-badge">
<img src="https://img.shields.io/badge/Domain-VLSI-ec4899?style=for-the-badge">
<img src="https://img.shields.io/badge/Gates-6-06b6d4?style=for-the-badge">
<img src="https://img.shields.io/badge/Circuit-Half%20Adder-22c55e?style=for-the-badge">
</p>

## 🚀 About
Basic digital logic built and simulated in **Logisim**: AND, OR, NOT, NAND, NOR, XOR and a Half Adder.

## 🧭 VLSI Design Flow
```mermaid
flowchart TD
    A[Specification] --> B[Architecture]
    B --> C[RTL Design]
    C --> D[Verification]
    D --> E[Synthesis]
    E --> F[Physical Design]
    F --> G[Timing and Power]
    G --> H[Fabrication]
    H --> I[Testing]
    classDef a fill:#8b5cf6,color:#fff
    classDef b fill:#ec4899,color:#fff
    classDef c fill:#06b6d4,color:#000
    classDef d fill:#22c55e,color:#000
    class A,B a
    class C,D b
    class E,F c
    class G,H,I d
```

## 🔢 Truth Table
| A | B | AND | OR | NAND | NOR | XOR |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 🔴 | 🔴 | 🟢 | 🟢 | 🔴 |
| 0 | 1 | 🔴 | 🟢 | 🟢 | 🔴 | 🟢 |
| 1 | 0 | 🔴 | 🟢 | 🟢 | 🔴 | 🟢 |
| 1 | 1 | 🟢 | 🟢 | 🔴 | 🔴 | 🔴 |

🟢 = 1 &nbsp; 🔴 = 0 &nbsp; | &nbsp; **NOT:** 0 → 1, 1 → 0

## ➕ Half Adder
`Sum = A XOR B` &nbsp; `Carry = A AND B`

| A | B | Sum | Carry |
|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

## 📸 Simulation Gallery
### 01 · AND
<img src="01_AND.png" alt="01_AND" width="700">

### 02 · OR
<img src="02_OR.png" alt="02_OR" width="700">

### 03 · NOT
<img src="03_NOT.png" alt="03_NOT" width="700">

### 04 · NAND
<img src="04_NAND.png" alt="04_NAND" width="700">

### 05 · NOR
<img src="05_NOR.png" alt="05_NOR" width="700">

### 06 · XOR
<img src="06_XOR.png" alt="06_XOR" width="700">

### 07 · HalfAdder
<img src="07_HalfAdder.png" alt="07_HalfAdder" width="700">

### 08 · HalfAdder
<img src="08_HalfAdder.png" alt="08_HalfAdder" width="700">

---
<p align="center"><b>Designed by Navin</b> ⚡</p>
