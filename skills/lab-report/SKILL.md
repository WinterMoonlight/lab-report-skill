---
name: lab-report
description: >-
  Generate physics lab reports (实验报告) for university-level courses. Use this skill whenever the user asks to write, complete, or generate a physics experiment report, lab report, or 实验报告. Covers both the preview/preparation section (实验预习) and the data processing/results section (数据处理). Triggers on keywords like "实验报告", "lab report", "物理实验", "数据处理", "实验预习", "实验数据", "拟合", "作图". This skill outputs reports as .docx or LaTeX-rendered PDF with clear formulas, and saves plots to a figures folder for printing.
---

# Physics Lab Report Skill

Generate complete physics experiment reports following the standard university template. The report has two main parts that can be generated independently or together.

## Workflow

### Step 1: Determine scope

Ask the user which part(s) to generate:

- **Preview (预习部分)**: From the beginning through "主要实验步骤"
- **Data Processing (数据处理部分)**: From "实验数据" through "数据处理及实验结果"
- **Both**: Complete report

If the user provides both experiment principles and raw data, offer to generate both parts.

### Step 2: Locate experiment materials

Search the project folder for experiment-related files. Common patterns:

- **Principles (实验原理)**: Look for files/folders named "实验原理", "原理", "principles", or containing experiment theory content
- **Data (实验数据)**: Look for files/folders named "实验数据", "数据", "data", or containing measurement data
- **Reference report**: Look for any existing completed report as a style reference

If materials are not found, ask the user whether to provide them or search online.

### Step 3: Generate Markdown draft

**CRITICAL: Before generating the final document, ALWAYS create a complete Markdown draft first.**

1. Write the full report content as a `.md` file (e.g., `实验报告-XX实验.md`)
2. Include all sections, formulas (using LaTeX math notation), tables, and placeholders for images
3. Save it to the project folder
4. This markdown file serves as the single source of truth for the final output

The markdown draft allows you to review and iterate on content before committing to the final formatted document.

### Step 4: Ask about discussion questions (问题讨论)

Before finalizing the report, ALWAYS ask the user:

> "问题讨论部分有思考题吗？如果有，请提供题目，我来帮你作答。如果没有，我会先留一个占位符。"

- If the user provides questions, answer them based on the experiment principles and results
- If no questions yet, leave a placeholder: "待老师布置问题后填写"

### Step 5: Report Verification (报告校核)

After generating the markdown draft, perform a thorough self-review before producing the final document. Check the following:

**Formula and Calculation Verification (公式与计算校核):**
- Verify all formulas are physically correct and match the experiment principles
- Check that numerical calculations match the reported results (spot-check key values)
- Confirm units are consistent throughout (no mixing of °C and K without conversion)
- Verify significant figures are consistent with measurement precision
- Ensure fitting parameters (slope, intercept, R²) are correctly reported

**Logic and Consistency Check (逻辑一致性检查):**
- Data in "实验数据" section matches what is used in "数据处理"
- Calculated values are physically reasonable (e.g., resistance is positive, temperatures are in expected range)
- Fitting results make sense given the physical model (e.g., NTC resistance should decrease with temperature)
- Error/uncertainty values are reasonable (not negative, not absurdly large or small)
- If standard values exist, the relative error should be within a plausible range for the experiment

**Structural Integrity (结构性检查):**
- All required sections are present and in correct order
- No placeholder text or incomplete sections remain (except the discussion section if user has no questions)
- Tables are properly formatted with headers, units, and data alignment
- Figure references in text match actual figure filenames
- The report flows logically from principles → data → processing → results → analysis

**Formula Rendering Check (公式渲染检查):**
- Every formula uses rendered notation, not plain text
- Greek letters, superscripts, subscripts display correctly
- No broken or garbled symbols

If any issues are found, fix the markdown draft first, then regenerate the final document. Report the corrections made to the user.

### Step 6: Generate final document

Based on the verified markdown draft, generate the final document.

---

## Report Template Structure

```
中国地质大学（武汉）大学物理与实验教学中心
实 验 报 告

姓    名  ______________
班    号  ______________
学    号  ______________
日    期  ______________
课程名称  ______________
指导老师  ______________
实验项目  [实验名称]
成    绩  ______________

一、实验目的
[Numbered list of objectives]

二、实验主要仪器设备
[List of equipment with model numbers and quantities]

三、实验原理
[Theory, formulas, circuit diagrams, apparatus diagrams]

四、主要实验步骤
[Numbered steps with key points and precautions]

五、实验数据
[Tables with units and significant figures]

六、数据处理及实验结果
[Calculations, fitting results, plots]

七、结果分析及问题讨论
[Analysis or placeholder for teacher-assigned questions]

评阅教师：______________    日期：______________
```

---

## Report Standards (报告规范)

These rules apply to ALL sections of the report. Follow them strictly when generating both preview and data processing content.

### Formula and Symbol Rendering (公式与符号渲染)

