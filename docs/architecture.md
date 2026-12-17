# Architecture

This document covers the fork's own additions. Upstream Ghidra's architecture — its modules,
frameworks and features — is unchanged by this fork and is documented upstream in `DevGuide.md`
and `GhidraDocs/`.

## What the fork adds

The fork adds one commit on top of the upstream fork point
`dcce2022b68c68201787615fc0bb5942d5f0b5ea`:

```
16f604ce4e5b6c142d66e7ca297b4af39b17a3a4  docs: record upstream reference and fork point
FORK.md                                   | 13 +++++++++++++
```

`git diff --stat dcce2022b68c68201787615fc0bb5942d5f0b5ea..16f604ce4e5b6c142d66e7ca297b4af39b17a3a4`
lists `FORK.md` and nothing else: no source, build script or configuration change. The fork notice
in `README.md`, this file and `docs/decisions.md` are documentation only.

## Product tree (fork level)

```
ghidra/
├── FORK.md                  upstream location, fork point, purpose
├── README.md                upstream README plus the fork notice, layout, tests, license
├── docs/
│   ├── architecture.md      this file
│   └── decisions.md         binding decisions with date and commit
├── Ghidra/                  upstream modules, unchanged
├── GhidraBuild/             upstream build tooling, unchanged
├── GhidraDocs/              upstream documentation, unchanged
├── GPL/                     upstream GPL modules, unchanged
├── gradle/                  upstream build logic, unchanged
├── docker/                  upstream container build, unchanged
├── eclipse/                 upstream Eclipse integration, unchanged
└── licenses/                upstream third-party licenses, unchanged
```

## Architecture tree

The fork introduces no inbound port, outbound port, adapter, process, queue, cache or composition
root. It is a copy of upstream's tree plus text files, so the architecture tree of the fork's own
work is documentation only:

```
repository root (fork-owned files)
├── README.md        entry point
├── FORK.md          fork record
└── docs/
    ├── architecture.md
    └── decisions.md
```

Upstream's own architecture is not restated here: `settings.gradle` defines the module set and
`DevGuide.md` describes the build. Any statement about upstream internals belongs in upstream's
documents.

## External dependencies

| Dependency | Use | When required |
|---|---|---|
| `https://github.com/nationalsecurityagency/ghidra` (remote `origin`) | Upstream history and source of the reference copy | To fetch or compare against upstream |
| `https://github.com/mavasbel/ghidra` (remote `fork`) | Publication target of this fork | To fetch or push the fork |
| JDK, Gradle, Python and a native toolchain | Build and run | Only to build or run Ghidra; versions and install components are in `README.md` (Install, Build) |

The fork itself depends on no service, database, credential or runtime.

## Failure modes

| Failure | Effect | Where it shows |
|---|---|---|
| Upstream repository is removed, renamed or made private | New upstream commits become unreachable; the code and history up to the fork point remain in this copy | `FORK.md` names the fork point |
| Fork point is mistaken for current upstream | Readers treat stale code as current | `FORK.md` and `docs/decisions.md` state the exact commit |
| Upstream rewrites history at or before the fork point | This copy no longer shares ancestry and cannot be merged normally | `git merge-base` against upstream |
| Gradle distribution cannot be fetched (no network, or the wrapper jar is missing) | `./gradlew` stops before the build | `gradlew` looks for `gradle-wrapper.jar` in the repository root, then in `Ghidra/RuntimeScripts/support/gradle/` |
| Upstream changes its build prerequisites (JDK, Gradle) | The prerequisites in `README.md` go stale | `README.md` prerequisites are upstream's and carry upstream's version pins |
