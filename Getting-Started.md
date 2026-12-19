# Getting started

This guide assumes the aligned local workspace already contains the existing verified data releases and Python runtime. Cloning source alone does not supply these databases. Do not download or reconstruct unknown source inputs automatically.

## 1. Check the compiler

From the workspace root in PowerShell 7:

```powershell
$Root = (Get-Location).Path
$Python = Join-Path $Root 'Runtime/Scripts/python.exe'
Push-Location (Join-Path $Root 'Pathos/compiler')
try {
    & $Python -B tools/kristal.py check .
    if ($LASTEXITCODE -ne 0) { throw 'Structure check failed' }
    & $Python -B -m unittest discover -s tests
    if ($LASTEXITCODE -ne 0) { throw 'Compiler tests failed' }
} finally {
    Pop-Location
}
```

The structure check verifies the workspace envelope, not clinical validity. Python 3.12 is the existing local runtime. The source intake and compiler use Python's standard library (documented minimum 3.10); staging uses NetworkX, and native contract validation needs the appropriate Framework, Kit and schema dependencies.

## 2. Inspect the medical reader

```powershell
& $Python -B "$Root/Pathos/medical/read_medical.py" --help
& $Python -B "$Root/Pathos/medical/read_medical.py" --db "$Root/Data/Pathos-Medical-02/medical-read-model.sqlite3" profile 'ORPHA:558'
```

The source key is an illustrative lookup, not a patient case or a promise of coverage. Empty results are possible. The `feature` and `qid` modes follow the same command shape. Use `--base` before the subcommand only with the matching verified Staging 01 input. See [Staging and medical read model](Staging-and-Medical-Read-Model).

Run the original data-dependent medical test suite in the existing release directory, which contains the matching reader, builder and SQLite data:

```powershell
Push-Location "$Root/Data/Pathos-Medical-02"
try {
    & $Python -B -m unittest discover -s . -p test_medical.py
    if ($LASTEXITCODE -ne 0) { throw 'Medical tests failed' }
} finally {
    Pop-Location
}
```

## 3. Verify and launch the local application

```powershell
& $Python -B "$Root/Lancer-Klinik.py" --mode studio --check
& $Python -B "$Root/Lancer-Klinik.py" --mode pathos --check
```

Successful checks do not start a server. To start the existing simulation, omit `--check` for one mode. Open the URL printed by the launcher, and stop with Ctrl+C.

## 4. Rebuild only when needed

The following commands illustrate verified local build inputs. A rebuild must write a new output outside Git. Set both paths to actual existing source inputs before running. Do not overwrite the installed data releases.

```powershell
$Sources = Join-Path $Root 'Data/Sources'
$LegacyIndex = Read-Host 'Absolute path to verified MediKristal index'
$Intake = Join-Path $Sources ('intake-' + (Get-Date -Format 'yyyyMMdd-HHmmss-fff') + '.sqlite3')
$CompileOut = Join-Path $Sources ('compile-' + (Get-Date -Format 'yyyyMMdd-HHmmss-fff'))
& $Python -B "$Root/Pathos/compiler/tools/pathos_intake.py" --sources $Sources --medical-index $LegacyIndex --output $Intake
if ($LASTEXITCODE -ne 0) { throw 'Intake failed' }
& $Python -B "$Root/Pathos/compiler/tools/pathos_compile.py" --intake $Intake --output $CompileOut
```

Use `--wikidata-dump` only with an existing verified dump, in a fresh output directory. The compiler does not download the dump. Consult `compiler/docs/11_COMPILER.md` for the native review/export requirements.

For a medical read-model rebuild from the pinned Staging 01 databases:

```powershell
$Base = "$Root/Data/Pathos-Staging-01/private-data/pathos-layered.sqlite3"
$Overlay = "$Root/Data/Pathos-Staging-01/private-data/identity-overlay.sqlite3"
$Out = "$Root/Data/medical-rebuild-$(Get-Date -Format 'yyyyMMdd-HHmmss-fff').sqlite3"
& $Python -B "$Root/Pathos/medical/build_medical.py" --base $Base --identities $Overlay --out $Out
```

The medical builder rejects mismatched hashes. The staging builder and verifier have additional dependencies; use their `--help` output and the matching release documentation rather than guessing the scope, Framework or Kit paths. Do not swap the running release to a rebuilt database until it has been independently checked.