Every physical quantity, variable, unit, and mathematical expression must use proper rendered notation — not plain text approximations.

**For LaTeX output:** Use standard LaTeX math mode:
- Inline: `$R_t = R_0(1 + \alpha t)$`
- Display: `$$\frac{R_1}{R_2} = \frac{R_t}{R_x}$$`

**For docx output:** Use the docx skill's formatting capabilities:
- Superscripts/subscripts: use proper XML markup (not ^ or _ characters)
- Greek letters: use actual Unicode characters (α, β, γ, Δ, Ω, etc.)
- Fractions: use proper fraction notation or the division slash (⁄)
- Special symbols: use Unicode (≈, ≥, ≤, ×, ·, √, ∞, etc.)

**Never do this:**
- `Rt = R0(1 + αt)` as plain text — use rendered formula instead
- `R^2` or `R_0` with caret/underscore — use proper superscript/subscript
- `sqrt(x)` — use √ symbol or rendered radical
- `pi` — use π symbol
- `delta_x` — use Δx with proper subscript

**Always do this:**
- Render every formula visually, whether in LaTeX math mode or docx formatted text
- Ensure Greek letters, superscripts, subscripts, fractions, and radicals are all properly rendered
- Check that units are also properly formatted (e.g., Ω, °C, V, A, m/s²)

### Significant Figures and Data Rounding (有效数字与数值取舍)

**After calculation with error (有误差时):**
- Error itself: keep only 1 or 2 significant figures
- Measured value: the last digit must align with the last digit of the error
- Example: g = 981.2 ± 0.8 cm/s² (error has 1 sig fig, value aligns to same decimal place)

**After calculation without error (无误差时，粗略判断):**

Addition/subtraction:
- Result keeps the same number of decimal places as the operand with the fewest decimal places
- Example: 126.7 + 35.05 + 76.213 + 0.16 = 238.1

Multiplication/division:
- Result keeps the same number of significant figures as the operand with the fewest significant figures
- Exception: if the leading digit is 8 or 9, count it as one extra digit (e.g., 9.81 × 16.24 = 159.3, treated as 4 sig figs)

**Rounding convention (数值取舍): "4舍6入5凑偶" (round half to even)**
- If discarded part < 0.5 of the last kept digit's unit: round down
- If discarded part > 0.5: round up
- If discarded part = exactly 0.5: round to even (keep digit unchanged if even, round up if odd)

**Multi-step calculations (多步运算):**
- Keep one extra digit during intermediate steps to avoid cumulative rounding error
- Apply final rounding only at the last step

**Special notes:**
- Pure constants in formulas (e.g., 1/4, π) do not affect the significant figure count of the result
- In logarithmic operations, the characteristic (integer part) does not count as a significant figure

**Implementation:** When processing data programmatically, use `numpy` with appropriate precision. For final reporting, apply these rounding rules to the output values. Do NOT round intermediate calculations.

---

## Preview Section Guidelines (预习部分)

When generating the preview (sections 1-4):

1. **实验目的**: Extract 3-5 clear learning objectives from the experiment principles. Use numbered list format.

2. **实验主要仪器设备**: List all equipment with model numbers, quantities, and key specifications. Follow the format: "仪器名称（型号，数量）".

3. **实验原理**: This is the most important section for preview.
   - Explain the physical principles clearly
   - Include all key formulas with proper notation (see Report Standards above)
   - Describe circuit diagrams, optical paths, or apparatus setups
   - If multiple sub-experiments share one report, organize by sub-experiment with clear headings

4. **主要实验步骤**: Write practical, actionable steps.
   - Include key precautions and critical points
   - Number each major step
   - Use sub-steps (①②③) for details within each step

---

## Data Processing Guidelines (数据处理部分)

When generating data processing (sections 5-7):

### Data Tables (实验数据)

- Present data in clear tables with proper units
- Note significant figures consistent with measurements (see Report Standards above)
- If multiple datasets exist, use separate tables with labels (表1, 表2, ...)

### Data Processing (数据处理及实验结果)

**CRITICAL: Use library functions for all calculations. Never guess or approximate.**

- Use `numpy` for array operations and basic statistics
- Use `scipy.optimize.curve_fit` or `numpy.polyfit` for curve fitting
- Use `scipy.stats.linregress` for linear regression with R² calculation
- Show the fitting formula, parameters, and R² value

For each sub-experiment:
1. State the fitting model (e.g., Rt = a + b·t)
2. Perform the fit using library functions
3. Report parameters with appropriate units and precision
4. Report R² (correlation coefficient)
5. Compare with theoretical/standard values if available
6. Calculate relative errors

### Error Analysis and Uncertainty Analysis (误差分析与不确定度分析)

This section is essential for physics lab reports. Determine which type of analysis is needed based on the experiment.

**CRITICAL: All error and uncertainty calculations MUST use library functions (numpy, scipy, uncertainties package) or be computed programmatically. Never estimate, round manually, or guess values.**

