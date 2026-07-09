# ⚙️ Gem5 Cache Simulation — Computer Architecture Experiment

<p align="center">
  <img src="https://img.shields.io/badge/Gem5-25.1-00B4D8?style=for-the-badge&logo=arm&logoColor=white" alt="Gem5 25.1"/>
  <img src="https://img.shields.io/badge/SPEC_CPU_2006-bzip2|mcf|hmmer-FF6B35?style=for-the-badge&logo=intel&logoColor=white" alt="SPEC CPU 2006"/>
  <img src="https://img.shields.io/badge/ARM_AArch64-0091BD?style=for-the-badge&logo=arm&logoColor=white" alt="ARM AArch64"/>
  <br/>
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="MIT License"/>
  <img src="https://img.shields.io/badge/status-complete-brightgreen?style=flat-square" alt="Status"/>
</p>

<p align="center">
  <b>基于 Gem5 模拟器的缓存存储体系实验</b><br/>
  使用 SPEC CPU 2006 基准程序，系统探究 L1/L2 缓存大小、相联度及 CPU 模式对性能的影响。
</p>

---

## 🔬 实验概述

本项目使用 **Gem5 25.1.0.1** 模拟器，以 **ARM AArch64** 为指令集架构，运行 3 个 SPEC CPU 2006 基准程序（**bzip2**、**mcf**、**hmmer**），在 **9 种不同缓存配置**下进行全系统仿真，分析缓存参数对程序性能的影响。

### 实验设计

```
3 个 Benchmark × (1 基准配置 + 7 组参数对比 + 1 种 CPU 模式) = 27 组实验
```

| Benchmark | 类型 | 特点 |
|-----------|------|------|
| **401.bzip2** | 压缩/解压 | 计算密集型，大量整数运算 |
| **429.mcf** | 网络流优化 | 内存密集型，不规则访存模式 |
| **456.hmmer** | 生物序列分析 | 混合型，循环密集+少量访存 |

## 🧪 实验参数

### 缓存配置矩阵

| 参数组 | L1 I/D 大小 | L1 相联度 | L2 大小 | L2 相联度 | 说明 |
|--------|------------|----------|--------|----------|------|
| **atomic (基准)** | 32KB | 4-way | 512KB | 8-way | AtomicSimpleCPU 基线 |
| **l1_small** | **16KB** | 4-way | 512KB | 8-way | L1 减半 |
| **l1_large** | **64KB** | 4-way | 512KB | 8-way | L1 翻倍 |
| **l1_2way** | 32KB | **2-way** | 512KB | 8-way | L1 相联度降低 |
| **l1_8way** | 32KB | **8-way** | 512KB | 8-way | L1 相联度提高 |
| **l2_small** | 32KB | 4-way | **256KB** | 8-way | L2 减半 |
| **l2_large** | 32KB | 4-way | **1MB** | 8-way | L2 翻倍 |
| **l2_4way** | 32KB | 4-way | 512KB | **4-way** | L2 相联度降低 |
| **o3_baseline** | 32KB | 4-way | 512KB | 8-way | **DerivO3CPU** 乱序执行 |

### CPU 配置

| 参数 | 基准值 | 说明 |
|------|--------|------|
| CPU 类型 | AtomicSimpleCPU / DerivO3CPU | 顺序 vs 乱序执行 |
| CPU 时钟 | 1.25 GHz | 800ps 周期 |
| 系统时钟 | 1 GHz | 1000ps 周期 |
| 内存 | 256 MB | 30ns 延迟 |
| 缓存块大小 | 64 bytes | — |
| 仿真指令数 | ~26 亿条 (Atomic) / ~5 亿条 (O3) | — |

## 📊 实验结果摘要

以下为 bzip2 基准配置（atomic baseline）的缓存性能数据：

```
L1 I-cache:  miss rate = 0.0002%   (近乎完美)
L1 D-cache:  miss rate = 3.45%     (32KB, 4-way)
L2 缓存:     miss rate = 32.8%     (512KB, 8-way)
CPI:         1.069                  (每指令周期数)
```

通过对比 9 组配置可观察到：

- **L1 大小敏感性**：16KB→64KB 时，不同 benchmark 的 D-cache miss rate 变化差异显著，mcf 对 L1 大小最敏感
- **L2 相联度影响**：4-way→8-way 的 L2 miss rate 改善在不同程序间差异较大
- **Atomic vs O3**：乱序执行通过指令级并行隐藏访存延迟，使有效 CPI 显著降低
- **I-cache 稳定性**：所有配置下 I-cache miss rate 均极低（<0.01%），指令访问局部性好

