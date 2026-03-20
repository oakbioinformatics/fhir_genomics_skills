# CLAUDE.md

This is a FHIR skill toolkit for Claude Code. The skills in this repo target unsolved barriers or problems relating to FHIR related to clinical genomics interoperability, HL7 spec gaps, tooling workflows, and terminology alignment.

## Skills

The following skills are active in this project. Claude Code loads them automatically at session start. Always read the relevant SKILL.md before responding to any task in its domain.

| Skill | Path | Trigger |
|-------|------|---------|
| crosswalk | `crosswalk/SKILL.md` | Any FHIR ↔ genomics mapping, crosswalk, or profile accuracy task |

---

## Global Rules

These apply across all skills in this repo.

1. **Fetch before answering.** Never make a claim about a FHIR element path, cardinality, binding, profile requirement, or mapping gap from training data. Always `web_fetch` the canonical URL from the skill's profile registry first.

2. **Cite your source.** Every spec claim must include the URL it was fetched from.

3. **Flag unmappable concepts explicitly.** Never silently drop concepts that have no adequate FHIR targets. Surface them in the output and explain the gap/why it has no adequate target.

4. **Distinguish R4 vs R5.** If a constraint differs between versions, call it out. Also make sure to always explicitly state which version of FHIR is being mapped to.

5. **Never paper over known hard cases.** For mappings with known structural problems that have no clean solution, such as: EvidenceLine (SEPIO), Observation.derivedFrom not carrying edge semantics, VRS allele normalization has no FHIR home without extension. Flag them rather than resolving them arbitrarily.


## Slash Commands

| Command | Skill | Usage |
|---------|-------|-------|
| `/crosswalk <source> <target>` | crosswalk | Structured crosswalk table between two systems |
| `/profile-check <profile> <element-path>` | crosswalk | Verify element exists, cardinality, binding |
| `/narrative-check <resource-or-profile>` | crosswalk | Fetch and summarize official narrative for a profile |