**Error Analysis (误差分析)** — when standard/theoretical values are known:
- Calculate absolute error: Δx = x_measured - x_standard
- Calculate relative error: E_r = |Δx| / x_standard × 100%
- Discuss sources of systematic and random errors
- Compare measured results with standard values and explain deviations
- Present results in a summary table if multiple quantities are measured

**Uncertainty Analysis (不确定度分析)** — for evaluating measurement reliability:

Type A uncertainty (statistical):
- Standard deviation: s = sqrt(Σ(x_i - x̄)² / (n-1))
- Standard uncertainty: u_A = s / sqrt(n)

Type B uncertainty (instrumental):
- Read from instrument specifications or minimum scale
- u_B = Δ_inst / sqrt(3) for uniform distribution, or Δ_inst for normal distribution

Combined standard uncertainty:
- For independent measurements: u_c = sqrt(u_A² + u_B²)
- For indirect measurements f(x1, x2, ...), propagate using partial derivatives:
  u_c(f) = sqrt(Σ(∂f/∂x_i)² · u²(x_i))

Expanded uncertainty:
- U = k · u_c, where k is the coverage factor (typically k=2 for ~95% confidence)

**When reporting final results, always use the format:**
x = x̄ ± U (单位), k = 2

**Propagation of uncertainty formulas** — common cases:
- Sum/difference: u(x+y) = sqrt(u²(x) + u²(y))
- Product: u(xy)/xy = sqrt((u(x)/x)² + (u(y)/y)²)
- Power: u(x^n)/|x^n| = |n| · u(x)/|x|
- Logarithm: u(ln x) = u(x)/|x|

**Recommended tools:**
- Use `uncertainties` Python package for automatic error propagation (`ufloat`, `nominal_value`, `std_dev`)
- Use `numpy` for standard deviation and statistical calculations
- Use `scipy.stats` for confidence intervals and distributions
- If `uncertainties` package is not available, implement propagation formulas programmatically with numpy — do NOT calculate by hand

Include uncertainty propagation calculations in the data processing section when the experiment requires indirect measurements.

### Plotting

**Use the nature-figure skill or matplotlib for all plots.**

When plots are needed:
1. Save all plot images to a `配图/` folder in the project directory
2. Name files clearly: `图1-PT100温度特性.png`, `图2-NTC热敏电阻特性.png`, etc.
3. Use matplotlib with Chinese font support (SimHei or Microsoft YaHei)
4. Include axis labels with units, title, legend, and grid
5. For fitted curves, show both data points and fitted line
6. Export at 300 DPI for print quality

**Plot requirements:**
- Chinese labels and titles (use `plt.rcParams['font.sans-serif'] = ['SimHei']`)
- Clear axis labels with units (e.g., "温度 t (°C)", "电阻 Rt (Ω)")
- Data points as markers, fitted lines as solid curves
- R² and fitting equation displayed on the plot
- Legend if multiple datasets
- Grid for readability

### Results Summary

If multiple sub-experiments exist, include a summary table:

| 实验项目 | 拟合公式 | 温度系数/材料常数 | R² |
|---------|---------|-----------------|-----|
| ...     | ...     | ...             | ... |

---

## Output Format

### Option 1: LaTeX PDF (Preferred)

The default output should be a LaTeX-rendered PDF, which provides the best formula rendering quality.

**LaTeX workflow:**
1. Generate a `.tex` file from the verified markdown draft
2. Use `xelatex` for Chinese support (compile twice for cross-references)
3. Include essential packages: `ctex`, `amsmath`, `amssymb`, `graphicx`, `booktabs`, `geometry`
4. Embed plots from `配图/` folder using `\includegraphics`
5. Compile to PDF and verify the output

**Essential LaTeX preamble:**
```latex
\documentclass[12pt,a4paper]{article}
\usepackage{ctex}
\usepackage{amsmath, amssymb}
\usepackage{graphicx}
\usepackage{booktabs}
\usepackage[margin=2.5cm]{geometry}
```

### Option 2: Word Document (.docx)

If the user explicitly requests .docx:
- Use the `docx` skill to create a properly formatted .docx file
- Follow the template layout exactly
- Use proper Chinese formatting
- Embed plots as images
- Set appropriate margins and fonts

---

## Important Notes

- **Language**: All report content must be in Chinese
- **Formulas**: Follow the Report Standards section for formula rendering and significant figures
- **Data fitting**: ALWAYS use library functions (numpy/scipy), never estimate by eye
- **Plots**: Save to `配图/` folder with descriptive Chinese filenames for printing
- **Multiple sub-experiments**: If one report covers multiple experiments, organize clearly with sub-headings but keep everything in one document
- **Teacher-assigned questions**: Leave a placeholder in "结果分析及问题讨论" if no questions are provided yet

---

## Error Handling

- If experiment data is missing: ask user to provide it
- If principles are unclear: ask user whether to search online
- If plotting libraries are unavailable: inform user and provide installation commands
- If the template format is ambiguous: reference the sample report in the project folder
