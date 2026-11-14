# 半导体来源抽样复核

生成时间：2026-11-15 07:32:46 +08:00。以下条目仅供人工判断来源是否真正支持对应陈述。

| 节点 | 来源等级 | 来源 | supports | 人工结论 |
|---|---|---|---|---|
| `duv-to-euv-lithography` · 从浸没式DUV到EUV | `primary` | [Light and lasers — Lithography principles](https://www.asml.com/en/technology/lithography-principles/light-and-lasers) | 支持ArF DUV使用193纳米光，而EUV使用13.5纳米光以推进更小图形。 | 待核对 |
| `front-end-wafer-fabrication-cycle` · 前道晶圆制造循环 | `other` | [How are microchips made?](https://www.imec-int.com/en/what-we-offer/semiconductor-education-and-workforce-development/microchips/how-are-microchips-made) | 支持晶圆通过反复沉积、光刻、刻蚀和掺杂构造晶体管与金属互连；这些步骤会重复数百次。 | 待核对 |
| `constant-field-scaling` · 恒定电场缩放 | `review` | [A 30 Year Retrospective on Dennard's MOSFET Scaling Paper](https://ieeexplore.ieee.org/document/4785534) | 支持恒定电场缩放通过协同调整器件尺寸和电压，追求密度、速度及功耗的同步改进。 | 待核对 |
| `front-end-wafer-fabrication-cycle` · 前道晶圆制造循环 | `other` | [Stage 3: Front-end Manufacturing](https://www.semiconductors.org/semiconductors-101/how-are-semiconductors-made/stage-3-front-end-manufacturing/) | 支持前道制造把芯片设计加工到原始晶圆，并反复执行氧化、光刻、掺杂、薄膜沉积、刻蚀、平坦化与量测等步骤。 | 待核对 |
| `domain-specific-accelerators` · 从通用计算到专用加速 | `primary` | [In-Datacenter Performance Analysis of a Tensor Processing Unit](https://research.google/pubs/in-datacenter-performance-analysis-of-a-tensor-processing-unit/) | 支持TPU以定制矩阵乘单元和片上存储加速神经网络推理，体现领域专用硬件的能效路径。 | 待核对 |
| `eda-fabless-foundry` · 设计自动化与产业分工 | `primary` | [Everything to Know about Dedicated Foundries](https://www.tsmc.com/english/aboutTSMC/dc_infographics_foundry) | 支持专用晶圆代工降低无厂设计公司的进入门槛，并推动设计与制造分工。 | 待核对 |
| `three-dimensional-integration-thermal-limit` · 3D异构集成的热管理 | `review` | [Thermal management of 3-D heterogeneously integrated microelectronics: challenges and future research directions](https://www.nature.com/articles/s44172-026-00590-y) | 支持3D异构集成提升功能与集成密度，但紧凑垂直堆叠会造成非均匀功率密度、热点及收窄的散热路径，进而损害可靠性、寿命与性能。 | 待核对 |
| `planar-mass-manufacturing` · 把芯片稳定地批量制造 | `other` | [Invention of the Planar Manufacturing Process](https://www.computerhistory.org/siliconengine/invention-of-the-planar-manufacturing-process/) | 支持平面工艺以氧化层保护p-n结、降低漏电，并允许从晶圆一侧制造集成元件。 | 待核对 |
| `subnanometer-interconnect-control` · 亚纳米器件与互连控制 | `review` | [CMOS scaling beyond FinFET towards sub-1nm](https://www.imec-int.com/en/expertise/cmos-advanced/compute/cmos-scaling) | 支持FinFET之后需要GAA纳米片、forksheet、CFET及新材料协同推进标准单元和互连缩放。 | 待核对 |
| `chiplets-and-gaa` · Chiplet与GAA并行推进 | `primary` | [Intel 18A RibbonFET](https://www.intel.com/content/www/us/en/foundry/process/18a.html) | 支持GAA以栅极完全包围沟道，改善短沟道静电控制并延续FinFET之后的缩放。 | 待核对 |
