# Tesla V100 部署实战指南 (V100 Survival Guide)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GPU: Tesla V100](https://img.shields.io/badge/GPU-Tesla%20V100-green.svg)](https://www.nvidia.com/en-us/data-center/tesla-v100/)

这是一个专门为 **NVIDIA Tesla V100 SXM2** (及改 PCIE 版) 显卡用户准备的实战经验总结库。

虽然 V100 已经逐渐退出了主流视野（不支持 FlashAttention, BF16 等），但凭借其极高的性价比、强悍的显存带宽以及 NVLink 的多卡互联优势，它依然是 **低预算游戏玩家** 和 **个人 AI 开发者** 的绝佳选择。

## 📖 核心文档

- **[V100 部署实战经验总结](V100显卡使用经验.md)**: 包含硬件选购避坑、散热改建、驱动/CUDA 安装、以及 llama.cpp / vLLM 推理部署。

## 🎯 我们的目标

- **避坑指南**：汇总 SXM2 转 PCIE 的硬件兼容性、供电安全、暴力风扇/水冷散热方案。
- **双重需求满足**：同时针对 **Windows 游戏串流输出** 和 **Linux AI 模型推理** 提供实战教程。
- **软件优化**：针对 V100 (SM 7.0) 架构的特定编译优化，让“过气卡”发挥余热。
- **社区互助**：提供最接地气的“人话”教程，减少理论，强调实操。

## 🚀 快速导航

1. **[为什么选 V100 SXM2?](V100显卡使用经验.md#0-tesla-v100-sxm2-显卡入坑指南)**
2. **[硬件改建与 BIOS 设置](V100显卡使用经验.md#1-硬件准备与环境要求)**
3. **[驱动与 CUDA 环境搭建](V100显卡使用经验.md#2-驱动与-cuda-环境)**
4. **[推理框架选型与部署](V100显卡使用经验.md#3-推理框架选型与部署)**

## 🤝 参与贡献

我们非常欢迎大家提交 PR 或 Issue 来完善文档：
- 分享你的散热方案。
- 提供不同模型在 V100 上的推理速度。
- 修正文档中的错误。

详情请参考 **[CONTRIBUTING.md](CONTRIBUTING.md)**。

## 📄 开源协议

本项目采用 **MIT License**。

---
> “老兵不死，只是慢慢凋零。” —— 让我们通过软件优化，让 V100 再次伟大的！
