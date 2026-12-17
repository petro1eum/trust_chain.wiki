# TrustChain

Use [TrustChain 3.3.0](https://pypi.org/project/trustchain/3.3.0/) to sign a tool response and give someone else a portable record to verify. Python 3.10+ and the open-source package are enough for the first example.

**[Make your first receipt →](https://github.com/petro1eum/trust_chain/wiki/Getting-Started)** · [Быстрый старт на русском](https://github.com/petro1eum/trust_chain/blob/main/QUICK_START.md) · [Code and reference documents](https://github.com/petro1eum/trust_chain/blob/main/docs/README.md)

## Choose a task

| What you want to do | Where to start |
| --- | --- |
| Sign a result and verify it in a second process | [Getting started](https://github.com/petro1eum/trust_chain/wiki/Getting-Started) |
| See what happens with an altered value or the wrong key | [Examples](https://github.com/petro1eum/trust_chain/wiki/Examples) |
| Check parameters, return fields or CLI behavior | [API reference](https://github.com/petro1eum/trust_chain/wiki/API-Reference) |
| Decide where to keep keys, responses and log records | [Architecture](https://github.com/petro1eum/trust_chain/wiki/Architecture) |
| Resolve a replay error, a storage warning or a failed verification | [FAQ](https://github.com/petro1eum/trust_chain/wiki/FAQ) |
| Run a notebook with synthetic data | [Five notebooks and their requirements](https://github.com/petro1eum/trust_chain/blob/main/examples/README.md) |

## What a receipt tells you

Suppose an agent reports 24 units. The signed envelope lets a recipient detect a change from 24 to 25. An independently trusted public key lets the recipient check who controlled the signing key. To decide whether 24 is correct, the recipient still needs reliable inputs and a check of the calculation.

A receipt contains readable data. Review its contents before sharing. For higher assurance, examine the [attribution fields and key custody](https://github.com/petro1eum/trust_chain/blob/main/docs/ATTRIBUTION_AND_VALIDITY.md), [tool certificates](https://github.com/petro1eum/trust_chain/blob/main/docs/TOOL_PKI.md) and [receipt format](https://github.com/petro1eum/trust_chain/blob/main/docs/RECEIPTS.md).

## Where APatch fits

[APatch Core](https://github.com/petro1eum/apatch-oss) associates coding work with requirements and verification. [APatch Studio](https://github.com/petro1eum/apatch-studio-oss) lets a person review a plan, run a local agent and deliver agreed files. A customer in CoWork reviews the actual submission and makes a separate acceptance decision.

[Open-source and commercial features](https://github.com/petro1eum/trust_chain/blob/main/docs/PRODUCT_MATRIX.md) · [Interoperability](https://github.com/petro1eum/trust_chain/blob/main/docs/STANDARDS.md) · [Compliance evidence](https://github.com/petro1eum/trust_chain/blob/main/docs/COMPLIANCE.md) · [MIT license](https://github.com/petro1eum/trust_chain/blob/main/LICENSE)
