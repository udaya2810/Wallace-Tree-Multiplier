# Wallace Tree Multiplier – CMOS and NMOS-Only Design

## 📌 Project Overview

This project focuses on the design and analysis of a Wallace Tree Multiplier using CMOS and NMOS-only logic implementations. The design explores efficient multiplication architecture and compares the two implementations in terms of area, power consumption and propagation delay using Cadence tools.

## 🎯 Objectives

- Design a Wallace Tree Multiplier architecture.
- Implement the design using CMOS and NMOS-only logic.
- Reduce partial products using full adders and half adders.
- Analyze circuit performance using Cadence tools.
- Compare area, average power and propagation delay.

## ⚙️ Design Methodology

The Wallace Tree Multiplier performs binary multiplication by generating partial products and reducing them through multiple stages.

1. Generate partial products.
2. Arrange partial products according to their bit positions.
3. Use full adders and half adders to reduce the partial products.
4. Generate the final product using a carry-propagate adder.
5. Implement and analyze the design using CMOS and NMOS-only logic.

## 🧰 Tools and Technologies

- Cadence Virtuoso
- CMOS and NMOS-only logic design
- Digital IC Design
- Circuit simulation and analysis

## 📊 Performance Comparison

The following are the reported simulation and layout results from this project.

| Parameter | CMOS | NMOS-only |
|---|---:|---:|
| Area (µm²) | 1540 | 699.26 |
| Delay (ns) | 11.160 | 8.07 |
| Average Power (mW) | 0.3737 | 0.00023 |

### Key Observations

- The NMOS-only implementation occupies less layout area.
- The NMOS-only implementation shows lower reported propagation delay.
- The reported average power is lower for the NMOS-only implementation.
- CMOS provides full voltage swing and better noise margins, while NMOS-only logic has logic-level and static-power limitations.

*Note: Results are based on the project measurements and should be interpreted under the corresponding simulation conditions.*

## 📈 Applications

- Digital signal processing
- Arithmetic logic units (ALUs)
- High-speed digital arithmetic circuits
- VLSI processor architectures
- Digital multiplication systems

## 📚 Learning Outcomes

- Understanding Wallace Tree multiplication.
- Practical exposure to CMOS and NMOS-only circuit design.
- Experience with Cadence design and simulation tools.
- Performance analysis of VLSI circuits.
- Understanding area, power and delay trade-offs.

## 👩‍💻 Author

**Udayalakshmi Kolusu**

B.Tech – Electronics and Communication Engineering  
Aditya University

[GitHub](https://github.com/udaya2810) | [LinkedIn](https://www.linkedin.com/in/udayalakshmi-kolusu-67a492333/)

---

⭐ If you find this project interesting, feel free to explore the repository!
