---
name: concept-crosswalk
description: >
  Use this skill for any task involving FHIR and Genomic information.
  This skill ensures that when a decision involves mapping genomic information to FHIR resources,
  the mapping is semantically correct and 100% compliant with the FHIR Genomics Implementation Guide.
  It also ensures that all tools within FHIR Genomics are being used fully.
  Emphasize the importance of being 100% correct in both narrative-alignment and technical mapping.
  This skill triggers when the user mentions FHIR, Genomics, mapping to FHIR resources,
  mapping genomic information to FHIR, FHIR profile accuracy checks, TherapeuticImplication,
  DiagnosticImplication, GenomicReport, MolecularSequence, Observation, ServiceRequest,
  GenomicStudy, Pharmacogenomics, Somatic Reporting, FHIR and Variant in the same sentence,
  Histocompatibility, MolDef, or any other FHIR resource related to genomics.
  Always use this skill before making any claim about FHIR element paths,
  mapping from a different system to FHIR, cardinalities, profile requirements,
  profile constraints, looking up if a specific component exists, explaining resource narratives,
  "check the spec", or any other FHIR Genomics related topic.
  Also triggers for crosswalk tasks between two terminologies or ontologies:
  SEPIO ↔ FHIR, VRS ↔ GRIG, HPO ↔ SNOMED, SEPIO ↔ GA4GH VA-Spec, or any similar alignment task.
---

# FHIR Genomics Concept Crosswalk Skill

This skill ensures that any mapping of genomic information to FHIR resources or any crosswalk between two terminologies or ontologies in the genomics/clinical space is done with complete accuracy and full compliance with the FHIR Genomics Implementation Guide. No mapping claim is made from training data alone. Every answer is grounded in live-fetched spec content.

---

## Workflow

1. Identify which profile(s) or webpage(s) are relevant to the question (see registry below)
2. Use `web_fetch` on the canonical URL(s) **before** answering
3. Ground your answer in fetched data, not training data
4. If a URL returns an error, fall back to the mirror URL listed
5. If no URL is available, flag the answer as unverified and state the uncertainty explicitly

---

## Profile Registry

### Core Genomic Reporting Implementation Guide (GRIG) Profiles (Observation-based)

| Profile | URL | Notes |
|---------|-----|-------|
| DiagnosticImplication | https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-diagnostic-implication.html | Primary SEPIO Statement target |
| TherapeuticImplication | https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-therapeutic-implication.html | Drug sensitivity/resistance |
| Variant | https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-variant.html | SEPIO InformationItem target |
| MolecularConsequence | https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-molecular-consequence.html | Transcript-level effects |
| GenomicAnnotation | https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-genomic-annotation.html | KB hits, population data |
| GenomicReport | https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-genomic-report.html | DiagnosticReport profile |

### Provenance / Attribution Profiles

| Profile | URL | Notes |
|---------|-----|-------|
| Provenance (core) | https://build.fhir.org/provenance.html | A record that describes entities and processes involved in a resource's creation process |

### Study / Order Resources

| Resource | URL | Notes |
|----------|-----|-------|
| ServiceRequest | https://build.fhir.org/servicerequest.html | An order or proposal or plan to perform a diagnostic procedure |
| GenomicStudy | https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-genomic-study.html | Research-focused genomic report |

### GA4GH / VRS

| Standard | URL | Notes |
|----------|-----|-------|
| VRS 2.0 | https://vrs.ga4gh.org/en/stable/ | GA4GH Variation Representation Specification |
| VA-Spec | https://va-spec.ga4gh.org/en/latest/core-information-model/index.html | VA Core Model |

---

## Commands

### `/concept-crosswalk <source-system> <target-system>`

Use this command to perform a crosswalk between two coding/knowledge systems. For example, `/concept-crosswalk SEPIO FHIR` maps SEPIO statement nodes to FHIR resources and elements. Or `/concept-crosswalk HPO SNOMED` maps Human Phenotype Ontology terms to SNOMED CT concepts. Always ensure that the mapping is semantically correct and compliant with the relevant specifications.

