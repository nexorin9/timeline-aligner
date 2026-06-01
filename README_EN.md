# Medical Record Timeline Aligner

Automatically aligns timelines of the same inpatient event across three systems: HIS orders, EMR progress notes, and nursing records. Highlights breakpoints and contradictions, generates a timeline comparison table. Optional LLM-generated narrative summary.

## Features

- Automatic parsing of three system data sources (HIS orders, EMR, nursing records)
- Event matching based on inpatient ID and time window
- Automatic timeline construction and sorting
- Breakpoint detection (default 2-hour threshold)
- Contradiction detection (sequence inconsistency, time reversal)
- Multi-format output: Table / CSV / HTML
- Optional LLM narrative module (stub mode, no API Key required)

## Project Structure

```
timeline-aligner/
├── data/                    # Sample data directory
├── src/
│   ├── data_adapter/       # Data adapter layer (parsers)
│   ├── engine/              # Business engine layer (timeline builder, detectors)
│   └── output/              # Output layer (reports, export)
├── tests/                   # Unit tests
├── tools/                   # Utility scripts
├── README.md
├── requirements.txt
├── pyproject.toml
├── config.yaml.example
└── buymeacoffee.png
```

## Installation

```bash
pip install -r requirements.txt
```

## Usage Examples

```bash
# Generate sample data
python -m tools.generate_sample_data

# Run timeline alignment (table output)
python -m src.cli \
  --his data/sample_his_orders.csv \
  --emr data/sample_emr_records.csv \
  --nursing data/sample_nursing_records.csv \
  --format table

# CSV export
python -m src.cli \
  --his data/sample_his_orders.csv \
  --emr data/sample_emr_records.csv \
  --nursing data/sample_nursing_records.csv \
  --format csv \
  --output-dir output

# Custom breakpoint threshold (minutes)
python -m src.cli \
  --his data/sample_his_orders.csv \
  --emr data/sample_emr_records.csv \
  --nursing data/sample_nursing_records.csv \
  --threshold 60 \
  --format table
```

## Output Formats

| Format | Description |
|--------|-------------|
| table | Rich colored table, console output |
| csv | Three CSV files: timeline, breakpoints, contradictions |
| html | Full HTML report with filtering support |

## Configuration

Refer to `config.yaml.example`:

- `time_window_minutes`: Time window for sliding match, default 30 minutes
- `gap_threshold_minutes`: Breakpoint detection threshold, default 120 minutes
- `default_format`: Default output format
- `enable_llm_narrator`: Enable LLM narrative (requires API Key configuration)

## Core Modules

- **data_adapter**: Data parsing layer, supports HIS/EMR/nursing record formats
- **engine**: Business engine, contains timeline builder, breakpoint detector, contradiction detector
- **output**: Output layer, supports Rich Table, CSV, HTML reports

## License

MIT