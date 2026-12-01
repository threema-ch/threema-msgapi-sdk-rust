# Releasing

Set variables:

```shell
export VERSION=X.Y.Z
export GPG_KEY=E7ADD9914E260E8B35DFB50665FDE935573ACDA6
```

Update version numbers:

```shell
vim -p Cargo.toml
cargo update
```

Update changelog:

```shell
vim CHANGELOG.md
```

Commit & tag:

```shell
git commit -S${GPG_KEY} -m "Release v${VERSION}"
git tag -s -u ${GPG_KEY} v${VERSION} -m "Version ${VERSION}"
````

Publish:

```shell
cargo publish
git push && git push --tags
```
