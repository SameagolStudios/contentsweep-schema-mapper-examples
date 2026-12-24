# Schema Mapper examples

[Map a vendor CSV without losing leading zeros or decimal precision](docs/map-vendor-csv-exact-values.md). Compare the [input](demo/fixtures/vendor.csv), [reviewed decisions](demo/fixtures/decisions.json) and [expected rows](demo/fixtures/expected.jsonl).

The first row keeps the identifier `000401` and credit limit `123456789012.123456789`. Try the [next delivery](demo/fixtures/later.csv) and the [changed columns](demo/fixtures/drift.csv) to see when the saved mapping needs review.

See the [reference client](integrations/schema-mapper/reference_client.py), [additional examples](examples/schema-mapper) and [recorded output](demo/recorded/transformed.json).

## Run the example locally

Python 3.12, Schema Mapper 2.0.0b2 and `mcp==2.3.0` must already be installed in your virtual environment. Run these commands from the repository root on macOS or Linux with the environment active.

```sh
python demo/run.py --mode local --command "$(command -v schema-map-mcp)" --output "$(mktemp -d)"
```

Use only the supplied synthetic data. The example needs no account, upload or paid call. You can also inspect the [recorded results](demo/expected.json) without installing anything.

[View the full walkthrough](https://schema.contentsweep.ai/demos/vendor-mapping) · [Apache 2.0 license](LICENSE)
