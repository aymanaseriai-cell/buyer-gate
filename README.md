# Buyer Gate — AEONOMY

A small, standalone MIT-licensed Python prototype for checking a buyer-pinned local policy against synthetic deliverable evidence. The policy supports file existence, JSON pointer equality and text containment checks. A local pass is not independent acceptance.

## Download the standalone release

[Download Buyer Gate v0.2.0](https://github.com/aymanaseriai-cell/buyer-gate/releases/download/v0.2.0/buyer-gate-v0.2.0.zip) · [SHA-256 file](https://github.com/aymanaseriai-cell/buyer-gate/releases/download/v0.2.0/buyer-gate-v0.2.0.sha256) · [Release notes](https://github.com/aymanaseriai-cell/buyer-gate/releases/tag/v0.2.0)

Verify the archive before extraction:

```sh
curl -fLO https://github.com/aymanaseriai-cell/buyer-gate/releases/download/v0.2.0/buyer-gate-v0.2.0.zip
curl -fLO https://github.com/aymanaseriai-cell/buyer-gate/releases/download/v0.2.0/buyer-gate-v0.2.0.sha256
sha256sum -c buyer-gate-v0.2.0.sha256
unzip buyer-gate-v0.2.0.zip
cd buyer-gate-v0.2.0
```

## Run the fictional example

Python 3; no third-party dependencies. Use only trusted local sample files and a new output filename.

```sh
python3 -B buyer-gate/check.py examples/buyer-gate/policy.json --policy-sha256 c5975a5a7d21fc9cfa78412e43452abd8c8c5012c2c36bdd996843a0569d675b --root examples/buyer-gate --json-out buyer-gate-report.json
python3 -B -m unittest discover -s tests -p 'test_buyer_gate.py' -v
```

The bundled digest is for the fictional example only. Fresh isolated package check on 2026-12-26: 3/3 example checks and 18/18 unit tests passed. No live agent, customer, payment, network or production integration was tested.

## Limitations

This is an experimental local comparison tool, not a production security or payment approval system. Buyer identity, authority, agent execution, source freshness, independent provenance and payment verification remain explicitly false. Do not use untrusted files or infer real approval from a passing report.

## Need help integrating it?

This free standalone prototype does not include paid support or a hosted service. Separately, the source project describes a [bounded, human-led integration proposal](https://github.com/aymanaseriai-cell/agent-economy-os-2047/blob/main/docs/STARTER_INTEGRATION_OFFER.md) with an indicative USD $49 scope. It is not a binding offer or payment request. The linked starter request form is public, so do not include private code, credentials, or customer data.

Prefer not to post a public GitHub issue? [Open the Buyer Gate preview](https://aserivo.com/buyer-gate/) and choose “Ask a general evaluation question.” Share only a high-level, non-sensitive question; private evidence intake is paused. The preview also describes a distinct indicative $750 CRM workflow pilot, not the $49 starter integration above. An enquiry is free and nonbinding; it does not book work or authorize payment.

## Source and license

Five files are unchanged from the [public source commit](https://github.com/aymanaseriai-cell/agent-economy-os-2047/tree/9fea44ad5b3a213a2a3f0ee1de688e2411d3cf0f). See SOURCE-MANIFEST.json for exact Git blob identifiers. The original MIT license is retained. This standalone snapshot has no private project history or live services.
