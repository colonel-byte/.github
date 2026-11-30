# colonel-byte/.github

Org-wide reusable workflows for the `zarf-*` package repos. Each is called with `uses: colonel-byte/.github/.github/workflows/<file>@<sha>` from a thin per-repo caller; [`colonel-byte/zarf-template`](https://github.com/colonel-byte/zarf-template) ships the callers.

| Workflow               | What it does                                                                                                                             | Inputs                                                              | Secrets (via `secrets: inherit`)                        |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------- |
| `zarf-release.yml`     | `zarf package create` per flavor/arch, sign with the org cosign key, publish to `ghcr.io/colonel-byte/zarf`; extra tag on tagged commits | `flavors` (JSON array, default `["upstream"]`), `archs`             | `COSIGN_KEY` `COSIGN_PASS` `DOCKER_HUB_USER` `DOCKER_HUB_TOKEN` |
| `zarf-renvote.yml`     | On a renovate PR, runs the caller repo's `./.github/hack/zarf.sh` (`zarf dev find-images` splice) and pushes the result as renovate[bot] | none - the per-repo hack script carries everything                  | none beyond `GITHUB_TOKEN`                              |
| `zarf-clean-images.yml`| Deletes untagged/dev image tags from ghcr and validates the package                                                                      | `package` (required, e.g. `zarf/local-path-provider`), `tags-pattern`, `keep-n-tagged` | none beyond `GITHUB_TOKEN`                              |
| `auto-merge.yml`       | Approves and auto-merges non-major dependabot PRs                                                                                        | none                                                                | none beyond `GITHUB_TOKEN`                              |

Caller example (release):

```yaml
jobs:
  release:
    # check this repo's main for the newest commit SHA to pin
    uses: colonel-byte/.github/.github/workflows/zarf-release.yml@<sha> # main
    permissions:
      contents: read
      id-token: write
      packages: write
    with:
      flavors: '["upstream"]'
    secrets: inherit
```

The renvote caller keeps the actor gate on its own job: `if: ${{ github.actor == 'renovate[bot]' }}`.

Notes:

- The cosign public key these workflows verify against lives in this repo, [`cosign.pub`](cosign.pub) (older per-repo workflows pointed at a repo named `zarf-slim-init`, which does not exist - fixed here).
- `COSIGN_*` and `DOCKER_HUB_*` should be org-level Actions secrets so `secrets: inherit` works from every repo with nothing configured per-repo.
