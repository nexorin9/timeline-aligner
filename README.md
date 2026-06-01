# 病历时间线对齐器

将 HIS 医嘱、电子病历病程记录、护理记录三套系统的同一住院事件时间线自动对齐，标出断点和矛盾点，生成时间线对照表。可选 LLM 生成差异叙事摘要。

## 功能特性

- 三系统数据自动解析（HIS 医嘱、电子病历、护理记录）
- 基于住院 ID 和时间窗口的事件匹配
- 时间线自动构建与排序
- 断点检测（默认 2 小时阈值）
- 矛盾检测（时序不一致、时间倒置）
- 多格式输出：Table / CSV / HTML
- 可选 LLM 叙事模块（stub 模式，无需 API Key）

## 项目架构

```
timeline-aligner/
├── data/                    # 示例数据目录
├── src/
│   ├── data_adapter/       # 数据适配层（解析器）
│   ├── engine/              # 业务引擎层（时间线构建、检测器）
│   └── output/              # 输出层（报告、导出）
├── tests/                   # 单元测试
├── tools/                   # 工具脚本
├── README.md
├── requirements.txt
├── pyproject.toml
├── config.yaml.example
└── buymeacoffee.png
```

## 安装

```bash
pip install -r requirements.txt
```

## 使用示例

```bash
# 生成示例数据
python -m tools.generate_sample_data

# 运行时间线对齐（表格输出）
python -m src.cli \
  --his data/sample_his_orders.csv \
  --emr data/sample_emr_records.csv \
  --nursing data/sample_nursing_records.csv \
  --format table

# CSV 导出
python -m src.cli \
  --his data/sample_his_orders.csv \
  --emr data/sample_emr_records.csv \
  --nursing data/sample_nursing_records.csv \
  --format csv \
  --output-dir output

# 自定义断点阈值（分钟）
python -m src.cli \
  --his data/sample_his_orders.csv \
  --emr data/sample_emr_records.csv \
  --nursing data/sample_nursing_records.csv \
  --threshold 60 \
  --format table
```

## 输出格式

| 格式 | 说明 |
|------|------|
| table | Rich 彩色表格，控制台输出 |
| csv | 三个 CSV 文件：时间线、断点、矛盾 |
| html | 完整 HTML 报告，支持筛选 |

## 配置说明

参考 `config.yaml.example`：

- `time_window_minutes`：时间窗口滑动匹配，默认 30 分钟
- `gap_threshold_minutes`：断点检测阈值，默认 120 分钟
- `default_format`：默认输出格式
- `enable_llm_narrator`：启用 LLM 叙事（需配置 API Key）

## 核心模块

- **data_adapter**：数据解析层，支持 HIS/EMR/护理记录三种格式
- **engine**：业务引擎，包含时间线构建器、断点检测器、矛盾检测器
- **output**：输出层，支持 Rich Table、CSV、HTML 报告

## License

MIT

---

## 支持作者

如果您觉得这个项目对您有帮助，欢迎打赏支持！
Wechat:gdgdmp
![Buy Me a Coffee](buymeacoffee.png)

**Buy me a coffee (crypto)**

| 币种 | 地址 |
|------|------|
| BTC | `bc1qc0f5tv577z7yt59tw8sqaq3tey98xehy32frzd` |
| ETH / USDT | `0x3b7b6c47491e4778157f0756102f134d05070704` |
| SOL | `6Xuk373zc6x6XWcAAcqvbWW92zabJdCmN3CSwpsVM6sd` |