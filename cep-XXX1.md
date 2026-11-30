# CEP XXXX - Wheel support in repodata

<table>
<tr><td> Title </td><td> Wheel support in repodata</td></tr>
<tr><td> Status </td><td> Draft </td></tr>
<tr><td> Author(s) </td><td>
  Dan Yeaw &lt;dyeaw@anaconda.com&gt; <br/>
  Travis Hathaway &lt;travis.j.hathaway@gmail.com&gt;
</td></tr>
<tr><td> Created </td><td> Dec 23, 2025</td></tr>
<tr><td> Updated </td><td> Nov 30, 2026</td></tr>
<tr><td> Discussion </td><td> https://github.com/conda/ceps/pull/145 </td></tr>
<tr><td> Implementation </td><td> TBD </td></tr>
<tr><td> Requires </td><td> <a href="https://conda.org/learn/ceps/cep-0048">CEP 48</a> <a href="https://conda.org/learn/ceps/cep-0042">CEP 42</a> <a href="https://conda.org/learn/ceps/cep-0043">CEP 43</a> <a href="https://conda.org/learn/ceps/cep-0044">CEP 44</a> <a href="cep-XXX2.md">CEP XXX2 (Wheel support in conda clients)</a> </td></tr>
<tr><td> See also </td><td> <a href="cep-XXX0.md">CEP XXX0 – Wheel support in the conda ecosystem</a> </td></tr>
</table>

> The keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT",
"RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as
described in [RFC2119][RFC2119] when, and only when, they appear in all capitals, as shown here.

## Abstract

This CEP specifies how channel operators publish pure Python wheel packages in conda's package index (repodata): the `whl` member under `v{revision}`, record fields, dependency conversion from wheel `METADATA`, and validation rules.
It does not define conda client solver, download, or install-time behavior; those are specified in [CEP XXX2 – Wheel support in conda clients][cep-xxx2].
Motivation, ecosystem history, and rejected alternatives are in [CEP XXX0 – Wheel support in the conda ecosystem][cep-xxx0].
We limit the scope to pure Python wheels to avoid platform-specific binary compatibility issues; the packaging differences behind that boundary are summarized in [Why conda and PyPI are different][pypackaging-native]. Even so, publishing wheels in repodata increases the number of packages channels can expose without building conda recipes for every case.

## Relationship to companion CEPs

- [CEP XXX0 – Wheel support in the conda ecosystem][cep-xxx0]: why native wheel support, historical context, and rejected ideas (informative).
- [CEP XXX2 – Wheel support in conda clients][cep-xxx2]: normative client behavior for loading `whl` into the solve with other repodata records, download, and installation.

## Specification

### Expose wheels via `whl` inside a repodata revision (`v{revision}`)

The current [repodata.json][repodata-schema] schema organizes the top-level object around these keys, which existing clients rely on:

- repodata_version
- info
- packages
- packages.conda
- removed

