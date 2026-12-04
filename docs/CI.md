# CI: what it is and why we have it

**What.** CI ("continuous integration") is a set of checks GitHub runs by itself
every time someone opens a pull request or pushes to `main`. The recipe lives in
`.github/workflows/ci.yml`. You see the result as a green tick or a red cross on
the pull request.

**Why.** It catches "it worked on my machine" before it reaches anyone else.
Nobody has to remember to run the tests: GitHub runs them every time, the same
way, on a clean computer. Red means don't merge.

## What SpadeSys checks

| Job | What it proves | Run it yourself |
| --- | --- | --- |
| `api-tests` | The Python logic (type inference, hashing, readers, transforms, dev data) still gives the right answers. | `cd api && python -m pip install -e ".[dev]" && python -m pytest` |
| `web-build` | The React UI has no TypeScript errors and still builds. | `cd web && npm ci && npm run build` |
| `api-image` | The API's Docker image still builds from a fresh clone. | `docker build ./api` |

## Adding a test

1. Find the file in `api/tests/` that matches what you changed (or make `test_<thing>.py`).
2. Write a function whose name starts with `test_` and use `assert` to say what should be true.
3. Run `python -m pytest` in `api/`. Push. CI runs it too.

A good first test: a bug you just fixed. Write the test that would have caught it,
so it can never come back quietly.
