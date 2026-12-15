<!--
Copyright 2026 Exordos marketplace contributors.
Licensed under the Apache License, Version 2.0.
-->

# Agent Guide: Zammad

## Scope

This repository packages the upstream Zammad application as the Exordos
`zammad` element. The build fetches the pinned upstream source.

## Source of truth

- `exordos/elementizer.json` records the source pin and Elementizer plan.
- `exordos/exordos.yaml` describes the local Exordos build.
- `exordos/manifests/` holds deployment manifests. Build and packaging
  scripts live under `exordos/`.

The imported wrapping was published as `7.3.2-rc+20261214181150.c12ee1ff`. When changing the
upstream version, verify the upstream release and keep the version, source
pin, manifests, and build scripts consistent.

## Build and versioning

Run from this repository's root:

```sh
exordos build -i ~/.ssh/id_rsa.pub -f
```

The Exordos CLI derives the build version from Git. A release tag on `HEAD`
sets that version. Without a release tag, the CLI generates a development
version. Create or move a release tag only when the user requests it.
Keep generated artifacts under `output/` out of source changes.

## GitHub Actions

`.github/workflows/exordos-element.yml` calls the shared Exordos build
workflow. It runs on pushes to branches other than `master`, on tags,
and by manual dispatch. Tag builds are marked as `latest`. Configure the
repository secret `PUSH_CFG` for publishing.

Keep publishing credentials in GitHub Actions secrets.
