# mihomo, patched

Builds of [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo) stable
releases with the patches in `patches/`, released as
`<upstream tag>-sh.<n>` (for example `v1.19.34-sh.1`).

`.github/workflows/release.yml` checks for a new upstream release daily,
applies the patches, runs the affected tests and publishes
`darwin-arm64` and `linux-amd64` binaries. If a patch no longer applies or
a test fails, nothing is published.

## Patches

- `0001`: url-test keeps a node that died after a provider update. A
  provider update replaces its proxies with new objects of the same names;
  the group matched its node by name but kept judging the old object, whose
  last delay never changes. Branch: `fix/urltest-stale-fastnode`.

Once a patch is merged upstream and released, drop it here and bump
`PATCH_REV`.
