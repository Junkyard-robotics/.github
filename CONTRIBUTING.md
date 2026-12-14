# Contributing to Junkyard

This guide applies to every repository in the Junkyard-robotics organization
unless the repository has its own `CONTRIBUTING.md`.

By taking part you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## Ask, report, propose

- **Questions and ideas**: [Discussions](https://github.com/Junkyard-robotics/Junkyard-library/discussions).
- **Bugs**: open an issue in the repository concerned with the *Bug report* template.
- **A mechanism you need**: open an issue in
  [Junkyard-library](https://github.com/Junkyard-robotics/Junkyard-library/issues/new/choose)
  with the *Mechanism request* template. Describe the motion you need, not
  the mechanism you think solves it.
- **Security problems**: do not open a public issue; see [SECURITY.md](SECURITY.md).

## Pull requests

1. For anything larger than a typo, open an issue first so we can agree on the
   approach.
2. Fork, branch from `main`, keep one change per pull request.
3. Run the repository's checks locally (below) before pushing; CI runs the same.
4. Describe what changed and why, and how you checked it.

### Junkyard-library

```sh
uv sync
uv run pytest
uv run ruff check . && uv run ruff format --check .
uv run junkyard schemas --check
uv run junkyard leak-check
```

To add a mechanism, follow
[docs/authoring-a-mechanism.md](https://github.com/Junkyard-robotics/Junkyard-library/blob/main/docs/authoring-a-mechanism.md).
A mechanism is published only if it passes every automatic gate; run
`uv run junkyard build --only <id>` until it does.

### biomimicry

```sh
uv sync
make ci         # lint, schema, privacy and leak checks, tests
make e2e        # every example end to end
```

New footage goes in a folder with a `sources.yaml` naming each clip's view,
owner, licence and origin. Only submit clips you have the right to license
under CC BY 4.0.

## Rules for content

- Every number comes from the code, the data or a command you ran. Unknown is
  `null`, never a guess.
- Do not claim strength, fit, printability or manufacturability: the projects
  compute kinematics and estimate motion from video; nothing is physically
  validated yet.

## Licence of contributions

Code is under Apache-2.0 (`LICENSE`); data, text and renders under CC BY 4.0
(`LICENSE-DATA`). By submitting a contribution you agree that it is licensed
under the same terms as the files it changes.
