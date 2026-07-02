# Paper-Amend

论文格式修改工具。自动分析 docx 论文的格式问题并按规范修改。

## 功能

- 解析格式规范文档（Markdown / JSON / 预设）
- 分析 docx 论文的格式符合度
- 自动修改字体、页面、引用等格式问题
- 支持 GB/T 7713.2-2022 国标、APA 7th、IEEE 预设

## 安装

```bash
pip install -e .
```

## 使用

```python
from paper_amend import FormatParser, PaperAnalyzer, FormatApplier

# 1. 解析格式要求
parser = FormatParser()
spec = parser.get_preset("gbt_7713_2022")

# 2. 分析论文
analyzer = PaperAnalyzer()
result = analyzer.analyze_docx("paper.docx", spec)

# 3. 修改格式
applier = FormatApplier()
output = applier.apply_docx("paper.docx", spec, result)
```

## 结构

```
src/paper_amend/
  format_parser.py    # 解析格式规范
  format_rules.py     # 格式规则定义
  paper_analyzer.py   # 分析论文格式
  format_applier.py   # 应用格式修改
  docx_handler.py     # docx 文件处理
```

## 依赖

- Python 3.11+
- python-docx
- lxml
