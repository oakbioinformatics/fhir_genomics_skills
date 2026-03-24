# Crosswalk: VA-Core → FHIR

**FHIR Version:** R4
**GRIG Version:** 4.0.0-cibuild
**Date:** 2026-03-23
**URLs fetched:**
- https://va-spec.ga4gh.org/en/latest/core-information-model/index.html
- https://va-spec.ga4gh.org/en/latest/core-information-model/entities/information-entities/statement.html
- https://va-spec.ga4gh.org/en/latest/core-information-model/entities/information-entities/evidence-line.html
- https://va-spec.ga4gh.org/en/latest/core-information-model/entities/information-entities/study-result.html
- https://va-spec.ga4gh.org/en/latest/core-information-model/entities/contribution.html
- https://va-spec.ga4gh.org/en/latest/core-information-model/domain-entities.html
- https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-diagnostic-implication.html
- https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-therapeutic-implication.html
- https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-variant.html

---

## Mapping Table

| Source Concept | Source Path | Target FHIR Path | Mapping Type | Confidence | Notes / Loss of Meaning |
|---|---|---|---|---|---|
| Statement | va:Statement | Observation (DiagnosticImplication or TherapeuticImplication) | partial | high | Statement is a first-class assertion entity; FHIR Observation conflates assertion container with content |
| Statement.id | va:Statement.id | Observation.id | exact | high | — |
| Statement.type | va:Statement.type | Observation.code (fixed LOINC per profile) | approximate | medium | FHIR uses a fixed LOINC code to identify profile type; not a free string |
| Statement.proposition | va:Statement.proposition | Observation.code + Observation.value[x] | approximate | medium | Proposition-as-entity framing lost; flattened into a code/value pair |
| Statement.direction | va:Statement.direction | DiagnosticImplication.component:clinical-significance | approximate | medium | VA-Core direction is supports/disputes/neutral; FHIR uses ACMG pathogenicity vocabulary — semantically orthogonal registers |
| Statement.strength | va:Statement.strength | DiagnosticImplication.component:evidence-level | approximate | medium | LOINC LL4034-6 (1A, 1B, 2A…) partially covers this; no numeric strength slot |
| Statement.score | va:Statement.score | **No standard element** | unmappable | — | Numeric quantitative strength score; no GRIG slot |
| Statement.classification | va:Statement.classification | DiagnosticImplication.component:clinical-significance | partial | medium | Vocabulary alignment required: VA-Core Mappable Concept vs LOINC LL4034-6 |
| Statement.hasEvidenceLines | va:Statement.hasEvidenceLines | Observation.derivedFrom | partial | low | Flat reference list only; per-line direction and strength entirely lost |
| Statement.specifiedBy | va:Statement.specifiedBy | **No standard element** | unmappable | — | Method/protocol used to produce the statement; ServiceRequest captures the order, not the interpretive method |
| Statement.contributions | va:Statement.contributions | Provenance (Provenance.target → Observation) | partial | medium | See Contribution rows below |
| Statement.reportedIn | va:Statement.reportedIn | Observation.note OR GenomicReport | approximate | low | Structured document reference flattened to free text or report association |
| Statement.name / description | va:Statement.name, va:Statement.description | Observation.note | approximate | low | Free text only; Observation has no name or label field |
| Statement.aliases | va:Statement.aliases | **No standard element** | unmappable | — | — |
| EvidenceLine | va:EvidenceLine | **UNMAPPABLE** | unmappable | — | No FHIR analog for argument graph with per-line direction and strength |
| EvidenceLine.targetProposition | va:EvidenceLine.targetProposition | (inferrable only from linked Observation.code) | approximate | low | No direct FHIR slot; must be inferred |
| EvidenceLine.hasEvidenceItems | va:EvidenceLine.hasEvidenceItems | Observation.derivedFrom | partial | low | Flat reference list; argument structure lost |
| EvidenceLine.directionOfEvidenceProvided | va:EvidenceLine.directionOfEvidenceProvided | **No element** | unmappable | — | supports/disputes/neutral per evidence line — no FHIR slot at any level |
| EvidenceLine.strengthOfEvidenceProvided | va:EvidenceLine.strengthOfEvidenceProvided | **No element** | unmappable | — | — |
| EvidenceLine.scoreOfEvidenceProvided | va:EvidenceLine.scoreOfEvidenceProvided | **No element** | unmappable | — | — |
| EvidenceLine.evidenceOutcome | va:EvidenceLine.evidenceOutcome | **No element** | unmappable | — | — |
| StudyResult | va:StudyResult | Observation (GenomicAnnotation) | approximate | medium | focus, ancillaryResults, qualityMeasures have no structural FHIR equivalent |
| StudyResult.focus | va:StudyResult.focus | Observation.focus | partial | medium | FHIR Observation.focus is a Reference; VA-Core focus can be Entity, Mappable Concept, or IRI |
| StudyResult.sourceDataSet | va:StudyResult.sourceDataSet | **No standard element** | unmappable | — | — |
| StudyResult.ancillaryResults | va:StudyResult.ancillaryResults | **No standard element** | unmappable | — | Custom key-value fields; no FHIR equivalent |
| StudyResult.qualityMeasures | va:StudyResult.qualityMeasures | Observation.note | approximate | low | Structured quality metadata flattened to free text |
| Contribution | va:Contribution | Provenance | partial | medium | — |
| Contribution.contributor | va:Contribution.contributor | Provenance.agent.who | exact | high | Reference to Practitioner / Organization / Device |
| Contribution.activityType | va:Contribution.activityType | Provenance.activity | partial | medium | Free string in VA-Core; CodeableConcept in FHIR — code system alignment required |
| Contribution.date | va:Contribution.date | Provenance.occurredDateTime | exact | high | — |
| Agent | va:Agent | Practitioner / Organization / Device | exact | high | Direct IRI → FHIR resource reference |
| Proposition | va:Statement.proposition | Observation.code + Observation.value[x] | approximate | medium | Proposition-as-entity framing lost; becomes a flat code/value pair |
| Variation (VRS) | va:Variation | Observation (Variant profile) | partial | medium | VRS digest-based allele IDs have no FHIR home; HGVS component slots map well |
| Variation — HGVS c. | va:Variation.expressions[c.] | Variant.component:representative-coding-hgvs | exact | high | — |
| Variation — HGVS g. | va:Variation.expressions[g.] | Variant.component:genomic-hgvs | exact | high | — |
| Variation — reference sequence | va:Variation.sequenceReference | Variant.component:genomic-ref-seq | exact | high | — |
| Variation — assembly | va:Variation.assembly | Variant.component:reference-sequence-assembly | exact | high | GRCh37 / GRCh38 |
| Variation — chromosome | va:Variation.chromosome | Variant.component:chromosome-identifier | exact | high | — |
| Variation — cytogenetic location | va:Variation.cytoband | Variant.component:cytogenetic-location | exact | high | — |
| Variation — VRS digest ID | va:Variation.id (ga4gh:VA.<digest>) | **No standard element** | unmappable | — | GA4GH digest-based IDs have no GRIG slot without extension |
| Variation — interbase coordinates | va:Variation.location.start / .end | Variant.component:exact-start-end | partial | medium | VRS is 0-based interbase; FHIR does not mandate a coordinate system — off-by-one risk |
| Condition | va:Condition | DiagnosticImplication.component:predicted-phenotype OR TherapeuticImplication.component:phenotypic-treatment-context | partial | medium | Context (diagnostic vs therapeutic) determines which component receives the condition |
| ConditionSet | va:ConditionSet | **UNMAPPABLE** | unmappable | — | AND/OR membership logic over a set of conditions has no FHIR equivalent |
| Therapeutic | va:Therapeutic | TherapeuticImplication.component:medication-assessed OR component:therapy-assessed | partial | medium | IRI/Mappable Concept → CodeableConcept; reference via medication-assessed-reference extension |
| TherapyGroup | va:TherapyGroup | TherapeuticImplication.component:medication-assessed (repeated) | approximate | low | AND/OR combination operator unrepresentable; two components cannot encode co-administration semantics |
| TherapyGroup.membershipOperator | va:TherapyGroup.membershipOperator | **No element** | unmappable | — | AND (combination) vs OR (alternative) cannot be encoded without custom extension |
| Gene | va:Gene | Variant.component:gene-studied | partial | high | HGNC symbol → CodeableConcept; IRI-level identity not preserved |

