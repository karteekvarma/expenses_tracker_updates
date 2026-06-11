# Release process

Run these steps from the private Spendlight source repository.

1. Update `version` in `package.json`.
2. Commit the version change.
3. Push the private source branch.
4. Push a matching tag, for example:

```powershell
git tag v0.3.0
git push origin main
git push origin v0.3.0
```

The private repository workflow builds the installer and publishes these files to this repository's GitHub Releases:

- `Spendlight-Setup-<version>.exe`
- `Spendlight-Setup-<version>.exe.blockmap`
- `latest.yml`

Installed Spendlight apps read `latest.yml` from the latest release and highlight the in-app update button when a newer version is available.

Do not manually commit generated installer files to this repository. If a release needs to be corrected, upload corrected assets to the GitHub Release or publish a new version tag from the private source repository.