> 详细实验结果见 `stats.txt` 文件（每个配置目录下包含完整统计数据）。

## 🗂️ 项目结构

```
gem5-cache-simulation/
├── 20243001057 林锋 仿真日志/       # 全部 27 组仿真结果
│   ├── bzip2_atomic/               # bzip2 × AtomicSimpleCPU 基准
│   │   ├── config.ini              # 完整 Gem5 配置参数
│   │   ├── stats.txt               # 仿真统计数据（CPI、命中率等）
│   │   └── debug.log               # 详细执行日志（仅 atomic + o3 保留）
│   ├── bzip2_l1_2way/
│   ├── bzip2_l1_8way/
│   ├── bzip2_l1_large/
│   ├── bzip2_l1_small/
│   ├── bzip2_l2_4way/
│   ├── bzip2_l2_large/
│   ├── bzip2_l2_small/
│   ├── bzip2_o3_baseline/          # bzip2 × DerivO3CPU 乱序执行
│   ├── hmmer_atomic/               # hmmer × AtomicSimpleCPU
│   ├── hmmer_l1_2way/
│   ├── hmmer_l1_8way/
│   ├── hmmer_l1_large/
│   ├── hmmer_l1_small/
│   ├── hmmer_l2_4way/
│   ├── hmmer_l2_large/
│   ├── hmmer_l2_small/
│   ├── hmmer_o3_baseline/
│   ├── mcf_atomic/                 # mcf × AtomicSimpleCPU
│   ├── mcf_l1_2way/
│   ├── mcf_l1_8way/
│   ├── mcf_l1_large/
│   ├── mcf_l1_small/
│   ├── mcf_l2_4way/
│   ├── mcf_l2_large/
│   ├── mcf_l2_small/
│   └── mcf_o3_baseline/
├── 课程设计报告截图/                # 实验过程截图
├── 完整操作教程.md                  # Gem5 环境搭建与实验操作指南
├── 操作清单.md                      # 实验操作检查清单
├── .gitignore
└── README.md
```

## 🚀 环境复现

### 前置条件

- **Ubuntu 20.04+**（推荐虚拟机或 WSL2）
- **Gem5 25.1.0.1**（[官方源码](https://github.com/gem5/gem5)）
- **ARM AArch64 交叉编译器**（用于编译 SPEC CPU 2006）
- **SPEC CPU 2006** 基准测试套件

### 快速复现步骤

```bash
# 1. 编译 Gem5
cd gem5
scons build/ARM/gem5.opt -j$(nproc)

# 2. 编译 SPEC CPU 2006 benchmark（ARM 交叉编译）
# （详见 完整操作教程.md）

# 3. 运行仿真（以 bzip2 atomic baseline 为例）
./build/ARM/gem5.opt \
  --outdir=result/bzip2_atomic \
  configs/example/se.py \
  --cpu-type=AtomicSimpleCPU \
  --caches --l2cache \
  --l1d_size=32kB --l1i_size=32kB \
  --l2_size=512kB \
  --l1d_assoc=4 --l1i_assoc=4 --l2_assoc=8 \
  --cacheline_size=64 \
  -c /path/to/bzip2 \
  -o "input.combined"
```

> 完整操作指南详见 [完整操作教程.md](完整操作教程.md)。

## 📸 实验截图

实验截图保存在 `课程设计报告截图/` 目录下，涵盖环境搭建、仿真运行、数据分析全过程。

| 阶段 | 截图 |
|------|------|
| Gem5 编译 & 环境 | `3.1.1.png` ~ `3.1.2(4).png` |
| SPEC CPU 2006 编译 | `3.1.3(1-2).png` |
| 仿真运行过程 | `3.1.4(1-6).png` |
| Atomic vs O3 对比 | `3.2(1-5).png` |

## 📚 设计文档

项目包含完整的实验设计文档，覆盖从需求分析到结果分析的 6 个阶段：

| 阶段 | 文件 | 内容 |
|------|------|------|
| 需求分析 | [完整操作教程.md](完整操作教程.md) | 实验目的、环境搭建、操作步骤 |
| 实验设计 | [操作清单.md](操作清单.md) | 详细实验操作检查清单 |
| 数据分析 | `stats.txt` | 各组实验的完整统计数据 |

## 📄 许可证

本项目采用 MIT 许可证。

---

<p align="center">
  <sub>计算机组成原理课程设计 · 海南大学 · 基于 Gem5 的缓存存储体系实验</sub>
</p>