---

## Inline Examples

### Statement → DiagnosticImplication

```json
// VA-Core Statement (ACMG-style pathogenicity assertion)
{
  "type": "Statement",
  "id": "stmt-001",
  "proposition": {
    "type": "VariantPathogenicityProposition",
    "variant": { "id": "ga4gh:VA.abc123" },
    "condition": {
      "primaryCoding": { "code": "OMIM:143100", "label": "Hereditary Breast Cancer" }
    },
    "predicate": "isCausalFor"
  },
  "direction": "supports",
  "strength": { "primaryCoding": { "code": "likely", "label": "Likely pathogenic" } },
  "classification": { "primaryCoding": { "code": "LP", "label": "Likely Pathogenic" } },
  "hasEvidenceLines": [{ "id": "evl-001" }]
}

// Target FHIR — DiagnosticImplication (R4, GRIG 4.0.0-cibuild)
{
  "resourceType": "Observation",
  "id": "stmt-001",
  "meta": {
    "profile": ["http://hl7.org/fhir/uv/genomics-reporting/StructureDefinition/diagnostic-implication"]
  },
  "status": "final",
  "category": [
    { "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "laboratory" }] },
    { "coding": [{ "system": "http://hl7.org/fhir/uv/genomics-reporting/CodeSystem/tbd-codes-cs", "code": "GE" }] }
  ],
  "code": { "coding": [{ "system": "http://loinc.org", "code": "diagnostic-implication" }] },
  "derivedFrom": [{ "reference": "Observation/variant-001" }],
  "component": [
    {
      "code": {
        "coding": [{ "system": "http://loinc.org", "code": "53037-8", "display": "Genetic variation clinical significance" }]
      },
      "valueCodeableConcept": {
        "coding": [{ "system": "http://loinc.org", "code": "LA26332-9", "display": "Likely pathogenic" }]
      }
    },
    {
      "code": {
        "coding": [{ "system": "http://loinc.org", "code": "81259-4", "display": "Phenotype" }]
      },
      "valueCodeableConcept": {
        "coding": [{ "system": "http://omim.org", "code": "143100", "display": "Hereditary Breast Cancer" }]
      }
    }
  ]
}
// LOSS: Statement.direction ("supports"), Statement.score, Statement.specifiedBy,
//       Statement.aliases, and all EvidenceLine edge semantics are silently dropped.
```

