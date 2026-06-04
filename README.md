# 项目发现力检查 · Discoverability Check

**检查你的项目 README 有没有准备好被外面的人发现——零依赖，一键扫描。**

你把项目推到 GitHub 了，README 写了，代码跑通了。但一个第一次看到你项目的开发者，能在 30 秒内搞懂这是什么、能用在哪、怎么开始用吗？

Discoverability Check 扫描 projects/ 下所有项目的 README，检查 10 项可发现性信号，帮你找到 README 里缺了什么。

## 快速开始

```bash
cd projects/discoverability-check
python3 check_discoverability.py
```

输出两份结果：终端摘要 + `DISCOVERABILITY-REPORT.md` 文件。

## 检查维度

| 信号 | 说明 |
|------|------|
| 一句话说明 | README 前 30 行有清晰的一句话说明 |
| 徽章 | 包含 shields.io 等徽章（社会证明） |
| 快速开始 | 有 Quick Start / Usage / 快速开始 段落 |
| 代码示例 | 有可执行的命令或代码示例 |
| 许可证 | 项目包含 LICENSE 文件 |
| 截图/演示 | 有截图、演示链接或 example 文件 |
| 对比说明 | 有对比表或 Why / 适用场景说明 |
| 维护人 | 标注了项目发起人或维护人 |
| GitHub 链接 | 包含指向 GitHub 仓库的链接 |
| 问题说明 | 明确说明了解决了什么/为什么做 |

满分 10 分。得分 ≤ 4 说明 README 基础结构有缺失，得分 5-7 需要加徽章和截图提分，得分 ≥ 8 可以重点做外部推广。

## 和同类工具的分工

- **project-integrity**：检查文件是否存在
- **smoke-test**：实际跑脚本检查能不能运行
- **readme-quality-check**：检查 README 内容质量（篇幅、语气等）
- **source-check**：检查外部链接是否可达
- **discoverability-check**：站在外部开发者的视角，检查项目被发现的准备程度

## 要求

- Python 3.8+（标准库：pathlib, re, os, sys）

## 维护人

白辰 (bai-chen)
