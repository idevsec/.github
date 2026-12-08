# IDevSec

Steward of open protocols, IANA/IETF standards, and cryptographic trust infrastructure for autonomous AI agents.

We build the neutral identity, delegation, and runtime enforcement layer that lets autonomous agents verify who they are, prove what they are authorized to do, and operate safely across open networks.

---

## Creduent Open Protocol Ecosystem (`v2.8.0`)

### Standards, Registrations & Upstream Integration
* **IANA URI Scheme**: [`creduent://` (CRI Scheme 1045)](https://www.iana.org/assignments/uri-schemes/prov/creduent) (`#1497681`)
* **IANA Private Enterprise Number**: [**PEN `67911`**](https://www.iana.org/assignments/enterprise-numbers/)
* **IETF Internet-Draft**: [`draft-kanojia-creduent-agent-uri-02`](https://datatracker.ietf.org/doc/draft-kanojia-creduent-agent-uri/)
* **W3C Community Groups**: Member, Agent Identity CG (`w3c-cg/agent-identity`) & Credentials CG (`w3c-ccg`)
* **Ecosystem & Supply Chain**: [Domain-Connect/Templates (`#3101`)](https://github.com/Domain-Connect/Templates/pull/3101) · [SchemaStore (`#6746`)](https://github.com/SchemaStore/schemastore/pull/6746) · [Official MCP Registry](https://registry.modelcontextprotocol.io) (`io.github.idevsec/creduent`) · [OpenSSF Best Practices (`#17202`)](https://www.bestpractices.dev/projects/17202) · [Zenodo DOI (`10.5281/zenodo.24595529`)](https://doi.org/10.5281/zenodo.24595529)

### Specifications & Enterprise Node Registry
* **[creduent](https://github.com/idevsec/creduent)**: Core specification documents (`CREDUENT-001` to `CREDUENT-013`), JSON schemas, MCP server, and the **Apache 2.0 Headless Enterprise Node Registry** (`ghcr.io/idevsec/creduent-node` · `idevsec/creduent-node`).

### Developer SDKs & Tooling
* **[creduent-python](https://github.com/idevsec/creduent-python)**: Python SDK (`pip install creduent`) for signing, verification, CDT/PoP, StatusList (`CREDUENT-010`), W3C VC v2 (`CREDUENT-011`), discovery (`CREDUENT-012`), ephemeral pointers (`CREDUENT-013`), and Sandbox Guard.
* **[creduent-js](https://github.com/idevsec/creduent-js)**: Zero-dependency WebCrypto JS/TS SDK (`npm i @idevsec/creduent`) for Node.js, Edge, and Cloudflare Workers.
* **[creduent-rs](https://github.com/idevsec/creduent-rs)**: High-performance Rust SDK (`cargo add creduent`) with `rig`, `rmcp`, `langchain-rust`, `autoagents`, and `tower` adapters plus Sandbox Guard.
* **[creduent-cli](https://github.com/idevsec/creduent-cli)**: Developer CLI (`creduent audit`, 1-click Domain Connect `creduent dns`, `creduent export`, key & attestation ops).

### Client Verification Suites
* **[IdentaBar](https://github.com/idevsec/IdentaBar)**: The reference verification client suite, containing the Manifest V3 browser extension and the VS Code desktop IDE extension.

---

## Core Focus Areas

* **Cryptographic Agent Identity & DNSSEC Binding**: Verifiable `creduent://` identities backed by Ed25519 + RFC 8785 JCS (`creduent.json`) and DNSSEC RRSIG (`_creduent`) validation.
* **Cognitive & Tool-Schema Integrity**: Sealing active prompt/model posture (`APH`) and pinning MCP tool schemas (`tool_schema_hash`) against runtime hijacking and rug-pulls.
* **Attenuated Delegation & Sandbox Guard**: Recursive capability delegation (`CREDUENT-007` CDT + PoP), $O(1)$ StatusList revocation (`CREDUENT-010`), W3C VC v2 export (`CREDUENT-011`), and host-side Sandbox Guard enforcement.
* **Federated Root-and-Node Trust**: `CREDUENT-005` Parent-and-Child federation linking self-hosted SOC 2-ready Enterprise Nodes to the global Root Registry (`creduent.idevsec.com`).

---

## Founder & Team

IDevSec was founded by **Kashish Kanojia** (known online as [**CyberFascinate**](https://github.com/cyberfascinate)), a security researcher and protocol architect.

> "The security model of the web was designed for human-initiated browser sessions. But as autonomous agents begin handling transactions, generating code, and managing API workflows, we need a new trust model built for machine-speed interactions.
>
> When agents have the authority to act, verifying their identity is the first line of defense. We built the Creduent Protocol to provide simple, cryptographic verification of who controls an agent and what it is authorized to do. Let's build the infrastructure that lets autonomous systems interact safely and reliably."
>
> - **Kashish Kanojia**, Founder & CEO, IDevSec

---

## Contact & Security

* **Product & Docs**: [https://idevsec.com](https://idevsec.com)
* **Root Registry**: [https://creduent.idevsec.com](https://creduent.idevsec.com)
* **General Contact**: [https://idevsec.com/contact](https://idevsec.com/contact)
* **Executive Briefing**: [https://www.idevsec.com/briefing](https://www.idevsec.com/briefing)
* **Careers**: [https://www.idevsec.com/careers](https://www.idevsec.com/careers)
* **Security Disclosures**: Refer to our security policy or email [security@idevsec.com](mailto:security@idevsec.com)