### Contribution → Provenance

```json
// VA-Core Contribution
{
  "type": "Contribution",
  "id": "contrib-001",
  "contributor": { "id": "agent-jane", "type": "Agent", "name": "Jane Smith" },
  "activityType": "curation",
  "date": "2024-11-01T12:00:00Z"
}

// Target FHIR — Provenance
{
  "resourceType": "Provenance",
  "id": "contrib-001",
  "target": [{ "reference": "Observation/stmt-001" }],
  "occurredDateTime": "2024-11-01T12:00:00Z",
  "activity": { "coding": [{ "display": "curation" }] },
  "agent": [{ "who": { "reference": "Practitioner/agent-jane" } }]
}
// LOSS: Contribution.name, description, aliases have no Provenance equivalent.
//       activityType is a free string in VA-Core; code system alignment required for round-trip fidelity.
```

### VRS Allele → FHIR Variant

```json
// GA4GH VRS Allele
{
  "id": "ga4gh:VA.abc123",
  "type": "Allele",
  "location": {
    "type": "SequenceLocation",
    "sequenceReference": { "refgetAccession": "SQ.IIB53T8CNeJJdUqzn9V_JnRtQadwWCbl", "type": "SequenceReference" },
    "start": 32936731,
    "end": 32936732
  },
  "state": { "sequence": "T", "type": "LiteralSequenceExpression" }
}

// Target FHIR — Variant Observation (R4, GRIG 4.0.0-cibuild)
{
  "resourceType": "Observation",
  "meta": { "profile": ["http://hl7.org/fhir/uv/genomics-reporting/StructureDefinition/variant"] },
  "status": "final",
  "category": [
    { "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "laboratory" }] },
    { "coding": [{ "system": "http://hl7.org/fhir/uv/genomics-reporting/CodeSystem/tbd-codes-cs", "code": "GE" }] }
  ],
  "code": { "coding": [{ "system": "http://loinc.org", "code": "69548-6", "display": "Genetic variant assessment" }] },
  "valueCodeableConcept": { "coding": [{ "system": "http://loinc.org", "code": "LA9633-4", "display": "Present" }] },
  "component": [
    {
      "code": { "coding": [{ "system": "http://loinc.org", "code": "81252-9", "display": "Discrete genetic variant" }] },
      "valueCodeableConcept": { "coding": [{ "system": "http://varnomen.hgvs.org", "code": "NM_000059.3:c.5266dup" }] }
    },
    {
      "code": { "coding": [{ "system": "http://loinc.org", "code": "81301-4", "display": "Variant exact start-end" }] },
      "valueRange": { "low": { "value": 32936731 }, "high": { "value": 32936732 } }
    }
  ]
}
// LOSS: VRS digest ID (ga4gh:VA.abc123) has no standard FHIR home.
//       VRS uses 0-based interbase; FHIR does not mandate a coordinate system —
//       off-by-one transformation must be explicitly documented by implementers.
```

