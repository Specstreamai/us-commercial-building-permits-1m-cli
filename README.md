# US Commercial Building Permits 1M Plus CLI

Open source MIT Python CLI and 50 row zero PII CSV sample from the live SpecStream `commercial-permits` catalog, covering **30,501 verified records** in the full dataset.

* **Full downloadable CSV dataset (30,501 rows, $15 to $99 instant CSV export or $49/month Monthly Pro Pass for 5,000 rows/month):** [https://specstream.ai/data/commercial-permits/valuation/1m-plus](https://specstream.ai/data/commercial-permits/valuation/1m-plus)
* **Browse all commercial permits datasets:** [https://specstream.ai/data/commercial-permits](https://specstream.ai/data/commercial-permits)
* **Live API and MCP server ($2 free credit, no card required):** [https://specstream.ai/app](https://specstream.ai/app)

## Usage

```bash
python3 cli.py --limit 10
python3 cli.py --search cloud --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "US Commercial Building Permits 1M Plus CLI" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `Issued` | Verified field from the live SpecStream commercial permits dataset |
| `Value` | Verified field from the live SpecStream commercial permits dataset |
| `Permit number` | Verified field from the live SpecStream commercial permits dataset |
| `Permit type` | Verified field from the live SpecStream commercial permits dataset |
| `Work` | Verified field from the live SpecStream commercial permits dataset |
| `Description` | Verified field from the live SpecStream commercial permits dataset |
| `Address` | Verified field from the live SpecStream commercial permits dataset |
| `City` | Verified field from the live SpecStream commercial permits dataset |
| `ZIP` | Verified field from the live SpecStream commercial permits dataset |
| `Status` | Verified field from the live SpecStream commercial permits dataset |
| `Use` | Verified field from the live SpecStream commercial permits dataset |
| `Contractor` | Verified field from the live SpecStream commercial permits dataset |
| `Source` | Verified field from the live SpecStream commercial permits dataset |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
