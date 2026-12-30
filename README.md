<p align="center">
  <img src="assets/aegix-banner.png" width="100%" alt="AEGIX - Memory-Powered Cybercrime Investigation Intelligence">
</p>

# AEGIX

### Memory-Powered Cybercrime Investigation Intelligence

AEGIX is an investigator-assist concept for organizing digital evidence, identifying useful indicators, and connecting related cybercrime cases through a persistent case-memory workflow.

Cybercrime investigations often involve scattered evidence: suspicious URLs, messages, phone numbers, transaction references, screenshots, files, and reports. AEGIX is designed to bring these artifacts into a structured case workspace and help investigators compare new evidence with lessons from previously reviewed cases.

> **Project status:** Early-stage prototype / documentation release. This repository currently publishes the project overview and intended workflow only. It does not yet contain the complete application source code or a runnable release.

---

## The problem

Investigators may need to examine multiple evidence types across related incidents. Useful context can be lost between cases, repeated patterns can be difficult to spot, and findings may remain trapped in separate notes or tools.

AEGIX aims to support a more consistent process by combining evidence organization, indicator extraction, case correlation, and investigator-reviewed memory.

## What AEGIX is designed to do

- **Build structured cases:** Keep evidence and investigation notes associated with a specific case.
- **Extract investigation indicators:** Identify artifacts such as URLs, domains, IP addresses, file hashes, phone numbers, email addresses, and transaction references when present in submitted material.
- **Connect related evidence:** Help surface possible relationships between artifacts and previously reviewed cases.
- **Use case memory:** Retrieve relevant patterns from earlier cases and preserve investigator-confirmed findings for future investigations.
- **Keep investigators in control:** Treat automated findings as leads for review, not as proof or final attribution.

These are the project's intended capabilities. Their implementation status must be verified against the application source before being described as completed features.

## Investigation workflow

1. **Create a case** — Start an investigation and provide the relevant evidence files or case notes.
2. **Organize evidence** — Associate submitted material with the case and prepare it for analysis.
3. **Extract indicators** — Identify observable artifacts such as suspicious links, domains, hashes, contact details, or transaction references.
4. **Review and correlate** — Examine potential relationships between artifacts and earlier cases. Similarity is a lead for investigation, not a finding of guilt.
5. **Confirm findings** — An investigator reviews, corrects, or rejects suggested findings.
6. **Update case memory** — Preserve confirmed lessons so they can help with later investigations.

## Memory approach: Retain, Recall, Reflect

AEGIX is designed around a three-part memory cycle inspired by the Hindsight approach to agent memory:

- **Retain:** Store useful, investigator-confirmed facts and lessons from a case, with their supporting context.
- **Recall:** Retrieve relevant information from prior cases when a new investigation presents similar indicators or patterns.
- **Reflect:** Review outcomes and investigator feedback to refine future retrieval and investigation guidance.

Memory should preserve provenance and context. A remembered pattern must not be treated as proof that two incidents share an offender or that an individual is responsible.

## Intended investigation areas

AEGIX is intended to support analysis of evidence associated with cyber-enabled financial crime and related activity, including:

- Fake investment and trading schemes
- Phishing and malicious-link campaigns
- Impersonation and digital-arrest scams
- Suspicious Android application packages (APK files)
- Banking and UPI-related fraud reports

The platform is an analysis aid. It is not a substitute for law-enforcement procedures, legal process, forensic validation, or expert judgement.

## High-level architecture

The intended system can be understood as these logical components:

| Component | Responsibility |
| --- | --- |
| Case workspace | Creates cases and organizes submitted evidence and notes. |
| Evidence processing | Parses supported evidence formats and normalizes extracted artifacts. |
| Indicator layer | Represents observable artifacts such as URLs, domains, hashes, and transaction references. |
| Correlation and analysis | Surfaces possible links between current evidence and previous cases. |
| Memory layer | Retains confirmed lessons, recalls relevant context, and supports reflection. |
| Investigator review | Lets a human validate, correct, reject, and document findings. |

This is a logical architecture overview, not a claim that every component is implemented or deployed in the current release. Exact frameworks, services, APIs, and deployment details will be added after the source code is available and verified.

## Current repository status

This initial public repository is a **documentation release**. The complete implementation is not included at this stage.

| Area | Status |
| --- | --- |
| Project overview and intended workflow | Documented |
| Retain / Recall / Reflect memory design | Documented at a conceptual level |
| Verified application source code | Not included yet |
| Reproducible local setup | Not available yet |
| Verified API and deployment instructions | Not available yet |
| Screenshots and demo | Not included yet |

As the implementation is added, this README will be updated to distinguish working features from planned work.

## Repository structure

```text
AEGIX/
└── README.md
```

The structure above reflects this documentation-only release. It will change when the application source and supporting documentation are added.

## Responsible use, privacy, and security

Cybercrime evidence can contain personal, financial, and confidential information. Any future implementation and use of AEGIX should follow these principles:

- Use only evidence that you are authorized to access and analyze.
- Minimize personal and sensitive data; restrict access to case material.
- Preserve original evidence and record provenance for derived findings.
- Do not treat automated analysis, similarity scores, or recalled case patterns as conclusive proof.
- Do not publish real victim data, credentials, private communications, or unredacted evidence in issues, demos, or test fixtures.
- Validate findings independently before taking investigative or operational action.

AEGIX is intended for lawful, defensive investigation and research. Users are responsible for complying with applicable laws, policies, and evidence-handling requirements.

## Roadmap

- [ ] Publish and verify the source-code repository structure.
- [ ] Document supported evidence formats and ingestion limits.
- [ ] Add verified setup and configuration instructions.
- [ ] Document the implemented Retain / Recall / Reflect flow.
- [ ] Add redacted screenshots and a reproducible demonstration.
- [ ] Add tests, security guidance, and deployment documentation.

## Contributing

The repository is currently a documentation release. Contributions to documentation and responsible design discussions are welcome. Implementation contributions can be reviewed once the source code is published.

## License

No license has been added yet. Until a license is published in this repository, reuse, modification, and redistribution are not granted by an open-source license.

---

**AEGIX — helping investigators preserve context, connect evidence, and learn across cases.**
