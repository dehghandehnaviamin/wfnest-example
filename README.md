# wfnest example

A small monorepo that uses [wfnest](https://github.com/dehghandehnaviamin/wfnest) to keep each GitHub Actions workflow next to its service.

| You edit | GitHub runs |
| --- | --- |
| `apps/api/.github/workflows/test.yml` | `.github/workflows/api--test.yml` |
| `apps/api/.github/workflows/lint.yml` | `.github/workflows/api--lint.yml` |
| `apps/api/.github/workflows/deploy.yml` | `.github/workflows/api--deploy.yml` |
| `apps/web/.github/workflows/test.yml` | `.github/workflows/web--test.yml` |

Things to look at:

- A change in `apps/web` does not run the api workflows, and the other way around. This comes from `scopePaths: true` in `wfnest.yml`.
- `api / Test` calls the reusable workflow and the local action that sit next to it.
- `api / Deploy` starts after `api / Test` succeeds on `main`. It only prints a message.
- `.github/workflows/wfnest.yml` is written by hand. It fails when someone forgets to run `wfnest build`.

## License

MIT
