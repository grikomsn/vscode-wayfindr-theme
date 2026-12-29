# Publishing

Extension: `grikomsn.wayfindr-theme`. Releases follow the sibling Copilot Chat projects' Changesets workflow.

1. Add a user-visible change with `npm run changeset` and commit its note with the implementation.
2. Push to `main`; the Release workflow opens or updates the version PR.
3. Merge that PR after CI passes on Node.js 22, 24, and 26.
4. The workflow packages and publishes the VSIX, then attaches it to the matching GitHub release.

Changesets handles versioning only; nothing is published to npm. Packaging uses the manifest version and rewrites README links to GitHub. Development files and dependencies are excluded.

## Trusted publishing

The Release workflow publishes with `vsce publish --oidc`: GitHub Actions requests a short-lived OIDC token (`id-token: write`) and the Marketplace exchanges it, so no access token is stored. The `vscode-wayfindr-theme release` policy on the [`grikomsn` publisher](https://marketplace.visualstudio.com/manage/publishers/grikomsn/trustedpublishing) accepts only `release.yml` in `grikomsn/vscode-wayfindr-theme`. Update that policy before renaming the workflow or moving the repository.

There is no token fallback; if the exchange fails, the release fails.

## Local package

```sh
npm ci
npm run package
```

`npm run release` publishes the packaged VSIX and works only inside GitHub Actions; use the version PR for releases.

[VS Code publishing guide](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)
