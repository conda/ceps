# CEP XXXX - Wheel support in conda clients

<table>
<tr><td> Title </td><td> Wheel support in conda clients</td></tr>
<tr><td> Status </td><td> Draft </td></tr>
<tr><td> Author(s) </td><td>
  Dan Yeaw &lt;dyeaw@anaconda.com&gt;
</td></tr>
<tr><td> Created </td><td> Apr 24, 2026</td></tr>
<tr><td> Updated </td><td> Nov 30, 2026</td></tr>
<tr><td> Discussion </td><td> https://github.com/conda/ceps/pull/145 </td></tr>
<tr><td> Implementation </td><td> TBD </td></tr>
<tr><td> Requires </td><td> <a href="cep-XXX1.md">CEP XXX1 – Wheel support in repodata</a>, <a href="https://conda.org/learn/ceps/cep-0048">CEP 48</a>, <a href="https://conda.org/learn/ceps/cep-0042">CEP 42</a>, <a href="https://conda.org/learn/ceps/cep-0043">CEP 43</a>, <a href="https://conda.org/learn/ceps/cep-0044">CEP 44</a> </td></tr>
<tr><td> See also </td><td> <a href="cep-XXX0.md">CEP XXX0 – Wheel support in the conda ecosystem</a> </td></tr>
</table>

> The keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT",
"RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as
described in [RFC2119][RFC2119] when, and only when, they appear in all capitals, as shown here.

## Abstract

This CEP specifies how conda clients consume wheel entries published in repodata. Clients load `v{revision}.whl` into the same index as other repodata records, evaluate conditional dependencies and extras per [CEP 43][cep-43] and [CEP 44][cep-44], download wheel artifacts, and integrate them into the environment as equivalent `noarch: python` conda packages (layout, package database, and lifecycle).
The shape of the `whl` index and publisher-side `METADATA` conversion are defined in [CEP XXX1 – Wheel support in repodata][cep-xxx1].
Background on why channels and clients pursue native wheel support, plus historical context and rejected ecosystem alternatives, is in [CEP XXX0 – Wheel support in the conda ecosystem][cep-xxx0].

## Motivation

[CEP XXX1][cep-xxx1] makes wheel metadata available in channel repodata so environments can be solved in one pass together with conda packages.
Repodata alone is not enough. Users also need defined behavior for which packages the solver may choose, how optional groups and `when=` interact with the live environment, where artifacts are downloaded from, and how wheel contents map onto the prefix (site-packages, scripts, and package metadata) without corrupting the environment or duplicating work the client already handles.

## Specification

### Relationship to [CEP XXX1][cep-xxx1]

This CEP assumes repodata that conforms to [CEP XXX1 – Wheel support in repodata][cep-xxx1], including the `whl` mapping under a registered `v{revision}` and valid [repodata record][repodata-record-schema] fields for each entry.

### Repodata consumption