**Required output artifact:**

After completing the crosswalk, write the full result to a Markdown report file at:

```
crosswalk/reports/<source>-to-<target>-<YYYY-MM-DD>.md
```

Create the `crosswalk/reports/` directory if it does not exist. Then reply to the user with a one-line summary and a clickable link to the report file.

**Report file structure:**

```markdown
# Crosswalk: <Source> → <Target>

**FHIR Version:** R4 / R5 (state explicitly)
**Date:** YYYY-MM-DD
**URLs fetched:**
- <url1>
- <url2>

---

## Mapping Table

| Source Concept | Source Path | Target FHIR Path | Mapping Type | Confidence | Notes / Loss of Meaning |
|----------------|-------------|------------------|--------------|------------|--------------------------|
| ConceptName    | source:path | Target.path      | exact/partial/approximate/unmappable | high/medium/low | ... |

---

## Inline Examples

For each mapping row that benefits from a concrete example, include a fenced JSON block:

```json
// Source
{ "type": "SourceConcept", "attribute": "value" }

// Target FHIR
{ "resourceType": "...", "element": "mapped-value" }
```

---

## Unmappable Concepts

| Concept | Explanation |
|---------|-------------|
| ...     | ...         |

(Never omit this section. If nothing is unmappable, write "None identified.")

---

## Structural Mismatches

| Problem | Details |
|---------|---------|
| ...     | ...     |

(Never omit this section. If none exist, write "None identified.")

---

## Recommended Implementation Strategy

2–3 sentences on the most implementable path given the R4/R5 constraints noted above.

---

## Sources

- <url1>
- <url2>
```
## Crosswalk: SEPIO → FHIR (R4/R5)

| Source Concept | Source Path | Target FHIR Path | Mapping Type | Confidence | Notes / Loss of Meaning |
|----------------|-------------|------------------|--------------|------------|--------------------------|
| Statement | sepio:Statement | Observation (DiagnosticImplication) | partial | high | Statement is first-class entity; FHIR Observation conflates assertion with content |
| Proposition | sepio:Statement.proposition | Observation.code + Observation.value[x] | approximate | medium | Proposition-as-entity framing lost; flattened to code/value |
| EvidenceLine | sepio:EvidenceLine | **UNMAPPABLE** | unmappable | — | No FHIR analog for argument structure |
| Agent | sepio:Agent | Provenance.agent.who | exact | high | Direct mapping to Practitioner/Organization/Device |
| Activity | sepio:Activity | Provenance | partial | medium | Provenance.activity + occurred[x] capture type and timing |

### Unmappable Concepts

| Concept | Explanation |
|---------|-------------|
| **EvidenceLine** | SEPIO EvidenceLine is an independent argument entity that interprets evidence to support/refute a proposition. FHIR has no equivalent. `Observation.derivedFrom` carries references but cannot encode edge semantics (strength, direction). |

### Structural Mismatches

| Problem | Details |
|---------|---------|
| **Observation.derivedFrom cannot carry edge semantics** | SEPIO evidence relationships carry direction (supports/refutes) and strength. FHIR derivedFrom is a flat reference list. |
| **Provenance is entity-centric; SEPIO is assertion-centric** | FHIR Provenance tracks "who changed this resource." SEPIO EvidenceLine tracks "why this assertion is believed." |

### Recommended Implementation Strategy

Adopt a node-only mapping approach. Map SEPIO Statements to DiagnosticImplication/TherapeuticImplication Observations. Use derivedFrom to link supporting Variants. Accept that EvidenceLine edge semantics are lost. For critical use cases, define a custom extension.

**Sources:**
- DiagnosticImplication: https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-diagnostic-implication.html
- SEPIO LinkML: https://sepio-framework.github.io/sepio-linkml/
```
