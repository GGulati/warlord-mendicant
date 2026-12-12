# Warlord Mendicant deployment

Use the existing GitHub Actions workflows for all deployments. Never publish
from a workstation or edit the generated `gh-pages` branch by hand.

- Open a PR from a branch in this repository against `master`. On open, update
  or reopen, **Build dist** builds the PR head with read-only permissions.
  **Pages** runs from `master`, checks the current PR head, deploys the site and
  updates one bot comment with the full commit SHA and playable URL
  `https://ggulati.github.io/warlord-mendicant/pr-<number>/`.
  Keep the trailing slash. Closing or merging removes that directory.
- Use only trusted same-repository branches. Fork builds are excluded because
  preview JavaScript would share the production site's origin. Never run PR
  code or install dependencies in the privileged publisher.
- Every push to `master` deploys production at
  `https://ggulati.github.io/warlord-mendicant/`. For a manual redeploy,
  choose **Actions → Pages → Run workflow → master**. This preserves previews.
- The serialized publisher stores the complete site on `gh-pages`. A push
  with `GITHUB_TOKEN` cannot trigger branch-based Pages publishing. The same
  run uploads the combined site and calls `actions/deploy-pages` directly.
  Check the **Pages** deployment and live HTTP verification steps before
  reporting success. A green build or a branch commit alone is insufficient.
  Re-run failed publishing jobs to retry, even if the branch already changed.

## Repository settings

Keep **Settings → Pages → Source** set to **GitHub Actions** and allow
`master` to deploy to the `github-pages` environment without manual approval.
Allow the official GitHub actions used here and let the publisher create and
push `gh-pages` and comment on PRs. The workflows request the needed token
permissions per job. No PAT, deploy key or additional secret is required.

The publisher must first land on the default branch. After that initial merge,
check production and push an update or reopen any existing PR needing a preview.

## Local verification

Use Node 24 and `npm ci`. For development use `npm run dev`. There is no
package test script. To check both production and a nested preview, run from
the repository root with `PR_NUMBER` unset:

```sh
root=$(mktemp -d)
npm run build
cp -R dist "$root/warlord-mendicant"
PR_NUMBER=42 npm run build
cp -R dist "$root/warlord-mendicant/pr-42"
python3 -m http.server 3000 --bind 127.0.0.1 --directory "$root"
```

Open both paths on port 3000 and click **Play Game**. Check for console
errors, failed requests and preview requests escaping the preview directory.
Use relative Phaser asset paths or Vite's base URL for new assets.
