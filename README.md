# GravlaxChain
> Blockchain-based provenance tracking for Nordic cold-smoked salmon, from fjord to fork

GravlaxChain is an early-stage prototype exploring how distributed ledger technology could bring end-to-end traceability to Nordic gravlax production. It is designed for producers, exporters, and customs handlers who need a tamper-evident audit trail that meets EU food safety requirements. The project is in active concept development and is not yet production-ready.

## Features
- Records each salmon fillet's journey as an immutable chain of provenance events
- Ingests temperature logs from smoking chambers, curing vats, and refrigerated transport
- Generates EU export certificate drafts and RASFF-format compliance documents
- Maintains a continuous cold-chain audit trail intended for Norwegian customs review

## Integrations
None yet. IoT sensor ingestion and customs authority submission are planned integration points but are not wired up in the current prototype.

## Architecture
The project is a single-repository prototype with a lightweight application layer sitting on top of a local blockchain node. Provenance records and temperature events are written to the chain as structured payloads; certificate generation is handled by a document-rendering module in the same codebase. No distributed infrastructure, external database, or production IoT pipeline is in place.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT