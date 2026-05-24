# lab-report-skill

一个用于生成中国地质大学（武汉）的大学物理实验报告的 [Claude Code](https://claude.ai/code) Skill，支持 LaTeX PDF 和 Word 文档输出。

## 功能

- **实验预习**：实验目的、仪器设备、实验原理、实验步骤
- **数据处理**：数据表格、曲线拟合、误差分析、不确定度分析
- **公式渲染**：LaTeX 数学模式，支持所有希腊字母、上下标、分式、根式
- **自动校核**：生成前校验公式正确性、有效数字、逻辑一致性
- **高质量绑图**：matplotlib 绑制，中文标注，300 DPI

## 安装

```bash
git clone https://github.com/WinterMoonlight/lab-report-skill.git
claude skills add ./lab-report-skill/skills/lab-report
```

### Python 依赖

```bash
pip install numpy scipy matplotlib
```

可选：

```bash
pip install python-docx    # .docx 输出
pip install uncertainties  # 不确定度传播计算
```

生成 LaTeX PDF 需安装 TeX Live（含 XeLaTeX + ctex）。

## 使用

在 Claude Code 中用自然语言触发：

```
帮我生成一份惠斯通电桥的实验报告
```

```
根据实验数据帮我处理PT100和NTC热敏电阻的数据
```

触发关键词：`实验报告`、`lab report`、`物理实验`、`数据处理`、`实验预习`、`拟合`

## 报告模板

```
中国地质大学（武汉）大学物理与实验教学中心
实 验 报 告

一、实验目的
二、实验主要仪器设备
三、实验原理
四、主要实验步骤
五、实验数据
六、数据处理及实验结果
七、结果分析及问题讨论
```

## License

MIT