### TherapyGroup → FHIR (hard case — semantic loss)

```json
// VA-Core TherapyGroup (combination regimen)
{
  "type": "TherapyGroup",
  "therapies": [
    { "primaryCoding": { "system": "http://www.nlm.nih.gov/research/umls/rxnorm", "code": "1860484", "label": "olaparib" } },
    { "primaryCoding": { "system": "http://www.nlm.nih.gov/research/umls/rxnorm", "code": "448779",  "label": "bevacizumab" } }
  ],
  "membershipOperator": "AND"
}

// Target FHIR — TherapeuticImplication (best available; semantic loss)
{
  "component": [
    {
      "code": { "coding": [{ "system": "http://loinc.org", "code": "51963-7", "display": "Medication assessed" }] },
      "valueCodeableConcept": { "coding": [{ "system": "http://www.nlm.nih.gov/research/umls/rxnorm", "code": "1860484", "display": "olaparib" }] }
    },
    {
      "code": { "coding": [{ "system": "http://loinc.org", "code": "51963-7", "display": "Medication assessed" }] },
      "valueCodeableConcept": { "coding": [{ "system": "http://www.nlm.nih.gov/research/umls/rxnorm", "code": "448779", "display": "bevacizumab" }] }
    }
  ]
}
// CRITICAL LOSS: The "AND" (co-administration) operator is unrepresentable.
// A consumer cannot distinguish a combination regimen from two independent alternatives
// using standard GRIG elements alone. Custom extension required.
```

---

## Unmappable Concepts

