# uv as bundled by MindBuddy

This branch is uv at an upstream release tag plus one patch, built by
`.github/workflows/mindbuddy-build.yml` for the three targets MindBuddy ships.
MindBuddy uses only the Windows archive (into `apps/electron/vendor-src/uv/`
under the official file name) and sets the variable below on Windows only:
Windows wheels keep `METADATA` at the end, macOS wheels near the start, where
uv's streaming stops early and the patch gains nothing.

## The patch

`crates/uv-distribution/src/distribution_database.rs`, `get_wheel_metadata`:
with `UV_DOWNLOAD_WHEEL_FOR_METADATA=1`, a registry wheel whose index offers no
PEP 658 metadata is downloaded whole into the cache to read its metadata, and
the install reuses that download.

Why: the company index (JFrog Artifactory) serves no `.metadata` files and
answers range requests with the full file. uv then streams each new wheel to
the end to read `METADATA`, keeps only the metadata, and downloads the same
wheel again to install it: twice the transfer for every package new to the
cache. Without the variable, behaviour is upstream's.

## Upgrading uv

1. Branch `mindbuddy/<version>` from the upstream tag.
2. Cherry-pick the patch commit and this file and workflow commit.
3. Push; download the `uv-x86_64-pc-windows-msvc` artifact from the workflow run.
