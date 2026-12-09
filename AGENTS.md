# actions-build-and-tag

Publishes a JavaScript GitHub Action onto its release tag.

Forgejo at shark5060/actions-build-and-tag is the source of truth. Checks live in `.forgejo/workflows` on `build-node26` and `light-node26`. A `permissions` key in those files warns on every run and leaves token scopes unchanged.

Consumers install iShark5060/actions-build-and-tag from GitHub. The publish workflow stays in `.github/workflows/release.yml` and runs on `ubuntu-latest`. After it moves the release tags on GitHub, `sync-tags` force-pushes those tags to Forgejo. The Forgejo push mirror copies tags back to GitHub, so a skipped sync puts the pre-publish tag back.

GitHub runs JavaScript actions on Node 24, so `runs.using` and the esbuild target stay `node24`. The published entry is CommonJS at `dist/index.cjs` because the runner loads it with `require()`. Development and CI use Node 26.
