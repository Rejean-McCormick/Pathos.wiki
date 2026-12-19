# Repository and workspace

## Pathos source repository

```text
Pathos/
  compiler/
    canon/            # Empty canonical artifact index and placeholders
    contracts/        # Pinned Framework contract
    design/           # Design and readiness proposals
    docs/             # Detailed technical documentation
    sources/          # Source inventory and acquisition metadata
    tests/            # Compiler and intake unit tests
    tools/            # Intake, compiler, review and native draft tooling
    validation/       # Captured validation evidence
  staging/
    build_staging.py
    verify_staging.py
  medical/
    build_medical.py
    read_medical.py
    test_medical.py
  README.md
  .gitignore
```

The tree highlights core source components. Local snapshot and Git automation helpers are not part of the knowledge pipeline. The source catalogue and validation reports are metadata, not canonical data; inspect them before disclosure.

## Local integration workspace

In the aligned installation, the code repository lives beside Klinik, not inside the medical data directories.

```text
Klinik-workspace/
  Klinik/                  # Application repository
  Klinik.wiki/             # Application documentation repository
  Pathos/                  # Knowledge pipeline repository
  LevelUpDiag/              # Engineering diagnostics (Klinik-Pathos-Diag)
  Data/
    Sources/               # Medical source packages and local intake
    Pathos-Staging-01/      # Prepared private staging release
    Pathos-Medical-02/      # Private medical read model release
    ReferenceData/         # Other Klinik reference assets
  Runtime/                 # Local Python runtime
```

The workspace root name above is illustrative. No junction or duplicated data directory is needed in the documented layout. Data and Runtime are local operational assets, not source repositories.

## GitHub boundaries

The three project code repositories are Klinik, Pathos and Klinik-Pathos-Diag. Their Wikis are documentation surfaces associated with those repositories, not additional application components. Do not add local databases, downloaded source packages, runtime environments or private review exports to Git.

See [Governance and publication](Governance-and-Publication) before publishing source or documentation.
