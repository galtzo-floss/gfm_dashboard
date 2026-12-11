# gfm_dashboard

Overview dashboard for the galtzo FLOSS project space.

## Setup the project space

```sh
bin/setup-floss-env ~/src/my            # clone everything into ~/src/my/<org>/<repo>
bin/setup-floss-env --update ~/src/my   # also fast-forward existing clones
bin/setup-floss-env --dry-run ~/src/my  # preview
```

After cloning, it runs each org's `.github/bin/sync-family-root` to materialize family-root tooling.
Repos come from each org's `.github/.kettle/family.yml` (`members.roots`), plus each org's `.github` repo.
Monorepos (e.g. `structuredmerge/structuredmerge-ruby`) are cloned whole; their gems live under `gems/`.
Local path variances go in `LOCAL_PATHS` (e.g. `structuredmerge/structuredmerge-ruby` → `structuredmerge/ruby`).
Edit `ORGS` / `MONOREPOS` in the script to change the set. Needs `git` and an authenticated `gh`.
