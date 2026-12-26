# semantic-debian-template

Template for Debian packages with semantic releases and GitHub release assets.

## What is included

- `.github/workflows/semantic.yml` and `assign-pr.yml` from `semantic-basic-template`.
- `.github/workflows/debian.yml` builds binary Debian packages on pull requests to `main` and `rc`, and attaches `.deb` files to published GitHub releases.

## Using the template

Provide your own Debian packaging metadata under `debian/` and project sources. The template does not prescribe the source directory layout. Enable the Debian workflow in the generated repository if necessary.

The release workflow validates the Debian changelog version against the release tag (`vX.Y.Z` or `vX.Y.Z-rc.N`, mapped to `X.Y.Z` or `X.Y.Z~rc.N`).

Disable the Debian workflow in the template repository itself, which intentionally contains no package sources.

<!-- Keep this repository marked as a GitHub template so inherited workflow updates trigger downstream releases. -->
