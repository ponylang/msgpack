# msgpack

Pure Pony implementation of the MessagePack serialization format.

<!-- contributor-only -->
## Contributing with an AI assistant

Load the `pony-skills` skill when you start work on this project (see [ponylang/llm-skills](https://github.com/ponylang/llm-skills) to install or update it). Use the Pony skills it identifies for your task.

Read [CONTRIBUTING.md](CONTRIBUTING.md).
<!-- /contributor-only -->

## Linting

Run `make lint` before considering any work done. Fix all issues it reports. `make lint` runs pony-lint, which checks for style and correctness problems in Pony source files. A clean lint run is part of "done" — don't open a PR or report completion with lint issues outstanding.

## Building and testing

```bash
make test                            # build + run unit tests (default target)
make unit-tests                      # run unit tests only
make build-examples                  # compile examples only
make config=debug                    # debug build
make clean                           # clean build artifacts
make lint                            # run pony-lint over the repo
```

No external dependencies — pure Pony stdlib only.

## Conventions

- `_Unreachable()` (`_unreachable.pony`) for impossible code paths.
- Wrap memory-intensive tests in `ifdef not "ci"` to avoid OOM under the 4 GB CI limit.
