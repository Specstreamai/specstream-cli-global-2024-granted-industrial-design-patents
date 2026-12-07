# Global 2024 Granted Industrial Design Patents v2 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global Patent Innovation Segment Directory** (16,852,207 total rows across 839K patent innovation segment lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Global 2024 Granted Industrial Design Patents v2"
```

## Sample Schema

Columns: `title`, `ip_type`, `identifier`, `owner`, `ip_class`, `entity_cat`, `location`, `status`, `year`, `tech_seg`, `source`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/patent-innovation-segment-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
