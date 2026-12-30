# Handoff

Where the work stands, for the next session. Updated 2026-12-30. Real hostnames, addresses and
credentials are deliberately not here (this repository is public); the deployment record is kept
privately with the owner.

## State

| Item | State |
|---|---|
| Latest release | **v0.28.0** (pgeo 0.23.0, pelias-prep 0.2.1), 2026-11-11 |
| `main` | 0.28.1 (pgeo 0.23.1, pelias-prep 0.2.2): dependency updates from #49. Not tagged, so not released |
| Images | `ghcr.io/johnzastrow/pgeo-build`, `pgeo-api`, `pgeo-db`, public, linux/amd64, with SBOMs and provenance attestations; built by the release workflow |
| CI | `.github/workflows/ci.yml`: ruff, unit tests, pip-audit, npm audit, gitleaks. Green on `main` |
| Release automation | `.github/workflows/release.yml` on any `vX.Y.Z` tag: images, bundle asset, GitHub release |
| Security alerts | Dependabot: 1 open (Pillow, `report` only, no fixed release; excepted in `ci.yml`). CodeQL: 0 open |
| Branch protection | `main`: no force-push or deletion; the 4 CI jobs are required for pull requests; admins bypass |
| Deployment | None. The public deployment was retired on 2026-12-01 |
| Dependency updates | Dependabot on GitHub only; Renovate is off (`renovate.json`) |

## Done on 2026-12-30

- #49 gathered the open Dependabot and Renovate pull requests, which are all closed. All three
  images build. A Maine and New Hampshire database made with the new `pgeo-build` was served by the
  updated bundle, and the pgeo tests passed against it (294 passed, 1 skipped; accuracy 93.7%).
  `pgeo-db` was built but not used to serve.

## Done on 2026-11-01

- `docs/STACK_COMPARISON.md`: pgeo, Pelias, Photon and Nominatim compared on requirements and stack;
  section 9 covers how small the stack can be (four shapes, Caddy instead of nginx). The README has
  a requirements section.
- Security review, three batches: input validation, error sanitising, rate limiting behind a
  proxy, container hardening, digest pins, dump checksums, SSH drop-in, CI, Dependabot, CodeQL.
- Configurable limits, statement timeout and rate limits (`docs/CONFIGURATION.md`).
- Releases 0.23.0 and 0.23.1. 0.23.1 exists because the first real build found expired upstream
  pins (Overture, Protomaps) and an Overture schema change.
- First end-to-end test of the published artefacts, then the public deployment.

## Open, in priority order

1. **Accuracy ground truth is stale.** On current data Maine scores 92.9% against 95.7% for the
   2026-09-25 run (`data/accuracy/pgeo-bundle-0.20.0-rainbozen.json`). Most of the 48 regressions
   are addresses whose points moved in current OpenAddresses data, and the Biddeford OpenAddresses
   source has no current run. Re-derive `tests/accuracy/cases.json` from current data
   (`tests/accuracy/build_cases.py`) before comparing again.
2. **0.28.1 is not released.** Push the `v0.28.1`, `pgeo-v0.23.1` and `prep-v0.2.2` tags to publish it.
   The updated release workflow has not run yet.
3. **Dependencies held back:** DuckDB 2.0 (major; DuckDB does all the data loading, and the prep tests
   failed on it) and Slidev 53.7 (needs an extra package to build the deck). Remove the Pillow
   exception from `ci.yml` when a fixed release exists.
4. **Untested by any automated test:** the SQL changes and the Ansible changes from the security
   review run only in deployment. The bundle, swap, role script, nginx template and container
   hardening were exercised on the 2026-11-01 deployment; the Ansible roles were not.
5. **The serving bundle has no API keys.** Per-client rate limits only. This matters again if it is
   redeployed.
6. `report/tests`: 19 tests fail: the line counts and versions stated in the report no longer match
   the files. The report describes what was measured; CI does not run these tests.

## How to pick up

- Build and test: Docker on the Linux build box. `docker run --rm -v ./data:/data -e PGEO_BUILD=me
  ghcr.io/johnzastrow/pgeo-build:0.23.0 build`, then `dump`. Serve with the release bundle and
  `pgeo_swap.sh`, then `tests/compat/compat_test.py --sql <base>` and
  `tests/accuracy/run_accuracy.py --engine pgeo --base <base> --rps 8` (stay under the edge's
  10 r/s limit).
- Copying the repo to Linux from a Windows checkout: `git -c core.autocrlf=false archive HEAD`.
  A plain copy carries CRLF and the scripts fail with `bash\r`.
- A release is a version bump, a CHANGELOG section, and a pushed `vX.Y.Z` tag (plus component
  tags `pgeo-vX.Y.Z`, `prep-vX.Y.Z` when those change). The workflow does the rest.
