# sky-schema

The one record shape shared by CaliperForge's sky products: [neo-watch](https://github.com/caliperforge/neo-watch) (near objects: asteroid candidates on the MPC confirmation page) and [rubin-alert-monitor](https://github.com/caliperforge/rubin-alert-monitor) (far objects: transients from the Rubin brokers).

`schema/object.json` is JSON Schema 2020-12. The Python jobs validate every record they write against it; the pages validate a fixture against it in their tests. If a field name changes, a test fails before a page breaks.

- `fixtures/near.json`: a confirmation-page candidate as the poller writes it, before the nightly job fills `urgency` and `motion`.
- `fixtures/far.json`: a contested transient with three broker labels and no name yet.
- `fixtures/far-tns.json`: a classified transient found by a TNS position lookup (`via: "tns"`).
- `fixtures/far-latest.json`: `far.json` plus a full `latest` detection from fink.
- `fixtures/far-latest-null.json`: `far.json` plus `latest: null`.
- `fixtures/far-template.json`: `far.json` plus the v11.2 template fields and DiaSource `reliability`.
- `fixtures/invalid/near-via.json`: `near.json` plus `via`, which the schema must reject.
- `fixtures/invalid/far-latest-missing-mjd.json`: `far-latest.json` without `latest.mjd`, which the schema must reject.
- `fixtures/invalid/far-latest-extra.json`: `far-latest.json` plus `latest.ra`, which the schema must reject.
- `fixtures/invalid/far-latest-band.json`: `far-latest.json` with `latest.band: "V"`, which the schema must reject.
- `fixtures/invalid/far-latest-broker.json`: `far-latest.json` with `latest.broker: "lasair"`, which the schema must reject.
- `fixtures/invalid/far-template-reliability.json`: `far-template.json` with `reliability: 1.5`, which the schema must reject.

Rules:
- Positions are degrees, ICRS. Times are UTC, ISO 8601.
- A near record never carries `labels`, `truth`, `verdict` or `via`; a far record never carries `score`, `arc_days`, `outcome` or `stations`. The schema enforces both.
- `schema_version` is bumped only when a consumer must change; adding an optional field is not a bump.

Check locally:

```
pip install check-jsonschema
check-jsonschema --schemafile schema/object.json fixtures/*.json
```

Each of these must fail, one run per file:

```
for f in fixtures/invalid/*.json; do
  check-jsonschema --schemafile schema/object.json "$f" && echo "should have failed: $f"
done
```