| Concept | Explanation |
|---|---|
| **EvidenceLine** | An independent argument entity with directed, weighted links from evidence items to a proposition. FHIR has no structural equivalent. `Observation.derivedFrom` carries flat references but cannot encode direction (supports/disputes) or strength per argument line. |
| **EvidenceLine.directionOfEvidenceProvided** | supports/disputes/neutral per evidence line — no FHIR slot at any level. |
| **EvidenceLine.strengthOfEvidenceProvided** | Strength per evidence line — no FHIR slot. |
| **EvidenceLine.scoreOfEvidenceProvided** | Numeric per-line score — no FHIR slot. |
| **EvidenceLine.evidenceOutcome** | Summary outcome term per line — no FHIR slot. |
| **Statement.score** | Numeric quantitative evidence-strength score on the Statement. No standard GRIG component or extension provides this. |
| **Statement.specifiedBy** | The method/protocol used to produce the statement (e.g., ACMG 2015 SVI classification rules). ServiceRequest captures the lab order, not the interpretive method. |
| **Statement.aliases** | No label or alias field exists on Observation. |
| **ConditionSet.membershipOperator** | AND/OR logic over a set of conditions has no FHIR equivalent in GRIG profiles. |
| **TherapyGroup.membershipOperator** | Combination therapy (AND) vs. alternative therapy (OR) semantics cannot be encoded with repeated `medication-assessed` components. |
| **VRS allele digest ID** | `ga4gh:VA.<digest>` identifiers produced by VRS normalization have no standard FHIR identifier type or GRIG element. |
| **StudyResult.sourceDataSet** | The originating dataset for a study result has no FHIR equivalent. |
| **StudyResult.ancillaryResults** | Custom key-value supplementary findings; no FHIR structural equivalent. |

---

## Structural Mismatches

| Problem | Details |
|---|---|
| **Observation.derivedFrom cannot carry edge semantics** | VA-Core EvidenceLine carries `directionOfEvidenceProvided` and `strengthOfEvidenceProvided` per evidence item. FHIR `derivedFrom` is a plain reference list. The argument graph collapses to a flat link and all edge semantics are silently dropped. |
| **Proposition is a first-class entity in VA-Core; FHIR has no equivalent** | VA-Core separates the Proposition (possible fact under assessment) from the Statement (claimed truth). FHIR Observation merges both into `code` + `value[x]`. Querying all propositions regardless of assertion status is structurally impossible in FHIR. |
| **Statement.direction is semantically orthogonal to Observation clinical-significance** | VA-Core `direction` encodes epistemological stance (supports/disputes/neutral toward the proposition). FHIR `clinical-significance` (LOINC LL4034-6) encodes ACMG pathogenicity classifications. These are different semantic registers — mapping one to the other papers over a conceptual gap rather than resolving it. |
| **Contribution.activityType has no required binding** | VA-Core `activityType` is a free string. FHIR `Provenance.activity` is a CodeableConcept with no required binding in R4. Round-tripping curator role codes requires out-of-band code system agreement. |
| **VRS interbase coordinates vs FHIR coordinate system** | VRS uses 0-based interbase coordinates. FHIR does not mandate a coordinate system in `Variant.component:exact-start-end`. Implementers must explicitly transform and document, or silently introduce off-by-one errors. |

---

## Recommended Implementation Strategy

Adopt a **Statement-centric node mapping**: map VA-Core `Statement` to `DiagnosticImplication` or `TherapeuticImplication` based on the Proposition predicate type, map `Variation` to `Variant`, and link via `Observation.derivedFrom`. Accept that `EvidenceLine` edge semantics are structurally lost in base GRIG — if per-line direction and strength are clinically required (e.g., ClinGen SVI evidence tracking), define a custom `EvidenceLine` extension on `Observation` carrying `directionOfEvidenceProvided` and `strengthOfEvidenceProvided` as coded elements. For `TherapyGroup` AND/OR combinatorial logic, use `PlanDefinition.action.selectionBehavior` as an interim home until GRIG addresses this gap natively.

---

## Sources

- https://va-spec.ga4gh.org/en/latest/core-information-model/index.html
- https://va-spec.ga4gh.org/en/latest/core-information-model/entities/information-entities/statement.html
- https://va-spec.ga4gh.org/en/latest/core-information-model/entities/information-entities/evidence-line.html
- https://va-spec.ga4gh.org/en/latest/core-information-model/entities/information-entities/study-result.html
- https://va-spec.ga4gh.org/en/latest/core-information-model/entities/contribution.html
- https://va-spec.ga4gh.org/en/latest/core-information-model/domain-entities.html
- https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-diagnostic-implication.html
- https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-therapeutic-implication.html
- https://build.fhir.org/ig/HL7/genomics-reporting/StructureDefinition-variant.html
