# Schema Mapper examples

[Install for MCP or Gemini CLI](CLIENTS.md) · [Download v1.0.1](https://github.com/SameagolStudios/contentsweep-schema-mapper-examples/releases/tag/v1.0.1) · [Agent skill](skills/review-schema-mapping/SKILL.md)

[Map a vendor CSV without losing leading zeros or decimal precision](docs/map-vendor-csv-exact-values.md). Compare the [input](demo/fixtures/vendor.csv), [reviewed decisions](demo/fixtures/decisions.json) and [expected rows](demo/fixtures/expected.jsonl).

The first row keeps the identifier `000401` and credit limit `123456789012.123456789`. Try the [next delivery](demo/fixtures/later.csv) and the [changed columns](demo/fixtures/drift.csv) to see when the saved mapping needs review.

See the [reference client](integrations/schema-mapper/reference_client.py), [additional examples](examples/schema-mapper) and [recorded output](demo/recorded/transformed.json).

## Run the example locally

Use Python 3.12 in a new virtual environment. Download the [free local wheel](https://schema.contentsweep.ai/runtime/download) and verify its SHA-256 before installing. Run the following from the example repository root on macOS or Linux.

```sh
python3.12 -m venv .venv
. .venv/bin/activate
wheel="$(mktemp -d)/contentsweep_schema_mapper-2.0.0b2.post1-py3-none-any.whl"
curl --fail --silent --show-error --location 'https://schema.contentsweep.ai/runtime/download' -o "$wheel" &&
  printf '%s  %s\n' '4ea69f778ead38b543ac4df32f4b0b8726ff3d02d47d7bfc048011babb4bd5d8' "$wheel" | shasum -a 256 -c - &&
  python -m pip install "$wheel" 'mcp==2.3.0'
```

After the checksum and installation succeed, run the client.

```sh
python demo/run.py --mode local --command "$(command -v schema-map-mcp)" --output "$(mktemp -d)"
```

Use only the supplied synthetic data. The example needs no account, upload or paid call. You can also inspect the [recorded results](demo/expected.json) without installing anything.

[View the full walkthrough](https://schema.contentsweep.ai/demos/vendor-mapping) · [Apache 2.0 license](LICENSE)