Wheel support MUST follow [CEP 48 – A backwards-compatible repodata update strategy](https://conda.org/learn/ceps/cep-0048): publishers SHALL register the revision in `info.repodata_revisions` and SHALL place the wheel index under the matching top-level `v{revision}` dictionary.
This CEP does not define a new revision. `revision` is the `N` in the `vN` key that the channel operator registers in `info.repodata_revisions`; the current revision is `3`. `whl` is an extension key inside that object.
The `whl` member MUST appear under each advertised `vN` that contains wheel records, and its value MUST be a mapping whose entries are [repodata record][repodata-record-schema] objects.

### `whl` dictionary structure

The `whl` dictionary maps conda-like filenames to repodata records. The key MUST follow the format specified in [Key naming requirements](#key-naming-requirements). The value MUST be a repodata record object that conforms to the [repodata record schema][repodata-record-schema] with the following field specifications:

- **`name`**: Taken from the wheel's METADATA `Name` field, normalized per [CEP 26][cep-26] and any name mappings aligned with the channel declared in `info.channel_relations.base` when present (see [Naming standard and channel mapping](#naming-standard-and-channel-mapping)).
- **`version`**: Taken from the wheel's METADATA `Version` field and published as a version literal that conforms to [CEP 26][cep-26] and orders per [CEP 33][cep-33].
  Conda clients parse and compare the published string with conda version rules. PEP 440 ordering is out of scope for this CEP (see [Limitations](#limitations)).
- **`build`**: Format `{python_tag}_{abi_tag}_{platform_tag}_{build_number}` (e.g., `py3_none_any_0`), conforming to CEP 26 build string conventions and the repodata record schema pattern `^([a-z0-9_.]+_)?[0-9]+$`.
  The build number MUST be at the end of the build string.
  All three tags are taken verbatim from the wheel filename: `{python_tag}` is the Python tag (for example `py3`), `{abi_tag}` is the ABI tag, and `{platform_tag}` is the platform tag.
- **`build_number`**: As in regular conda packages. MUST be 0 initially. MAY be incremented for rebuilds, for example to correct dependencies or metadata.
- **`depends`**: An array of conda matchspecs in the form required by [CEP 48][cep-48]. It includes:
  - A dependency on the environment's Python package from `Requires-Python` (if present), converted to conda format. The package is usually `python`, but channels that use a different interpreter package name MAY use its equivalent.
  - All `Requires-Dist` entries from METADATA, with their PEP 440 specifiers converted to conda format per [Dependency conversion](#dependency-conversion)
  - Package names normalized to conda-style names per [CEP 26][cep-26]
- **`extra_depends`**: MAY be present. When present, MUST be an object mapping extra names to lists of dependency strings for optional groups, per [CEP 44][cep-44]. When absent or empty, the record declares no optional groups beyond `depends`.
- **`constrains`**: MAY be present. When present, MUST be an array of conda matchspecs, per the [repodata record schema][repodata-record-schema]. A constraint restricts packages already in the environment without installing them. An exclusion SHOULD be published in `constrains` when the wheel does not require the package, because a `depends` entry would install it.
- **`subdir`**: MUST be the subdir implied by the wheel's platform tag (see [Pure Python wheel validation](#pure-python-wheel-validation) and [Wheel download locations](#wheel-download-locations)). Validation requires platform tag `any`, so the value is always `"noarch"`.
- **`noarch`**: MUST be `"python"`.
- **`fn`**: MUST be the wheel filename (`.whl`), as in standard conda repodata records (for example `requests-2.32.5-py3-none-any.whl`).
- **`sha256`**, **`size`**: Standard repodata fields for the wheel file.

### Key naming requirements

The key for each entry in `whl` MUST follow the standard conda distribution string format per [CEP 26][cep-26]: `{name}-{version}-{build string}`, where:

- `{name}` is derived from the wheel's METADATA file (the `Name` field), normalized according to conda naming conventions per [CEP 26][cep-26] and any name mappings inherited from the base channel when `info.channel_relations.base` is declared (see [Naming standard and channel mapping](#naming-standard-and-channel-mapping))
- `{version}` is the package version from METADATA, formatted as specified for the `version` field above ([CEP 26][cep-26] literal, [CEP 33][cep-33] ordering)
- `{build}` is the build string from the `build` field (e.g., `py3_none_any_0`, `py3_none_any_1`), with the build number at the end

Examples:

- `httpx-0.28.1-py3_none_any_0`
- `python-graphviz-0.21-py3_none_any_0` (METADATA name `graphviz` mapped to conda name `python-graphviz`; `fn` remains `graphviz-0.21-py3-none-any.whl`)
- `requests-2.32.5-py3_none_any_1` (rebuild with build_number 1)

### Naming standard and channel mapping

The key name for wheel records SHALL follow the standard conda distribution string format `{name}-{version}-{build}` per [CEP 26][cep-26], with the build string assembled as described in [Key naming requirements](#key-naming-requirements). The build string keeps the wheel's Python, ABI, and platform tags in that order with the build number last, so it parses as an ordinary conda build string and still records the wheel tags.

When there are naming differences between PyPI wheels and conda packages, the record name MUST follow conda naming conventions per [CEP 26 - Identifying Packages and Channels in the conda Ecosystem][cep-26].

To help users understand which naming conventions are being used, a wheel channel MAY declare a base channel using `info.channel_relations.base` as specified in [Channel relations in repodata][cep-channel-relations].
The base channel is the one clients load with higher priority. It also defines the conda-style names and PyPI-to-conda mappings for wheels published alongside that stack (for example, `conda-forge` as the base for a specialized wheel index on the same channel host).
Channel references MUST use relative paths as required by that CEP (for example `"base": "../conda-forge"`). Absolute URLs in `info` are not valid channel references for relations.

Channel operators SHOULD document any naming conventions and mappings specific to their channel, including how they relate to their declared `channel_relations`.

### Wheel download locations

Wheel artifacts SHALL be fetched like other conda packages. Their URL combines the channel location (or the repodata `info.base_url` when present, per [CEP 15][cep-15] / [CEP 16][cep-16]) with `subdir` and `fn`. The `.whl` file MUST be available at that URL (typically `{channel}/noarch/{fn}`).

The `whl` mapping (inside the `v{revision}` object) SHALL follow the backwards-compatible update strategy ([CEP 48](https://conda.org/learn/ceps/cep-0048)).

### Pure Python wheel validation

A wheel MUST meet all of these conditions before it is added to `whl`:

- The wheel's platform tag is `any` (i.e., wheel filenames ending in `-none-any.whl`, such as `requests-2.32.5-py3-none-any.whl`)
- The wheel's ABI tag is `none`
- The wheel contains no compiled extensions (`.so`, `.pyd`, `.dylib` files)
- The wheel's `METADATA` file is present and valid
- The wheel contains exactly one `.dist-info` directory, named per the [Wheel distribution format][wheel-distribution-format]

Wheels that fail any of these checks MUST NOT be added to `whl`.

### Dependency conversion

`depends`, `extra_depends`, and `constrains` entries MUST be valid conda matchspecs in the form required by [CEP 48][cep-48], so clients can consume them in a solve.
The rules below are the RECOMMENDED default conversion from wheel metadata (`Requires-Dist`, `Requires-Python`, and extras); channels MAY use a different conversion when the wheel metadata cannot be represented exactly, provided the published record remains valid repodata.
Conversion happens when the record is published, so clients read conda semantics and never need to parse PEP 440 versions or PEP 508 markers.

Dependency declarations MAY be read from the wheel's embedded `METADATA`, from the [PyPI JSON API][pypi-json-api] release payload for the same project and version as the wheel being indexed, or from both. Using the API can simplify batch indexing and mirrors. Regardless of source, the same recommendations in [PEP 508 marker translation guidance](#pep-508-marker-translation-guidance) apply.

- **Package names:** Use the [CEP 26][cep-26] form of each name. When the wheel channel declares a base channel in `info.channel_relations.base`, map names to the packages that base channel publishes so clients can match them (see [Naming standard and channel mapping](#naming-standard-and-channel-mapping))
- **Version specifiers:** Map PEP 440 [version specifiers][version-specifiers] to conda format:
  - The `==` operator is converted to an exact pin (removing the `==`)
  - All other PEP 440 operators (`>=`, `<=`, `<`, `>`, `~=`, `!=`) are used as-is
  - Multiple version specifiers are combined with commas (e.g., `>=1.0,<2.0`)

- **Python version requirements:** Convert `Requires-Python` to an explicit dependency on the environment's Python package (usually `python`, or the channel's equivalent)
- **Environment markers:** Map Python-version markers on `Requires-Dist` to conditional `MatchSpec` `when=` as specified in [CEP 43][cep-43]. Other markers are out of scope for the default conversion rules in this CEP (see [Limitations](#limitations)).

Example conversion:

```text
# Wheel METADATA
Requires-Python: >=3.8
Requires-Dist: requests (>=2.20.0,<3.0.0)
Requires-Dist: click (>=7.0)
Requires-Dist: numpy (>=1.20.0,!=1.24.0)
Requires-Dist: importlib-metadata (>=1.0) ; python_version < '3.10'
```

Resulting conda record (matchspecs use the CEP 48 bracket form because the record appears under `v{revision}`):

```json
{
  "depends": [
    "python[version=\">=3.8\"]",
    "requests[version=\">=2.20.0,<3.0\"]",
    "click[version=\">=7.0\"]",
    "numpy[version=\">=1.20.0,!=1.24.0\"]",
    "importlib-metadata[version=\">=1.0\",when=\"python<3.10\"]"
  ]
}
```

### PEP 508 marker translation guidance

#### Recommended mappings

The following conversions are recommended for published `whl` records. They align with [Dependency conversion](#dependency-conversion) and with [CEP 43][cep-43] and [CEP 44][cep-44]:

- **`Requires-Python`:** SHOULD appear as an explicit dependency on the Python package (usually `python`, or the channel's equivalent) in `depends`.
- **Python-version conditions on `Requires-Dist`:** SHOULD be represented with conditional `MatchSpec` `when=` on the relevant dependency strings per [CEP 43][cep-43].
- **`extra` (optional groups):** SHOULD be represented with `extra_depends` and optional-group selection per [CEP 44][cep-44].

Channels and tools MAY apply additional, stricter mappings where they can express them in repodata, and MAY deviate from these recommendations where the wheel metadata cannot be expressed in repodata, per [Lossy translation](#lossy-translation).

#### Non-normative extended mappings

Per-variable translation of other PEP 508 markers (for example `sys_platform`, `platform_system`) to `when=` fragments, virtual packages, or omissions is not fully specified in this CEP. For a non-normative, per-variable description, including how conda-pypi maps markers to `when=` and `extra_depends`, see [PEP 508 marker conversion][conda-pypi-marker-conversion] in the conda-pypi documentation.

#### Lossy translation

When a channel cannot encode a PEP 508 dimension in repodata (for example no virtual package for an architecture string, or unsupported boolean branches), the operator MAY omit the condition, simplify the requirement, or widen the dependency (for example listing a package in `depends` without `when=` so it applies in more environments than PEP 508 would).
Channel operators SHOULD document their policy for such cases (including any conservative "include unconditionally" behavior).

### Handling conditional dependencies and extras

`depends` entries that encode PEP 508 environment markers MUST use conditional matchspec syntax with `when=` as specified in [CEP 43][cep-43]. Extras that a channel publishes MUST be carried in `extra_depends`, not as marker text on `depends`. A default install uses only `depends` and MUST NOT union in `extra_depends` entries unless the user selects optional groups (for example with `extras=` in `MatchSpec` as described in [CEP 44][cep-44]).

### Solver behavior

The rules for how conda clients treat `whl` records during dependency resolution are in [CEP XXX2 – Wheel support in conda clients][cep-xxx2]. Wheel records share the candidate pool with other repodata records, and this CEP sets no default preference between conda builds and wheels. This CEP only requires that published `whl` records are valid [repodata records][repodata-record-schema] so that clients can consume them alongside `packages` and `packages.conda`.

### Limitations

1. **Pure Python only:** This CEP explicitly does not address wheels with binary extensions, which require platform-specific compatibility guarantees beyond the current scope.
   Pure Python wheels may still depend on binary packages; those dependencies are ordinary conda dependencies and resolve from the base channel.
   The conda ecosystem's strength is binary compatibility, so conda packages may be the better fit there.
   The packaging differences behind this boundary are summarized in [Why conda and PyPI are different][pypackaging-native].
   Records with a `subdir` other than `noarch` are unsupported by this CEP and MUST NOT be published in `whl`.
   Publishing them requires a follow-up CEP that specifies where they download from and how they install.
2. **Environment markers (publisher defaults):** Default conversion rules in this CEP focus on Python-version markers on `Requires-Dist`, mapped to `when=` per [CEP 43][cep-43]. Other markers (for example `sys_platform`) are out of scope for those default publisher rules and are not required to be converted into repodata here; see [PEP 508 marker translation guidance](#pep-508-marker-translation-guidance).
How conda clients evaluate `when=` and optional groups at solve time (including environment context) is specified in [CEP XXX2][cep-xxx2] together with [CEP 43][cep-43] and [CEP 44][cep-44].
3. **Conditionals and extras:** Normative syntax and record fields for `when=` on `depends` and for optional groups in `extra_depends` are specified in [CEP 43][cep-43] and [CEP 44][cep-44], on which this repodata CEP and [CEP XXX2][cep-xxx2] rely for PyPI-aligned conditionals and extras in published records and at client solve time, respectively.
4. **Repodata size:** Supporting a significant portion of pure Python packages from PyPI (potentially hundreds of thousands of packages with multiple versions each) will substantially increase repodata size. Channels adopting wheel support at scale SHOULD implement sharded repodata ([CEP 16][cep-16]) to maintain acceptable performance.
5. **PEP 440 version ordering:** This CEP uses conda's version parsing and ordering. PEP 440 normalizes versions and orders prereleases differently. Changing conda's parsing and ordering would affect existing packages and clients, so PEP 440-aware ordering needs a separate CEP. Until then, channels SHOULD publish one spelling per release and document where prerelease ordering differs.

## Rationale

### Why wheel names may differ from conda names

Several factors can cause wheel names to differ from conda-style names:

1. **Wheel filename normalization:** Wheel filenames normalize hyphens to underscores per PEP 427, but the METADATA `Name` field contains the canonical name (which may have hyphens).
    - Example: `lazy-loader` (METADATA name) vs `lazy_loader` (wheel filename)

2. **Python-specific naming:** PyPI projects are Python libraries by default, but a channel may publish one under a different conda name to match its package stack
    - Example: `python-graphviz` (conda-forge) vs `graphviz` (PyPI)

3. **Variant differences:** Conda may offer multiple variants with different dependencies
    - Example: `seaborn-base` (conda-forge) vs `seaborn` (PyPI)

4. **Cross-channel naming:** Different conda channels may use different names
    - Example: `pyperformance` (conda-forge) vs `performance` (main)

In each case, `fn` preserves the original wheel filename, which keeps the upstream name available to tools.

## Implementation Notes

### For conda clients

Client behavior (loading `whl` into the solve with other repodata records, download, and installation into the environment prefix) is specified in [CEP XXX2 – Wheel support in conda clients][cep-xxx2]. Channels need not implement that CEP; they only publish repodata that conforms to this document.

### For channel operators

Channel operators adding wheel support SHOULD:

- Implement validation to ensure only pure Python wheels are included
- When using the [PyPI JSON API][pypi-json-api] for dependency metadata, consider comparing against the wheel's `METADATA` and fall back (or merge) when the API response is incomplete relative to the artifact
- Ensure that dependencies are solvable, including that compiled dependencies exist on the conda channel declared as `info.channel_relations.base` when wheels depend on conda packages from that stack
- Keep pure Python wheels that depend on binary packages; those dependencies resolve from the base conda channel like other conda dependencies
- Maintain a mapping of PyPI to conda-style names for their channel, or declare `channel_relations.base` so clients load a base channel that defines those mappings (see [Naming standard and channel mapping](#naming-standard-and-channel-mapping) and [Channel relations in repodata][cep-channel-relations])
- Consider automation to keep the repodata up to date with newer releases on PyPI
- Document any naming conventions specific to their channel
- Host wheel artifacts on the channel (under `noarch/` by default) so clients can fetch them with standard conda URL construction
- Establish patching workflows to correct metadata issues and resolve dependency conflicts
- Document patching policies and list which packages were modified

### Implementation approaches

Channels MAY implement wheel support in several ways:

- **Manual curation**: Channels add specific pure-Python wheels via repodata patching, which gives full control over which packages are included and allows metadata validation before users see them.
- **Semi-automated**: Channels automate discovery and addition of wheels, with manual review and patching for quality assurance.
- **Full automation**: Channels mirror and index wheels from PyPI. This approach needs thorough validation and patching infrastructure.

A phased approach that starts with manual curation and moves toward more automation as processes mature is RECOMMENDED. It has a low barrier because many packages need no recipe, and it still allows quality control. Complex packages with metadata conflicts or special requirements should still use traditional conda feedstocks.

## Examples

The JSON fragments below use revision `3` as an example (`v3`). The integer MUST match an entry in
`info.repodata_revisions` per [CEP 48](https://conda.org/learn/ceps/cep-0048).
A complete channel index also includes the traditional top-level keys (`repodata_version`, `packages`,
`packages.conda`, `removed`, and so on). A full generated example is checked in with [conda-pypi][conda-pypi-example-repodata].

### Channel-hosted wheel (default location)

A channel-hosted wheel uses standard conda URL construction. The `.whl` file is served under the channel's `noarch` directory (or under `info.base_url` when set), the same way as other `noarch` artifacts:

```json
{
  "info": {
    "subdir": "noarch",
    "channel_relations": {
      "base": "../core"
    }
  },
  "v3": {
    "whl": {
      "requests-2.32.5-py3_none_any_0": {
        "name": "requests",
        "version": "2.32.5",
        "build": "py3_none_any_0",
        "build_number": 0,
        "depends": [
          "charset-normalizer[version=\"<4,>=2\"]",
          "idna[version=\"<4,>=2.5\"]",
          "urllib3[version=\"<3,>=1.21.1\"]",
          "certifi[version=\">=2017.4.17\"]",
          "python[version=\">=3.9\"]"
        ],
        "fn": "requests-2.32.5-py3-none-any.whl",
        "sha256": "78820a3e5d9d3b25ce8e1c99c1c89cd19caa904a92973a3e50f8426009e8a4b3",
        "size": 6899,
        "subdir": "noarch",
        "noarch": "python"
      }
    }
  }
}
```

With the channel at `https://repo.example.com/channel`, the wheel file is downloaded from:

- `https://repo.example.com/channel/noarch/requests-2.32.5-py3-none-any.whl`

### Name mapping

The record key and dependency list both show name mapping and normalization.

```json
{
  "v3": {
    "whl": {
      "annotated-types-0.7.0-py3_none_any_0": {
        "name": "annotated-types",
        "version": "0.7.0",
        "build": "py3_none_any_0",
        "build_number": 0,
        "depends": [
          "typing_extensions[version=\">=4.0.0\",when=\"python<3.9\"]",
          "python[version=\">=3.8\"]"
        ],
        "fn": "annotated_types-0.7.0-py3-none-any.whl",
        "sha256": "1f02e8b43a8fbbc3f3e0d4f0f4bfc8131bcb4eebe8849b8e5c773f3a1c582a53",
        "size": 13643,
        "subdir": "noarch",
        "noarch": "python"
      }
    }
  }
}
```

Two kinds of normalization appear in this record:

1. Record key format: The package uses the standard conda distribution string format `{conda_name}-{version}-{build}` per [CEP 26][cep-26]: `annotated-types-0.7.0-py3_none_any_0`. The name portion (`annotated-types`) matches the METADATA `Name` field and the conda-forge package name.
The build string (`py3_none_any_0`) includes the Python tag, ABI tag (`none`), platform tag (`any`), and build number (`0` at the end), all taken from the wheel filename (`annotated_types-0.7.0-py3-none-any.whl`), which normalizes the package name to underscores per PEP 427.
2. Dependency name mapping: This package depends on `typing_extensions`, which is listed in the `depends` field. On PyPI, this package is named `typing-extensions` (with a hyphen), but it has been mapped to the name `typing_extensions` (with an underscore) to match the package name published by the base channel. Such mappings may be aligned with the channel declared in `info.channel_relations.base` (see [Naming standard and channel mapping](#naming-standard-and-channel-mapping)).

The wheel also declares a conditional dependency. Its `METADATA` has:

```text
Requires-Python: >=3.8
Requires-Dist: typing-extensions>=4.0.0; python_version < '3.9'
```

The package record expresses the conditional with `when=` so `typing_extensions` applies only when the Python version is less than 3.9, matching the original wheel METADATA and [CEP 43][cep-43]. The Python version constraint of >=3.8 is directly mapped.

## References

- [CEP XXX0 – Wheel support in the conda ecosystem][cep-xxx0]
- [CEP XXX2 – Wheel support in conda clients][cep-xxx2]
- [conda-pypi project][conda-pypi]
- [PEP 508 marker conversion (conda-pypi developer docs)][conda-pypi-marker-conversion]
- [Example `repodata.json` (conda-pypi test channel)][conda-pypi-example-repodata]
- [Channel relations in repodata (CEP 42)][cep-channel-relations]
- [CEP 43 – Conditional dependencies][cep-43]
- [CEP 44 – Optional dependency groups][cep-44]
- [CEP 48 – A backwards-compatible repodata update strategy][cep-48]
- [CEP 29 – MatchSpec syntax][cep-29]
- [conda-pupa][conda-pupa]
- [PyPI JSON API documentation][pypi-json-api]
- [Why conda and PyPI are different (pypackaging-native)][pypackaging-native]

## Copyright

All CEPs are explicitly [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).

<!-- links -->
[RFC2119]: https://datatracker.ietf.org/doc/html/rfc2119
[repodata-schema]: https://schemas.conda.org/repodata-1.schema.json
[repodata-record-schema]: https://schemas.conda.org/repodata-record-1.schema.json
[cep-15]: https://conda.org/learn/ceps/cep-0015
[cep-16]: https://conda.org/learn/ceps/cep-0016
[cep-26]: https://conda.org/learn/ceps/cep-0026
[cep-33]: https://conda.org/learn/ceps/cep-0033
[version-specifiers]: https://packaging.python.org/en/latest/specifications/version-specifiers/#id5
[wheel-distribution-format]: https://packaging.python.org/en/latest/specifications/binary-distribution-format/
[conda-pypi]: https://github.com/conda-incubator/conda-pypi
[conda-pypi-marker-conversion]: https://conda.github.io/conda-pypi/developer/marker-conversion/#pep-508-variables
[conda-pypi-example-repodata]: https://github.com/conda-incubator/conda-pypi/blob/main/tests/conda_local_channel/noarch/repodata.json
[cep-channel-relations]: https://conda.org/learn/ceps/cep-0042
[cep-43]: https://conda.org/learn/ceps/cep-0043
[cep-44]: https://conda.org/learn/ceps/cep-0044
[cep-48]: https://conda.org/learn/ceps/cep-0048
[cep-29]: https://conda.org/learn/ceps/cep-0029
[conda-pupa]: https://github.com/dholth/conda-pupa
[pypi-json-api]: https://docs.pypi.org/api/json/
[pypackaging-native]: https://pypackaging-native.github.io/key-issues/native-dependencies/
[cep-xxx0]: cep-XXX0.md
[cep-xxx2]: cep-XXX2.md
