# parity

[![build](https://github.com/dsdevq/parity/actions/workflows/ci.yml/badge.svg)](https://github.com/dsdevq/parity/actions/workflows/ci.yml)
[![release](https://img.shields.io/github/v/release/dsdevq/parity)](https://github.com/dsdevq/parity/releases)
[![.NET 10](https://img.shields.io/badge/.NET-10-512bd4)](https://dotnet.microsoft.com/download/dotnet/10.0)
[![license: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**Prove a rewrite's spec covers everything the legacy screen did.**

**Status:** frozen, maintained on request.

![parity probing and extracting the bundled sample legacy project, then gating a spec that passes and one with a rule removed](docs/assets/parity-run.gif)

The run above is on the bundled `fixtures/SampleLegacy`: probe the project, extract all twelve forms, gate a
spec that covers one form, then delete one rule and watch the gate fail. [Quickstart on the fixture](#quickstart-on-the-fixture) runs the same steps on one form.

One tool, one purpose: reverse-engineer a legacy WinForms module into a **citable manifest**, and
refuse any spec written from it that does not **cover** that manifest. It exists so that an agent
porting a legacy screen never has to guess, because everything it may claim has an id and a line.

It is not a converter, not a code generator, not a code-search index. It produces facts about one
module, deterministically, and checks a human-readable spec against them. Where the legacy client talks to
a backend host that logs its calls, it also records each scenario's calls once and diffs the new client's
calls against them, so a port is checked against what the legacy client actually sends (`docs/oracle.md`).

```
legacy csproj ──extract──> manifests/<Form>.json + .md   (deterministic, cited, complete or loudly incomplete)
                                    │
             human + agent ──specify──> spec/<Form>.md    (rules: given/when/then, every rule cites manifest ids)
                                    │
                           ──lint --gate──> green or a list of what is not covered
                                    │
                    agent ──implement──> Angular (or anything) from the spec only; tests carry rule ids
```

## Why

A large legacy solution cannot be loaded, read, or remembered by a model. An
agent told to "port this form" opens a 5,000-line file, reads part of it, and extrapolates the rest.
The result looks right and is wrong somewhere, and nothing it learned survives the session.

WinForms is regular enough to be parsed instead of read. `InitializeComponent` is serialized code:
every control, property, binding and event wiring is one statement with a known shape. Handlers
are methods with a resolvable call graph. So the facts can be extracted once by a tool, given stable
ids, and the agent's job shrinks to writing rules that cite those ids. A lint then computes coverage
from the manifest, which the agent cannot shrink.

## Results

Numbers from the bundled sample project, `fixtures/SampleLegacy`, on a Linux machine with the .NET 10 SDK. The
extract row is `bin/parity extract --config fixtures/extract.config.json --module PolicyWizard` (all forms). The
gate rows lint the bundled spec as in the quickstart; the last row deletes the rule
`R-PolicyWizardStep3-004` first:

| Step | Result |
|---|---|
| `parity probe` | 43 files, 1,999 lines, 12 designer files, 504 `InitializeComponent` statements, 43 event wirings |
| `parity extract`, all 12 forms | 107 controls, 59 events, 59 handlers, 21 methods, 12 service calls, 1 dynamic control |
| Extract cost | 42 of 43 files loaded, 1.1 s, 123 MB peak memory |
| Not interpreted | 0 raw statements; 4 diagnostics, each one named in the manifest |
| `parity lint --gate` on the bundled spec for `PolicyWizardStep3` | 12 rules, 0 errors, 1 warning, 4 fixtures (0 synthetic) |
| The same spec with `R-PolicyWizardStep3-004` deleted | 2 errors (`COV-EVENT`, `COV-HANDLER`), exit code 1 |

The last row is the point: a missing rule cannot go unnoticed, because coverage is computed from the manifest.
These are fixture figures, not a claim about any real codebase.

## What you get

| Artifact | Produced by | Contents |
|---|---|---|
| `manifests/<Form>.json` | `parity extract` | control tree (incl. DevExpress layout items and grid columns), resx captions, event wiring from designer, code-behind, lambdas, overrides and constructors, per-handler source slice with controls read and written, calls, service-boundary calls with argument text, transitive methods to a bounded depth with their slices, bindings, provider validation rules, controls created at runtime, constants and resource texts with their values, and everything it could not interpret under `raw` and `diagnostics` |
| `manifests/<Form>.md` | same run | the same, rendered for an agent to read instead of the legacy file |
| `manifests/<Form>.prev.json` | a re-extract that changed the manifest | the previous manifest, one generation, so `parity diff` and `parity rebind` need no git |
| `module.json` | same run | forms, every service call id, exact and near duplicate handlers across forms |
| `evidence/<Form>.json` | `parity evidence add` | quoted legacy lines the manifest lacks (a model class, a config value), each an `ev:` id with its file, range, quote hash and source revision |
| `fixtures/<name>.json` | your recorder; `parity fixture scaffold` for synthetic variants | one service reply each: `recorded` on a date, or `synthetic` with the outcome `variant` it stands for, labelled so lint can tell them apart |
| `spec/<Form>.md` | you + agent | field inventory, rules with citations, no-behavior list, service calls with fixtures, open questions |
| lint findings | `parity lint` | `file:line CODE message`, exit 1 on errors |
| manifest diff | `parity diff <old.json> <new.json>` | controls, events, bindings, validation rules, handlers, methods, service calls, dynamic UI, raw and diagnostics, variant deltas and factories added / removed / changed by id, exit 1 when they differ |
| `registry/*.json` | the `map` phase, `parity registry` | the context around the units: scenarios, decisions, each service's error cases; checked against the extract and STALE after a re-extract until reviewed (`docs/adopt.md`, The map phase and the registries) |
| `recordings/<scenario>/` | `parity oracle export`, in the record phase | one scenario's calls from the host's per-call log: an ordered index, a request, reply and dataset file per call, provenance, redacted and sealed (`docs/oracle.md`) |
| oracle diff, `verified/<scenario>.json` | `parity oracle diff`, `parity oracle verify` | the new client's calls against the recording, a work list by call and field (`--json`: per call, for a program); verify runs the scenario's tests and, only when they pass with an empty diff, sets the scenario's `lastVerified` |
| rebind | `parity rebind <spec.md>` | a `STALE` spec moved to the new hash when nothing it cites changed, else the affected rules as a work list (exit 1) |

Every id is stable and citeable: `ctrl:Form/field`, `dyn:Form/handler/local`, `evt:Form/field.Event`,
`handler:Form/method`, `method:Namespace.Type.Method(params)`, `svc:IService.Method`. Every item
carries `file:start-end`. The spec cites ids, never line numbers, so a citation either resolves or fails.
A fact outside the manifest is cited the same way, through an `ev:Form/n` record whose quoted lines lint
re-reads and re-hashes, so evidence either still matches the source or is `EV-STALE`.

## Install

Needs the .NET 10 SDK to build, or nothing at all if you take a release binary. All commands in this
file are POSIX shell; on Windows run them from Git Bash (installed with Git for Windows). The only
Windows-native entry point is `bin\parity.cmd`, which wraps the debug build.

```sh
git clone https://github.com/dsdevq/parity && cd parity
dotnet build            # builds the tool, the stub assembly and the synthetic legacy fixture
dotnet test             # tests over the fixture: extraction, duplicates, every lint code
bin/parity --help       # Windows: bin\parity.cmd --help
```

Self-contained single binary for a machine without the SDK (for example a locked-down laptop):

```sh
bin/publish.sh win-x64        # -> dist/win-x64/parity.exe (also linux-x64, osx-arm64)
```

Tagged releases publish the same binaries as GitHub release assets.

## Quickstart on the fixture

```sh
bin/parity probe   fixtures/SampleLegacy/SampleLegacy.csproj
bin/parity extract --config fixtures/extract.config.json --module PolicyWizard --forms 'PolicyWizardStep3'
less .out/legacy/PolicyWizard/manifests/PolicyWizardStep3.md
```

`examples/PolicyWizard/spec/PolicyWizardStep3.md` is a complete spec for that manifest. To lint it:

```sh
mkdir -p .out/legacy/PolicyWizard/spec && cp -r examples/PolicyWizard/fixtures .out/legacy/PolicyWizard/
sed "s/sha256:0000000000000000/$(bin/parity hash .out/legacy/PolicyWizard/manifests/PolicyWizardStep3.json)/" \
    examples/PolicyWizard/spec/PolicyWizardStep3.md > .out/legacy/PolicyWizard/spec/PolicyWizardStep3.md
bin/parity lint .out/legacy/PolicyWizard/spec/PolicyWizardStep3.md --gate
```

Then delete a rule and run it again to see what the gate says.

## Quickstart on your project

1. **Probe first.** `parity probe path/to/Legacy.csproj --forms 'YourForm*'` prints counts and the
   distinct statement shapes inside `InitializeComponent` with identifiers and literals replaced. It
   needs no references and no build. If a shape in that list is not one the extractor knows, you
   will see it later under `raw`; this is also what you paste into an issue.
2. **Write `extract.config.json`** from `templates/extract.config.json`: the csproj, the references,
   the project's own built DLL as `selfAssembly`, your form base types, and the **service boundary**:
   the namespaces or proxy types that constitute the old API client. The boundary is what turns a
   call into a `svc:` id. For references prefer `referencesFromProject: true` with `referenceDirs`
   pointing at the project's output folder: the tool then loads exactly the DLLs the csproj names.
   **Never glob a solution-wide output folder**: every DLL in it is loaded, and a virus scanner makes
   each one slower. The csproj's own references are enough.
3. **Copy `templates/control-categories.json`** next to it and add your custom controls. Categories
   decide which controls must appear in a spec and are shared with any scaffolding step.
4. **Extract one small form**, not the biggest one. Check the summary line: `raw` and `diag` must be
   zero or explained. If they are not, the extractor has a hole; file it before writing any spec.
   `parity report manifests/<Form>.json` prints the raw statements, diagnostics and unresolved calls
   with identifiers removed, which is what goes into the issue.
5. **Specify** from `manifests/<Form>.md` only, using `templates/spec.md`. Run `parity lint` until
   green, get the spec reviewed by someone who knows the business, set `status: reviewed`. When a rule
   needs a fact the manifest lacks, record it before specifying:
   `parity evidence add <Form> <file>:<start>-<end> --note <text>` prints an `ev:<Form>/<n>` the rule
   cites beside its handler (`docs/spec.md`, Evidence).
6. **Gate**: `parity lint spec/<Form>.md --gate`. Every control, event, handler and service call is
   accounted for or the gate is red. A reply the host cannot be made to return (invalid, blank) is a
   synthetic fixture: `parity fixture scaffold <svc-id> --from fixtures/<recorded>.json --variant invalid`
   writes a labelled copy to edit, and the gate stays red until it carries `shapeVerified: true` and a
   note (`docs/spec.md`, Fixtures). `--implement <dir>` additionally wants every rule id in the
   title of an active test (`it`, `test`, `describe`, `[Fact]`); `it.todo`, `.skip`, comments and
   constants do not count (`COV-TODO` says where). See `docs/lint.md`.
7. **Re-extract** after a tool upgrade, a config fix or a legacy change. Specs on a changed manifest
   turn `STALE`; `parity rebind spec/<Form>.md` moves each one whose citations did not change and
   lists the rules to re-read for the others. `parity diff manifests/<Form>.prev.json manifests/<Form>.json`
   shows everything that changed.

The pieces that make the phases stick for an agent (skills, a hook that locks the legacy
path during specify and implement, a hook that lints on stop) are in `adopt/`. See `docs/adopt.md`.

## Handoff: setting up in the consuming repo

This section is written to be handed to an agent as is. Each step ends with a check; do not continue
past a failed check. Nothing here touches the legacy repository. "Consuming repo" means the repository
that will hold the new implementation.

**0. Prerequisites**

- Windows: Git for Windows. Run every command in this section from **Git Bash**, not PowerShell;
  the hooks run under its `sh`. Install `jq` (`winget install jqlang.jq`, `scoop install jq`): the guard
  hook needs it to read tool input and refuses every call in specify and implement without it, rather
  than failing open. A `sed` fallback only finds the legacy root, so the refusal can say what is wrong;
  setting `PARITY_LEGACY_ROOT` to the legacy project directory skips that lookup.
- The legacy project must have been **built at least once** so its `bin` folder holds its own DLL and
  every referenced DLL (DevExpress included). parity never builds it; it reads the outputs.
- For a .NET Framework legacy project, the Reference Assemblies folder must exist, typically
  `C:/Program Files (x86)/Reference Assemblies/Microsoft/Framework/.NETFramework/v4.8/`. It ships with
  Visual Studio and with the targeting pack.
- Check: `dotnet --list-sdks` shows a 10.x SDK **or** you have a release binary from
  https://github.com/dsdevq/parity/releases. No admin rights are needed for either.

**1. Get the binary**

- With the SDK: `git clone https://github.com/dsdevq/parity && cd parity && dotnet build && dotnet test`,
  then `bin/publish.sh win-x64` and copy `dist/win-x64/parity.exe` somewhere on PATH. Until you
  publish, `bin/parity` (Git Bash) or `bin\parity.cmd` (cmd/PowerShell) run the debug build.
- Without the SDK: unzip the release for your OS, put `parity` (or `parity.exe`) on PATH.
- Check: `parity --help` prints the usage; `parity probe <any csproj>` prints counts, the csproj's
  resolved `outputPath` (often several levels up: `..\..\..\bin\Debug\`) and its reference counts.
  That `outputPath` is what `referenceDirs` and `selfAssembly` point at.

**2. Lay out the consuming repo**

- From the consuming repo's root: `parity init` (add `--merge` when it reports `would-merge`, `--module <Name>`
  for a module's folders, `--phase-driver` for the one-session-per-phase script), then `parity doctor`.
  `init` installs the skills, hooks, templates and the settings hooks block and writes a config skeleton from
  the legacy csproj, without touching what the repo already has; `docs/adopt.md` ("Setup") says exactly what.
- Check: `parity doctor` prints no `fail`. An unbuilt legacy project, a missing Reference Assemblies folder
  and a missing `jq` all show up here, not as a refusal in the middle of a phase.
- If `legacy/` is ignored by `.gitignore` or `.git/info/exclude`, un-ignore it (`doctor` fails on it): the
  manifests and specs are meant to be committed and reviewed.

**3. Edit `legacy/extract.config.json`** (paths with forward slashes, relative to the file or absolute)

- `project`: the legacy csproj of the module.
- `references`: for a .NET Framework project, the Reference Assemblies folder glob **and** its
  `Facades/*.dll` (both must exist), then optionally the DevExpress install folder if its DLLs are
  not copied to the output folder. Set `includeRuntimeReferences` to `false`.
  For a .NET Core-era project leave `includeRuntimeReferences` true and skip the framework globs.
- `referencesFromProject: true` and `referenceDirs: ["<outputPath from probe>"]`: the DLLs named by
  the csproj's `Reference` and `ProjectReference` items are looked up there. Do not glob the
  solution-wide output folder in `references`; see Memory and speed.
- `selfAssembly`: the legacy project's own DLL in that bin folder.
- `formBaseTypes`: add every custom base form or user control the module derives from, as full
  metadata names. An entry that does not resolve produces a `BASE-UNRESOLVED` diagnostic in every
  manifest, and when no form matches at all the error lists the matched classes with their bases.
- `serviceBoundary`: the namespaces or proxy types that are the old API client. Patterns accept a
  trailing `*`. Everything behind this becomes a `svc:` id. Ask the team if unsure; do not guess.
- `output`: `.` so modules land under `legacy/<Module>/`.
- Check: `parity extract --config legacy/extract.config.json --module Probe --forms '<one small form>'`
  prints a summary row. `diag` must not contain `REF-MISSING` or `TYPE-UNRESOLVED` on framework or
  DevExpress types; if it does, the references list is wrong, fix it before anything else.
  Delete `legacy/Probe/` afterwards.

**4. Probe, then extract one small form for real**

- `parity probe <csproj> --forms '<Form>'` and keep the output; it is what an issue needs.
- `parity extract --config legacy/extract.config.json --module <Module> --forms '<Form>'`.
- Check: `raw` and `diag` are 0. If not, open `legacy/<Module>/manifests/<Form>.md`, sections Raw
  and Diagnostics. Each entry is either a config problem (fix and rerun) or an extractor hole: create
  `legacy/<Module>/extractor-debt.md` from `templates/extractor-debt.md` with one line per entry
  (location or code, owner, date) and file an issue at https://github.com/dsdevq/parity/issues using
  the "Extractor hole" template with the output of `parity report <manifest.json>` and the probe
  shapes. Those two commands are the only sources an issue may quote; the manifest itself contains
  real identifiers.
- Commit `legacy/<Module>/`.

**5. Record fixtures**

- `legacy/<Module>/module.json` lists every `svc:` id. Record at least one real call per id with your
  own runner into `legacy/<Module>/fixtures/<name>.json`, shape per `templates/fixture.json`, the
  `service` field set to the id and `recorded` to the capture date (`synthetic` only for a variant, see Gate).
- Check: `ls legacy/<Module>/fixtures` has a file for every id.
- While `.phase` is still `extract`, quote any legacy fact a rule will need that the manifest lacks:
  `parity evidence add <Form> <file>:<start>-<end> --note <text>` (file relative to the legacy root)
  writes `legacy/<Module>/evidence/<Form>.json` and prints the `ev:` id. It refuses in `specify` and
  `implement`. Commit the evidence file with the manifests.

**6. Specify, then implement, each in a fresh session**

- Write `specify` into `legacy/.phase`, start a new session, run the `parity-specify` skill for the form.
  The guard hook now refuses anything outside the consuming repo, and every MCP code-index tool; that
  is intended (`docs/adopt.md`, "The guard hook").
- Check: `parity lint legacy/<Module>/spec/<Form>.md` prints `0 error(s)`. A human reviews the spec
  against the running legacy app and sets `status: reviewed` with `reviewed-by: <name> <date>`.
- Check: `parity lint legacy/<Module>/spec/<Form>.md --gate` prints `0 error(s)`.
- Write `implement` into `.phase`, new session, `parity-implement` skill. Set `PARITY_IMPLEMENT_DIR` to
  the source directory so the stop hook runs `--implement`.
- Check: `parity lint ... --gate --implement <src dir>` prints `0 error(s)`.

**Known limits, so nobody discovers them the hard way**

- The tool reads Designer files and C# only. Logic that lives behind the proxy (in the old API) shows up
  as a `svc:` call with no client-side rule, which is a correct finding, not a hole.
- Dynamic property names, reflection, and controls instantiated through factories produce
  `unresolved` entries or `dyn:` entries without a container; those are spec open questions.
- Transitive methods stop at `maxCallDepth` (default 2). A `method:` without a source slice means raise
  the depth and re-extract.
- The release binary is about 140 MB because it is self-contained; memory at run time is what matters
  and is printed on every run.

## Memory and speed

The tool never opens the solution and never runs MSBuild. It reads the csproj for the file list,
builds a cheap textual index of which file declares which type, and loads into the compilation
only the files of the targeted forms. It then grows that set round by round from two signals: names
the compiler could not resolve that the index knows, and call-graph targets up to `maxCallDepth`.
Everything else is referenced through `selfAssembly` and the bin folder as metadata. Memory therefore
scales with the module, not the project. Every run prints `files loaded: n of m` and `peak-rss-mb`.

On the fixture: one form, 7 of 43 files loaded, under a second, about 120 MB peak including the
runtime. Every run also prints the reference-load time and a line per round, so a slow run shows
where the time goes. The one way to make it slow is to glob a solution-wide output folder as
references: reference metadata is read lazily but per DLL, and a virus scanner pays per file.
Use `referencesFromProject` or list the project's own output folder.

## The contract, in one table

| Rule | Mechanism |
|---|---|
| Nothing is dropped silently | an uninterpreted designer statement lands in `raw`; an unresolved type, missing resource or unreached method is a diagnostic; the gate refuses both unless acknowledged with an owner and a date in `extractor-debt.md` |
| An agent cannot cite what does not exist | `CITE-UNKNOWN`, `CITE-KIND` |
| Evidence outside the manifest is checkable | `EV-STALE` when the quoted lines moved or changed, `EV-INVALID`, `EV-UNLINKED` for a question closed without an `ev:` id |
| Done is computed, not asserted | `COV-CONTROL`, `COV-EVENT`, `COV-HANDLER`, `COV-SERVICE`, `COV-DYNAMIC`, `COV-RAW`, `VAR-UNCOVERED` (tenant variants), all computed from the manifest |
| A spec is bound to one manifest | `STALE` on hash mismatch; `parity rebind` moves it only when nothing it cites changed |
| Facts, not guesses | `HEDGE` rejects probably / likely / assume / should / seems / typically / usually / maybe / might; uncertainty goes under Open questions, which keeps the gate closed |
| Decisions are owned | `DROP-REASON` for dropped controls and quirks; `STATUS` requires a named reviewer and a date |
| Implementation traces to rules | `COV-TEST` wants each `R-` id in the title of an active, non-skipped test |
| Behaviour is checked against the legacy client's wire calls | `parity oracle verify`: a recorded scenario is verified only by green tests and an empty diff; recordings are sealed and read-only outside the record phase; a normalization rule needs a `dec:` decision (`NORM-UNDECIDED`); a hand-set `lastVerified` is `SCENARIO-VERIFY-UNBACKED` |

Full list: `docs/lint.md`.

## Feedback loop

The tool is developed against a synthetic legacy project (`fixtures/SampleLegacy`) that reproduces
messy patterns: partial classes across three files, DevExpress `LayoutControl` trees, resx captions,
controls built in handlers, duplicated client search, a hand-rolled wizard controller. It cannot see
your code, so your code's shapes reach it through issues:

- **Extractor hole**: paste the output of `parity report <manifest.json>` and the relevant `probe`
  shapes. Both replace identifiers with `$id`, `$lit`, `$form`, `$type` and `<path>`; the manifest's
  own Raw and Diagnostics sections are **not** anonymized, do not paste those. Review the report
  output before posting anyway.
- **Lint mismatch**: the finding and the spec fragment.
- **Fixture request**: a form under `fixtures/SampleLegacy` with invented names that reproduces the
  pattern, ideally as a PR. An agent can write that skeleton; nothing from a real codebase
  may appear in it.

## Prior art and why this exists anyway

Roslyn does the parsing; this tool is the few hundred lines around it that know what a form is. Two
open-source projects cover parts of the designer side: a WinForms designer MCP server (control tree,
properties, event wiring; no resx, no handler bodies, no call graph) and a solution-level legacy
analyzer (needs the whole .sln loaded, which is the one thing a very large solution rules out). Neither has
stable ids, locations, a service boundary, or a coverage lint, and those are the contract. Details in
`docs/prior-art.md`.

## Layout

```
src/Parity/          the CLI: Project/ (csproj, index, compilation), Passes/ (designer, handlers, duplicates, extractor), Render/, Lint/, Oracle/ (record, diff, verify)
fixtures/            WinFormsStubs (stand-ins for WinForms + DevExpress), SampleLegacy (synthetic mess), SampleLegacy.Build (its DLL)
examples/            complete module folders: spec, registry, recorded and synthetic fixtures
templates/           spec.md, extractor-debt.md, fixture.json, evidence.json, extract.config.json, control-categories.json, normalization.json, oracle.json
adopt/               what goes into the consuming repo: skills, hooks, settings
docs/                design, manifest schema, spec grammar, lint codes, adoption, the oracle layer, evaluation metrics, prior art
tests/               xunit over the fixture, and a synthetic host with a per-call log for the oracle layer
```

MIT.
