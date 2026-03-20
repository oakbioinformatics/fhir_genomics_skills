# FHIR Genomics Toolkit for Claude Code

A collection of skills for Claude Code that solve common barriers in clinical genomics interoperability, HL7 FHIR spec gaps, and terminology alignment.

## Overview

This toolkit provides Claude Code with specialized skills for:

- **Crosswalking** between genomics standards (SEPIO, VRS, VA-Spec) and FHIR
- **Validating** mappings against live FHIR Genomics Implementation Guide specs
- **Identifying** unmappable concepts and structural mismatches
- **Generating** compliant FHIR resource instances

All responses are grounded in live-fetched spec content, not training data.

## Skills

| Skill | Description |
|-------|-------------|
| [crosswalk](crosswalk/SKILL.md) | FHIR ↔ genomics mapping, crosswalks, and profile accuracy checks |

## Usage

### Crosswalk Command

Ask Claude to perform a crosswalk between two systems:

```
crosswalk SEPIO to FHIR
```

**Output includes:**
- Mapping table with confidence levels
- Inline examples for each mapping
- Unmappable concepts with explanations
- Structural mismatches
- Implementation recommendations

### Example Output

<details>
<summary>Click to expand full example</summary>

#### Crosswalk: SEPIO → FHIR (R4/R5)

| Source Concept | Source Path | Target FHIR Path | Mapping Type | Confidence | Notes |
|----------------|-------------|------------------|--------------|------------|-------|
| **Statement** | `sepio:Statement` | `Observation` (DiagnosticImplication) | partial | high | Statement is first-class entity; FHIR conflates assertion with content |

**Example:**
```json
// SEPIO Statement
{
  "type": "Statement",
  "id": "stmt-brca2-pathogenic",
  "proposition": "prop-brca2-causes-hboc",
  "direction": "supports",
  "strength": "definitive"
}

// FHIR DiagnosticImplication
{
  "resourceType": "Observation",
  "meta": {"profile": ["http://hl7.org/fhir/uv/genomics-reporting/StructureDefinition/diagnostic-implication"]},
  "status": "final",
  "code": {"coding": [{"system": "http://hl7.org/fhir/uv/genomics-reporting/CodeSystem/tbd-codes-cs", "code": "diagnostic-implication"}]},
  "component": [{
    "code": {"coding": [{"system": "http://loinc.org", "code": "53037-8"}]},
    "valueCodeableConcept": {"coding": [{"code": "LA6668-3", "display": "Pathogenic"}]}
  }]
}
```

---

| Source Concept | Source Path | Target FHIR Path | Mapping Type | Confidence | Notes |
|----------------|-------------|------------------|--------------|------------|-------|
| **EvidenceLine** | `sepio:EvidenceLine` | **UNMAPPABLE** | unmappable | — | No FHIR analog for argument structure |

**Example:** *(Gap demonstration)*
```json
// SEPIO EvidenceLine (NO FHIR EQUIVALENT)
{
  "type": "EvidenceLine",
  "targetProposition": "prop-brca2-causes-hboc",
  "hasEvidenceItems": ["study-result-001"],
  "direction": "supports",
  "strength": "strong"
}

// FHIR: Only flat references possible (edge semantics LOST)
{
  "derivedFrom": [{"reference": "Observation/variant-brca2"}]
  // NOTE: Cannot encode direction or strength
}
```

---

#### Unmappable Concepts

| Concept | Explanation |
|---------|-------------|
| **EvidenceLine** | Independent argument entity. FHIR has no equivalent; `derivedFrom` cannot encode direction/strength. |

#### Structural Mismatches

| Problem | Details |
|---------|---------|
| **Observation.derivedFrom cannot carry edge semantics** | SEPIO evidence relationships carry direction/strength. FHIR derivedFrom is flat. |

#### Recommended Implementation Strategy

Adopt a node-only mapping. Map Statements → DiagnosticImplication. Use derivedFrom for references. Accept EvidenceLine semantics are lost.

**Sources:**
- https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-diagnostic-implication.html
- https://sepio-framework.github.io/sepio-linkml/

</details>

## Supported Crosswalks

- SEPIO → FHIR (Genomics Reporting IG)
- VRS → FHIR (Variant representation)
- VA-Spec → FHIR
- HPO → SNOMED CT

## Key Principles

1. **Fetch before answering** — All spec claims are grounded in live-fetched content
2. **Cite sources** — Every claim includes the URL it was fetched from
3. **Flag gaps explicitly** — Unmappable concepts are surfaced, never silently dropped
4. **Distinguish R4 vs R5** — Version-specific constraints are called out
5. **No papering over hard cases** — Known structural problems are flagged

## Requirements

- [Claude Code CLI](https://claude.ai/code)

## Installation

1. Clone this repository
2. Open the directory in Claude Code
3. The skills load automatically from CLAUDE.md

```bash
git clone https://github.com/YOUR_USERNAME/fhir-toolkit.git
cd fhir-toolkit
claude
```

## Profile Registry

The toolkit references these specs and profiles:

### Core Genomic Reporting IG Profiles (Observation-based)

| Profile | URL | Notes |
|---------|-----|-------|
| DiagnosticImplication | https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-diagnostic-implication.html | Primary SEPIO Statement target |
| TherapeuticImplication | https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-therapeutic-implication.html | Drug sensitivity/resistance |
| Variant | https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-variant.html | SEPIO InformationItem target |
| MolecularConsequence | https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-molecular-consequence.html | Transcript-level effects |
| GenomicAnnotation | https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-genomic-annotation.html | KB hits, population data |
| GenomicReport | https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-genomic-report.html | DiagnosticReport profile |

### Provenance / Attribution

| Profile | URL | Notes |
|---------|-----|-------|
| Provenance | https://build.fhir.org/provenance.html | Entities and processes involved in resource creation |

### Study / Order Resources

| Resource | URL | Notes |
|----------|-----|-------|
| ServiceRequest | https://build.fhir.org/servicerequest.html | Order or proposal for diagnostic procedure |
| GenomicStudy | https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-genomic-study.html | Research-focused genomic report |

### GA4GH / External Standards

| Standard | URL | Notes |
|----------|-----|-------|
| VRS 2.0 | https://vrs.ga4gh.org/en/stable/ | GA4GH Variation Representation Specification |
| VA-Spec | https://va-spec.ga4gh.org/en/latest/core-information-model/index.html | VA Core Model |
| SEPIO | https://sepio-framework.github.io/sepio-linkml/ | Scientific Evidence and Provenance Information Ontology |

## Known Hard Cases

These structural problems have no clean FHIR solution:

| Problem | Status |
|---------|--------|
| SEPIO EvidenceLine has no FHIR analog | Unsolved — edge semantics lost |
| Observation.derivedFrom cannot carry edge semantics | Known limitation |
| VRS allele normalization has no FHIR home | Requires extension |

## Contributing

Contributions welcome! Please open an issue or PR.
