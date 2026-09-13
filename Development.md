# Development

The package is `bd_archive`; the console command is `bd-archive`. Runtime Python
requirements and dependencies are defined in
[pyproject.toml](https://github.com/Xitee1/bd-archiver/blob/main/pyproject.toml).

## Local environment

Create the project-local environment once (or use the existing `.venv`):

```bash
uv venv --python 3.11 .venv
uv pip install --python .venv/bin/python -e '.[dev]'
.venv/bin/python -m bd_archive --help
```

Use `.venv` binaries for Python, linting, tests and package commands when working
in the repository. External tools are still installed separately. Read the
repository's `AGENTS.md` before changing code.

## Checks

```bash
.venv/bin/python -m unittest discover -s tests
.venv/bin/ruff check .
.venv/bin/ruff format --check .
```

Some tests run real external tools with temporary data and skip when those tools
are unavailable. Check skip counts before interpreting results. The current CI
workflow runs Ruff lint and formatting checks; it does not run this unittest
command. No physical burn is required to run the tests.

## Code structure

| Layer | Responsibility |
| --- | --- |
| `cli.py` | Argument parser, completion, dispatch and top-level error handling |
| `commands/` | User workflows: create (DAR and raw), burn, verify, extract |
| `archive/` | Inventories, checksums, disc access, sizing, raw format, DAR chain discovery and verification |
| `tools/` | Wrappers around DAR, PAR2, mkisofs, growisofs and device/mount tools |
| `shell/` | Subprocess execution, dependency checks and byte formatting |
| `ui/` | Logging, prompts, progress and key input shared across layers |

The dependency direction is `commands → archive → tools → shell`.
`_par2_helper.py` is invoked by DAR's per-slice hook to generate recovery while
new slice data may still be in the operating system's page cache.

Raw creation inventories the source and checks stat signatures after hashing,
recovery generation and folder/ISO creation. DAR creates all slices first, then
moves generated files into disc folders on the same filesystem; cross-filesystem
workdirs require copies. Non-moved files (including raw payload and packed files)
try `tools/reflink.py` first. Its `FICLONE` wrapper publishes a temporary file only
after cloning and metadata preservation succeed. Unsupported-operation errors
fall back to `copy_with_progress`; storage, permission and I/O failures propagate.
Per-disc counters report logical bytes cloned, copied and moved. `--iso` retains
the image assembly path; extraction's staging copy is unchanged.

`archive/disc_folder.py` handles folder preparation, exact mkisofs sizing and
the off-disc version-1 manifest. A complete manifest makes the set burnable;
missing/invalid manifests and changed file metadata are rejected.
`archive/sizing.py:disc_write_bytes` converts filesystem/image lengths to full
32-KiB growisofs write blocks. Creation and burn capacity gates, raw recovery
planning and the burn media-class comparison use this padded length. The
manifest keeps the unpadded image length. Boundary tests exercise both burn
inputs, final raw/DAR ISO gates, folder preparation and recovery planning,
including exact fits and failures caused only by the final partial block.
`tools/mkisofs.py` shares filesystem arguments between sizing and growisofs,
which pins its MKISOFS backend to the executable used for sizing. Integration
tests compare computed sizes to actual ISO bytes and restore multi-disc and
packed archives; burn-device operations are mocked. Reflink tests cover fallback,
metadata preservation, cancellation and fatal errors. Real clone tests create
small temporary fixtures on the project's filesystem and verify independence
after edits to the source and clone. Those tests skip when reflinks are unsupported.

`archive/hardlinks.py` tracks regular-file paths by `(st_dev, st_ino)` in the
raw and DAR source scans. Creation rejects repeated identities among selected
paths; DAR checks after auto-deferral when enabled. Tests cover external links,
independent copies/reflinks, empty files, filesystem identity, exclusion handling
and rejection before archive or recovery generation in both output formats.

`archive.verify.verify_disc` is shared by standalone verification and the
post-burn check. `extract` stages and verifies slices itself, fetching PAR2 only
for failed slices before extracting generations in order.

## Versioning and builds

Hatchling and hatch-vcs derive the version from Git tags and generate
`src/bd_archive/_version.py`. That file is gitignored; do not edit or commit it.
`__init__.py` provides an installed-metadata fallback. The version is embedded
in the ISO publisher field.

```bash
uv pip install --python .venv/bin/python build
.venv/bin/python -m build
```

The outputs are an sdist and wheel under `dist/`. Refresh an editable installation
after changing version tags if its generated version is stale.

The Docker publishing workflow runs for pushed `v*.*.*` tags and builds amd64
and arm64 images. It does not publish Python distributions to PyPI. Changes to
on-disc layout require an appropriate version tag under the repository's
conventions.

## Documentation maintenance

Keep the repository README focused on installation, a first command sequence
and links to this wiki. Put workflows here, and update the CLI reference when
`build_parser()` or command validation changes. Wiki pages use extensionless
relative links and `_Sidebar.md` for navigation.

This documentation was updated on **2026-09-12** for the working-tree change
that makes disc folders the default output and adds `create --iso`.
The most relevant implementation locations are:

| Documentation | Source to review |
| --- | --- |
| CLI/defaults | `src/bd_archive/cli.py`, validation in `commands/create.py` and `commands/create_raw.py` |
| Raw format | `archive/raw.py`, `commands/create_raw.py`, `tools/par2.py` |
| DAR creation, incrementals, packing | `commands/create.py`, `archive/source_scan.py`, `tools/dar.py` |
| Burning | `commands/burn.py`, `tools/growisofs.py`, `archive/disc.py` |
| Integrity scope | `archive/verify.py`, `archive/checksums.py`, `commands/verify.py` |
| Restore and staging | `commands/extract.py`, `tools/dar.py` |
| Capacity and layout | `archive/disc_folder.py`, `archive/sizing.py`, `tools/mediainfo.py`, `tools/mkisofs.py`, `constants.py` |
| Installation and containers | `pyproject.toml`, `Dockerfile`, `.github/workflows/` |

Paths without a prefix in this table are relative to `src/bd_archive/`, except
repository-level files and `.github/`. Check actual code, not only comments or
old usage examples: staging, cleanup, checksum coverage and exit-code semantics
are especially easy to overstate.
