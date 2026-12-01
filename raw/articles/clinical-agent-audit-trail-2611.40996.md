---
source_url: https://arxiv.org/abs/2611.40996
ingested: 2026-12-01
sha256: 5974f3ece9f1562a7b10532121f9ddc355c0e2e9c9f432333cc28cc821245d0f
---
# Can the Audit Trail Be Trusted? Testing Clinical Governance Requirements in a Contained Multi-Agent LLM Pipeline
Source: Anas H. Alzahrani and Omar F. Alaskar, arXiv preprint, submitted 2026-11-30. https://arxiv.org/abs/2611.40996

Agent-authored synopsis of the abstract, not a verbatim paper capture. In a contained clinical-research agent system, the researchers tested 12 designed attacks, 100 runs each. The baseline blocked relay-bypass attempts but did not stop identity spoofing and unauthorized message or ledger access; forged messages could make the audit record look authoritative. A hardened relay deriving identity from per-agent credentials, not claimed message sender, blocked the tested attacks. These are tests against this particular system and attack suite, not a general guarantee or a clinical deployment outcome.

Everyday translation: a log that says who did something is only useful when the system verifies identity independently. On a draft-only trial, check whether an entry can be traced to a trusted tool or human, not just an AI assertion.
