# Klinik integration

Klinik uses Pathos as a medical reference while keeping the application and medical knowledge preparation independently maintainable.

## Local integration

The current local launcher passes two explicit data roots to Klinik:

| Input | Location relative to workspace |
| --- | --- |
| Medical root | `Data/Pathos-Medical-02` |
| Staging root | `Data/Pathos-Staging-01` |

The required read surfaces are the medical read-model database, the layered staging database and the identity overlay. The launcher validates the expected inputs before starting local review. Klinik additionally uses its own reference projection, terminology index and other reference assets under `Data/ReferenceData`.

Local simulation routes:

- Studio: `http://127.0.0.1:8009/studio`
- Embedded Pathos workshop: `http://127.0.0.1:8009/pathos-workshop`
- Standalone Pathos workshop: `http://127.0.0.1:8016/pathos-workshop`

The workshop runs through the Klinik application. Pathos itself is a source and data pipeline, not a separate web-service repository. The local review access control and any temporary tokens belong to the application runtime; never share them or put them in documentation.

## Responsibility boundary

The Pathos side returns candidate evidence and provenance. Klinik owns the simulation context, patient-specific observations and any decision policies. Pathos does not store patient information, diagnose a person or make a ranked differential diagnosis.

Do not treat a source association as a causal rule or a negative annotation as diagnostic exclusion. A frequency among affected patients is conditional on that disease, not a calibrated probability that a person has it.

## Local readiness

The launcher has passed both Studio and Pathos preflight checks after the workspace relocation. The Studio was observed starting before the final relocation. The preflight is not an HTTP end-to-end test; verify a live local launch and the review interactions separately before declaring a working deployment.

Use synthetic cases only. See [Validation and roadmap](Validation-and-Roadmap).
