# Canary Release Flow

Stable SemVer tags such as `v3.6.2` trigger `.github/workflows/release.yml`.
The workflow builds Linux x64 and Windows x64 runtime packages, then publishes
both as assets on a GitHub Release in this repository.

## Release contents

- `canary-linux-release.zip`: `canary`, `libbot_engine.so`, `config.lua.dist`,
  `LICENSE`, build metadata, and SHA-256 checksums. The binary targets
  x86-64-v2.
- `canary-windows-release.zip`: `canary.exe`, `config.lua.dist`, `LICENSE`,
  build metadata, and SHA-256 checksums. The bot engine is linked into the
  executable on Windows.

The packages do not include the world map, database, or datapacks. Follow the
deployment guides and use compatible Canary data. GitHub also provides source
archives for the tagged commit.

## Publish

Create and push an annotated tag from the tested `main` commit:

```bash
git switch main
git pull --ff-only origin main
git fetch --force --tags origin
git tag -a v3.6.2 -m v3.6.2
git push origin v3.6.2
```

`src/core.hpp`'s `SERVER_RELEASE_VERSION` must match the tag. A release tag
must not be reused for a different source revision. After the workflow finishes,
verify both platform ZIPs are present and check their included `SHA256SUMS`.

Choose the next SemVer version based on changes since the previous release:

- **Patch**: bug fixes, crash fixes, non-breaking build/release fixes, and
  compatibility corrections that do not require operator changes.
- **Minor**: backwards-compatible features, optional config, or compatible
  migrations and deployment improvements.
- **Major**: breaking config, deployment, database, API, or protocol changes
  that require deliberate migration.

## Validation

The repository's CI must pass on the commit to be tagged. The release workflow
then independently builds each platform and publishes only when both builds
succeed. Linux packages use x86-64-v2; they require a CPU supporting that
instruction level.
