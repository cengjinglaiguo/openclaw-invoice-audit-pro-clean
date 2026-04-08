---
name: invoice-audit-pro
description: 发票报销自动审计与精准剔除技能。支持发票台账提取、数学级核对总额，并能对混合类超市发票进行非合规科目（如日用品、预付卡、家电等）的外科手术式精准剥离。
description_en: Automated invoice reimbursement audit and precision exclusion skill. Supports ledger extraction, mathematical total verification, and surgical stripping of non-compliant items.
---

# 发票报销自动审计技能 (Invoice Audit Pro)

本技能封装了发票处理的“四步走审计战略”，确保生成的报销台账 100% 账务平衡，并实现非合规项的精准剔除。
This skill encapsulates a "Four-Step Audit Strategy" for invoice processing, ensuring 100% financial balance in reimbursement ledgers.

## 第一步：环境隔离与基础数据获取 (Step 1: Environment Isolation & Data Acquisition)

发票等本地文件往往存在于沙箱受限目录。
1. **授权与移动 (Authorization)**：提示用户授权，将 PDF 发票移动到 OpenClaw 允许的目录（如 `media/invoices/`）。
2. **虚拟环境 (Venv)**：发票处理如需依赖第三方 Python 包，必须在工作区就地创建虚拟环境 (`python3 -m venv .venv`)。

## 第二步：总额核对（数学绝对正确）(Step 2: Total Verification)

* 使用 `pdfplumber` 等工具提取所有 PDF 的 `价税合计`。
* 确立“总账基石” (Grand Total)，后续各项总和与之差额必须为 0.00。

## 第三步：台账建立与初步分类 (Step 3: Ledger Creation & Classification)

借助原生 `pdf` 工具（多模态视觉模型）提取具体的明细。
1. **分批处理 (Batching)**：按每批最多 5-10 张 PDF 的节奏调用工具。
2. **提取字段 (Extraction)**：输出 `文件名`、`开票方`、`价税合计`、`发票明细`。
3. **初步归类 (Classification)**：划分为交通费、餐饮费、超市食品、剔除项等。

## 第四步：非合规项二次脱水（外科手术剥离）(Step 4: Secondary Dehydration)

对于包含长串明细的“混合小票”（如 [DEMO_SUPERMARKET] 购物小票），必须执行二次脱水审计：
1. **精准定位 (Precision Targeting)**：重新阅读混合小票，仅提取非食品类明细（如纸巾、家电、文具等）。
2. **生成违禁清单 (Prohibited List)**：将非合规明细及金额列成表格。
3. **洗账与轧平 (Balancing)**：从总类目中扣除杂质金额。
4. **最终校验 (Final Validation)**：加和必须等于第二步的“总账基石”。

## 第五步：生成交付报表 (Step 5: Generate Delivery Report)

根据用户需求，生成最终的审计报表。支持以下多种格式（用户可选）：
Based on user preference, generate the final audit report in one of the following formats:

1. **飞书云文档 (Feishu Doc)**：默认选项，使用 `feishu_doc` 工具生成在线协同文档。
   (Default) Use the `feishu_doc` tool to generate an online collaborative document.
2. **Excel 表格 (.xlsx)**：使用 Python (如 `pandas` 或 `openpyxl`) 导出结构化的财务台账。
   Export structured financial ledger data using Python (e.g., `pandas` or `openpyxl`).
3. **Word 文档 (.docx)**：生成带排版的正式审计文字报告。
   Generate a formatted, formal text-based audit report.
4. **PDF 报告 (.pdf)**：将最终报告生成或转换为不可篡改的 PDF 格式用于存档。
   Generate or convert the final report into a tamper-proof PDF for archiving.

无论选择哪种格式，报表内容必须包含：
Regardless of the format chosen, the report MUST include:
- **总账概览 (Executive Summary)**：总额、合规金额、剔除金额、差额校验 0.00。
- **分类明细 (Itemized Breakdown)**：分门别类列出发票清单。
- **剔除项凭证 (Exclusion Evidence)**：重点列出剥离出的具体违禁品名称与金额。
