# ARM-CCO Exploration

## Background

### What is BIBFRAME?

### What is BIBFRAME-ARM Extension?

### BIBRAME-ARM Position Paper V.2 (Unpublished?)
Position paper v2 surfaces several issues. It argues that:
1. ARM 1.0 built its own models (Section 1), which is possibly redundant. 
"This approach is suboptimal and fails to leverage work that has been done in upper-level and related domain models."

2. BIBFRAME has various gaps. 
- "BIBFRAME has class-specific role and genre vocabularies but no general property for linking a resource to a controlled vocabulary term that classifies it."
- "bf:Event is scoped to subject events, meaning events that resources are about … It is not a class for events in the resource’s own life."
- etc etc
- Measurement: "BIBFRAME provides bf:Dimensions as a literal-valued property and little else. There is no structured representation of magnitudes, units, or quantity kinds."

3. Measurement is not ARM's job (Section 7)
"ARM could define its own measurement vocabulary. It should not. Measurement is a generic pattern that has been carefully modelled in established ontologies."

"None of these is ARM’s domain. Art and rare materials is."

## Problem Statement
ARM 1.0 uses its own measurement model, which the v2 position paper calls "suboptimal" because it "fails to leverage work that has been done in upper-level and related domain models." The position paper recommends reusing an established model instead. It also warns that reuse carries commitments ARM cannot partly accept: "There is no partial commitment to the affected resources." The paper never tests whether any outside model can carry ARM's measurement data, or what reusing one would cost.

## Purpose of the Project (Subject to Change)
It intends to use the tools taught in past projects (LLM-assisted mapping, OWL reasoning, SHACL validation, SPARQL quality checks, and CI automation) to determine where ARM's measurement model and CCO's align, where they conflict, and see what other information come out it.

## Steps

## Issues Encountered

## Tools Used

## Consulted Sources

