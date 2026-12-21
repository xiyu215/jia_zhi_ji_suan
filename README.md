# jia_zhi_ji_suan

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

强化学习**折扣回报（Discounted Return）**的数值验证脚本：假设智能体右侧是墙且不断向右移动（第一步获得 `+1`，此后每步撞墙获得 `-1`，折扣因子 $\gamma = 0.9$），通过累加 $10^7$ 项几何级数验证长期回报收敛到固定值。

## 内容说明

单文件 `1.py` 计算以下级数和：

$$V = 1 - \sum_{i=1}^{10^7} 0.9^i = 1 - 0.9 - 0.9^2 - 0.9^3 - \cdots$$

理论上当步数趋于无穷时，等比级数之和为 $\frac{0.9}{1 - 0.9} = 9$，因此回报最终收敛至 $V = 1 - 9 = -8$。

## 运行

仅依赖 Python 标准库，直接执行：

```bash
python 1.py
```
