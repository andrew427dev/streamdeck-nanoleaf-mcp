# Releasing

## Version numbers

`package.json`, both root version fields in `package-lock.json`, and the plugin manifest must match. The build stops if they do not.

| Release | Manifest |
| --- | --- |
| `x.y.z-beta.n` (`n` from 1 to 65534) | `x.y.z.n` |
| `x.y.z` | `x.y.z.65535` |

The last number keeps a stable release above its betas. This is a project rule, not an Elgato requirement.

## Steps

1. Update the version, `CHANGELOG.md` and `docs/VALIDATION.md`. Keep the plugin and action UUIDs and the saved settings compatible.
2. Check that the version is newer than earlier releases. The argument is the previous version:

   ```sh
   npm run version:check -- 0.6.0-beta.3
   ```

3. Run the checks with Node.js 24:

   ```sh
   npm ci
   npm run audit:security
   npm test
   npm run pack
   ```

4. Check the two installers and `SHA256SUMS.txt` in `dist/v<version>/`.
5. Push the branch and merge it after the macOS and Windows jobs pass.
6. Tag the merged commit, wait for the tag's checks, then publish a GitHub prerelease with the two installers and `SHA256SUMS.txt`. List what was not tested on hardware.
7. Download the published files and compare their checksums.

Never replace a published tag or file; release a new version instead. `npm run pack` also refuses to overwrite an existing version folder.