Conda clients that implement wheel support MUST load records from the `whl` mapping in each supported repodata revision, as defined by [CEP 48](https://conda.org/learn/ceps/cep-0048), into the same index used for `packages` and `packages.conda` for that revision. Clients SHOULD apply the same subdir and channel filtering hooks used for other repodata records unless a separate policy is explicitly documented.

Wheel records for pure Python packages use `subdir: "noarch"` per [CEP XXX1][cep-xxx1] and no additional platform filter is required for those wheels beyond the normal noarch and virtual-package logic for the target prefix. The pure Python boundary comes from the packaging differences summarized in [Why conda and PyPI are different][pypackaging-native]. A record with a different `subdir` is outside the scope of this CEP, and clients are not required to solve for or install it.

### Solver: dependency resolution

Wheel records are ordinary [repodata records][repodata-record-schema]. Solvers treat them like `packages` and `packages.conda` entries for dependency resolution, `depends`, and subdir or virtual-package filtering.

### Conditional dependencies and extras

For wheel records, [CEP 43][cep-43] defines `when=` on `depends` and [CEP 44][cep-44] defines the `extra_depends` object for optional groups. Clients that implement this CEP MUST:

- Evaluate `when=` for wheel `depends` entries according to the same rules as for other new-syntax records, using an environment model that provides at least Python version and, where applicable, virtual packages (see [Marker handling](#marker-handling)).
- Honor `extra_depends` when the user selects optional groups (for example with `extras=` in `MatchSpec`) per [CEP 44][cep-44], and MUST NOT pull in `extra_depends` groups on a default install.
- Load wheel records that use `when=` or `extra_depends` in the same `v{revision}` object and with the same revision handling as other records introduced under [CEP 48](https://conda.org/learn/ceps/cep-0048).

The strings on a wheel's `depends` and `extra_depends` come from the wheel `METADATA` via channel operators per [CEP XXX1][cep-xxx1]; the client interprets them and does not need to re-parse the wheel for dependency resolution (reading `METADATA` for validation or error messages is allowed).

### Marker handling

In repodata, [CEP XXX1][cep-xxx1] recommends converting `Requires-Python`, Python-version markers on `Requires-Dist`, and `extra` into `when=` and optional-group fields. Other markers, such as `sys_platform`, `platform_system`, `platform_machine`, `os_name`, and `implementation_name`, may be omitted or simplified; see the [PEP 508 marker translation guidance](cep-XXX1.md#pep-508-marker-translation-guidance).

At solve time, the solver MUST evaluate the MatchSpec fields in the repodata record using [CEP 43][cep-43] and [CEP 44][cep-44]: `when=` subexpressions, `python` constraints, and virtual packages. The effective dependency graph MUST match the published strings for the current environment.
Clients MAY map additional environment dimensions to virtual packages where documented in the [conda-pypi marker conversion][conda-pypi-marker-conversion] notes.

Some PEP 508 variables, such as `implementation_name`, have no defined mapping in [CEP XXX1][cep-xxx1]. A future CEP or channel policy would need to encode them in repodata. Clients MUST NOT treat the record as fully equivalent to the original PEP 508 marker.

### Download

After the solver selects a wheel record, the client MUST download the `.whl` file using the same rules as for other `noarch` artifacts with a `fn`:

- Construct the download URL from the channel location (or repodata `info.base_url` when present) together with `subdir` and `fn`, as for other conda packages. See [Wheel download locations][cep-xxx1-download] in [CEP XXX1][cep-xxx1].
- Verify integrity using `sha256` and `size` from the repodata record when those fields are present, consistent with other conda downloads.

### Installation layout and prefix placement

Wheels selected from repodata MUST be installed as `noarch: python` packages using the client's existing package installation path ([CEP 20][cep-20], [CEP 34][cep-34]): the client downloads the `.whl` into its package cache, extracts it into a package directory, and links it with its normal package link actions.
Transaction ordering, clobber checks, prefix records, history, removal, and cache authentication stay in the client's existing package installation code.
The extracted directory MUST contain `info/index.json`, `info/paths.json`, and `info/link.json` as specified by [CEP 34][cep-34].

#### Wheel archive mapping

Wheel archive layout is defined by the [Wheel distribution format][wheel-distribution-format]. During extraction, wheel entries map to package paths as follows:

| Wheel entry | Package path |
| --- | --- |
| Distribution payload (top-level package directories and modules) | `site-packages/...` |
| `{distribution}-{version}.data/purelib/...` and `.../platlib/...` | `site-packages/...` |
| `{distribution}-{version}.data/scripts/...` | `python-scripts/...` |
| `{distribution}-{version}.data/headers/...` | `include/...` |
| `{distribution}-{version}.data/data/...` | package root (`...`) |
| `{distribution}-{version}.dist-info/...` | `site-packages/{distribution}-{version}.dist-info/...` |

`{distribution}` is the PEP 503-normalized project name.
`site-packages/` and `python-scripts/` are the noarch Python placeholders that clients relocate to the environment's site-packages and scripts directories at link time.
The package root maps to the prefix root.

Clients MUST reject archive entries whose resolved path escapes the package directory, including `..` segments, absolute paths, and symlinks that leave it.
They MUST detect collisions that only occur on case-insensitive filesystems.

#### Entry points and metadata

Console and GUI entry points SHOULD be materialized through `info/link.json` and the client's link machinery ([CEP 20][cep-20], [CEP 34][cep-34]), so shebangs and Windows launchers stay under the client's control.
Plain scripts from `.data/scripts` that are not in `link.json` MUST have their `#!python` or `#!pythonw` shebang replaced with the target environment interpreter and MUST be executable on POSIX.

The wheel's `.dist-info` directory MUST remain discoverable by `importlib.metadata`.
The extraction step MUST write `INSTALLER` with the client identifier and keep `RECORD` consistent with the installed files, because the client's link actions do not rewrite Python metadata.

## Rationale

### Single solve and package layout

Native wheel support avoids separate PyPI or pip phases for the packages indexed in [CEP XXX1][cep-xxx1]. Importable code lands where users expect it, and the client reuses its environment model and fetch stack.

### Native unpack

Clients install from the `.whl` artifact referenced in repodata and lay out the environment as a normal `noarch: python` install (see [Installation layout and prefix placement](#installation-layout-and-prefix-placement)).

## Implementation Notes

### For conda client implementers

- Parse `whl` inside each supported `v{revision}` object alongside `packages` / `packages.conda` into the same solver-facing index.
- Evaluate `when=` on `depends` and honor `extra_depends` when the user requests optional groups per [CEP 43][cep-43] and [CEP 44][cep-44], consistent with the published record strings. Wheel records use the same syntax as other CEP 43 / CEP 44 records.
- Treat new-syntax wheel records with the same `v{revision}` handling as CEP 48 (do not expect older repodata-only clients to read `whl`).
- Reuse the channel and fetch stack used for other artifacts (`fn`, channel/`base_url`, and checksum verification).
- Integrate wheels using the same prefix layout and metadata model as `noarch: python` packages ([CEP 20][cep-20], [CEP 34][cep-34]), including `info/link.json` for entry points when using the client's link pipeline. For a worked example, the [conda-pypi][conda-pypi] project builds a package shape from a wheel and suppresses duplicate `bin` scripts when it uses `link.json`.

## Examples

### Install outcome (illustrative)

After installing `requests-2.32.5-py3-none-any.whl` from a wheel repodata record, the environment's site-packages should contain the `requests` package and a `requests-2.32.5.dist-info` directory. `import requests` and `importlib.metadata.version("requests")` should then work for that prefix's Python.

## Backwards compatibility

- The `whl` key appears only under a registered `v{revision}` (see [CEP 48](https://conda.org/learn/ceps/cep-0048)). Conda clients that do not support that revision or the `whl` index MUST ignore unknown `v{revision}` members or fall back to earlier revisions per channel policy.
- Records that use `when=` and `extra_depends` follow the same new-syntax rules defined by [CEP 43][cep-43] and [CEP 44][cep-44]; wheel records do not use a separate syntax.

## Rejected ideas

Ecosystem-level alternatives (relying on pip only, on-the-fly PyPI without repodata, build farms that convert every wheel) are covered in the Rejected ideas section of [CEP XXX0 – Wheel support in the conda ecosystem][cep-xxx0]. This CEP covers the client side of that approach.

## References

- [CEP XXX0 – Wheel support in the conda ecosystem][cep-xxx0]
- [CEP XXX1 – Wheel support in repodata][cep-xxx1]
- [CEP 20 – `noarch` (python) packages and site-packages][cep-20]
- [CEP 34 – Package metadata and `info/`](./cep-0034.md) (`index.json`, `link.json`, etc.)
- [CEP 26 – Identifying packages and channels][cep-26]
- [CEP 43 – Conditional dependencies][cep-43]
- [CEP 44 – Optional dependency groups][cep-44]
- [Wheel distribution format][wheel-distribution-format]
- [Why conda and PyPI are different (pypackaging-native)][pypackaging-native]
- [PEP 508 marker conversion (conda-pypi developer docs)][conda-pypi-marker-conversion]
- [Example `repodata.json` (conda-pypi test channel)][conda-pypi-example-repodata]
- [conda-pypi project][conda-pypi]
- [Adopting uv in pixi][uv-in-pixi]
- [rip][rip]
- [conda-pupa][conda-pupa]

## Copyright

All CEPs are explicitly [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).

<!-- links -->
[RFC2119]: https://datatracker.ietf.org/doc/html/rfc2119
[repodata-record-schema]: https://schemas.conda.org/repodata-record-1.schema.json
[cep-26]: https://conda.org/learn/ceps/cep-0026
[cep-20]: ./cep-0020.md
[cep-34]: ./cep-0034.md
[cep-xxx0]: cep-XXX0.md
[cep-xxx1]: cep-XXX1.md
[cep-xxx1-download]: cep-XXX1.md#wheel-download-locations
[conda-pypi]: https://github.com/conda-incubator/conda-pypi
[conda-pypi-marker-conversion]: https://conda.github.io/conda-pypi/developer/marker-conversion/#pep-508-variables
[conda-pypi-example-repodata]: https://github.com/conda-incubator/conda-pypi/blob/main/tests/conda_local_channel/noarch/repodata.json
[cep-43]: https://conda.org/learn/ceps/cep-0043
[cep-44]: https://conda.org/learn/ceps/cep-0044
[wheel-distribution-format]: https://packaging.python.org/en/latest/specifications/binary-distribution-format/
[pypackaging-native]: https://pypackaging-native.github.io/key-issues/native-dependencies/
[conda-pupa]: https://github.com/dholth/conda-pupa
[uv-in-pixi]: https://prefix.dev/blog/uv_in_pixi
[rip]: https://github.com/prefix-dev/rip
