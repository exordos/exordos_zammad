<!--
Copyright 2026 Exordos marketplace contributors.
Licensed under the Apache License, Version 2.0.
-->

# Exordos Zammad

Exordos element wrapper for Zammad.

- Element name: `zammad`
- Published element version: `7.3.2-rc+20261214181150.c12ee1ff`
- Farm status: `VERIFIED`
- Upstream source: <https://github.com/zammad/zammad/archive/refs/tags/7.3.1.tar.gz>

The pinned source and Elementizer build plan are recorded in
`exordos/elementizer.json`. The build fetches the upstream application source.

The Elementizer stamp records `7.3.1`. The published wrapping is identified by version `7.3.2-rc+20261214181150.c12ee1ff`.

## Build locally

Run from the repository root with the Exordos CLI and a public SSH key:

```sh
exordos build -i ~/.ssh/id_rsa.pub -f
```

The generated artifacts go under `output/`. The `-f` option rebuilds existing
output.

## Versioning and releases

The Exordos CLI derives the build version from Git. A release tag on `HEAD`
sets the version. Without a release tag, the CLI generates a development
version.

## GitHub Actions

`.github/workflows/exordos-element.yml` calls the shared Exordos build
workflow. It runs on pushes to branches other than `master`, on tags,
and by manual dispatch. Tag builds are marked as `latest`. Configure the
repository secret `PUSH_CFG` for publishing.
