# BLAKE2b-256

Compute the unkeyed 32-byte BLAKE2b digest of public byte sequences for content identity. The digest length is part of the algorithm initialization.

| Package | Compiler | Maturity | Direct package dependencies |
|---|---|---|---|
| `digest@0.1.0` | Clyth V1.0.0 | Qualified | None |

## Install with clythp

Once the official release assets and reviewed registry index are public, run these commands in your application directory. Keep the generated `clyth.lock` with the application's source to pin the package closure.

```sh
registry=https://raw.githubusercontent.com/mali5820k/clythp-public-registry/main/clyth-repo-store.json
clythp --registry "$registry" lock digest@0.1.0 -o clyth.lock
clythp sync clyth.lock --dest .clythp
clythp verify clyth.lock --dest .clythp
```

## Try the example

The example reads input.bin and writes 64 hexadecimal characters to digest.hex. The check includes an embedded zero byte and compares the complete result with Python hashlib. See the [example source](examples/hash-file.clyth).

Use the installed Clyth V1.0.0 SDK and Python 3.11 or later. This example builds without clythp, network access or a package registry. Run from the repository root.

```sh
python3 tests/check.py
```

The check compiles the current checkout, exercises the resulting executable and keeps the executable and application license metadata in `.build/check/`. 
## Build the example against a locked installation

From this repository, with `clythp` and `clythc` on PATH and the offline source mirror extracted, run the following commands. The public compiler verifies the local installation against `release.lock` before binding the modules.

```sh
mkdir -p .build
clythp --offline --registry "$CLYTH_OFFLINE_REGISTRY" sync release.lock --dest .clythp
clythc build examples/hash-file.clyth --package-lock release.lock --package-dir .clythp -o .build/example
```

## Qualification and dependencies

Native counted input and distinct output ownership. This implementation adapts the public-domain/BSD-2-Clause Monocypher implementation under its BSD-2-Clause option.

## Reproduce a source release

From a clean checkout, run `python3 build-release.py --out .build/release` with the installed SDK on PATH and a new output directory. See [RELEASING.md](RELEASING.md) for the independent artifact and versioning procedure.

## Licensing & Implementation Provenance

| File | Description |
|---|---|
| [LICENSE](LICENSE) | MIT license covering original Clyth contributions, adaptations, and modifications. |
| [UPSTREAM_PROVENANCE.md](UPSTREAM_PROVENANCE.md) | Technical provenance, pinned upstream commits, original authors, applicable licenses, adapted components, and Clyth-specific modifications. |
| [ExternalLicenses.json](ExternalLicenses.json) | Canonical machine-readable external licensing records, including applicable license texts and copyright notices. |
| [ExternalLicenses.md](ExternalLicenses.md) | Generated human-readable representation of the external licensing records. |

Applicable upstream license terms and copyright notices remain in effect for their respective components. Retain original notices and the generated `.licenses.json` when redistributing compiled modules or applications. Run `python3 scripts/render-licenses.py --check` to verify the local inventory.


### Upstream Acknowledgment & Maintenance Responsibility

Clyth gratefully acknowledges the original developers, maintainers, and contributors whose open-source implementations have contributed to the development of its compiler, standard library, and package ecosystem.

Where an upstream implementation has been ported, translated, or adapted into Clyth, the resulting implementation is independently developed and maintained by the Clyth project. These adaptations are not official upstream releases and do not imply endorsement, affiliation, or maintenance responsibility on the part of the original developers.

Bug reports, feature requests, performance concerns, and support requests specific to Clyth implementations should be directed to the respective Clyth repository rather than to the original upstream maintainers.

All applicable upstream copyrights, licensing terms, and implementation provenance are preserved and acknowledged.
