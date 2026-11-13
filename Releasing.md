# Releasing

1. Update the version in `control/includes/version.php`, `composer.json`, `package.json`, `package-lock.json`,
   `lib/vendor/composer/installed.php`; refresh the `composer.lock` hash (`composer update --lock`).
2. Add a `CHANGELOG.md` section (`## [X.Y.Z] - YYYY-MM-DD`) and the link at the bottom.
3. Run the tests (see [Development](Development)) and `php phpstan.phar analyse`.
4. Commit, then tag and push:

```powershell
git add -A
git commit -m "Release X.Y.Z"
git push origin main
git tag -a vX.Y.Z -m "SubjectsPlus X.Y.Z"
git push origin vX.Y.Z
```

The **release** workflow then lints on PHP 8.1 – 8.5, checks that the tag matches `version.php`, builds and
verifies the bundles, packages `SubjectsPlus-X.Y.Z-stable.zip` / `.tar.gz` with `SHA256SUMS.txt` and a CycloneDX
SBOM, **signs** them (GitHub build-provenance attestation) and publishes the release with the CHANGELOG section as
notes.

If the workflow cannot publish (*Create release* fails): *Settings → Actions → General → Workflow permissions →
Read and write*, then *Re-run failed jobs*.

Building archives yourself: `bash build/package-release.sh` (Windows:
`powershell -ExecutionPolicy Bypass -File build\package-release.ps1`) → `dist/`.

A tag that has not been released yet can be moved:

```powershell
git tag -d vX.Y.Z
git push origin :refs/tags/vX.Y.Z
git tag -a vX.Y.Z -m "SubjectsPlus X.Y.Z"
git push origin vX.Y.Z
```
