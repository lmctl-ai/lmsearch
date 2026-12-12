# AGENTS.md

lmsearch is a native C++ vector and neural search CLI and lmscript host combining ONNX, FAISS and AutoFaiss logic with the embedded lmcode VM (`vendor/lmcode/`). Sources are in `src/`, the DSL schema in `schema/lmsearch.dsl.json`, tests in `tests/` and `test.lms`.

## Relationships

```repo-map
repo: lmctl-ai/lmsearch
depends_on: lmctl-ai/lmcode-cpp # Embedded VM and standard library pinned in sdk.lock
```

## Start here

Read [durable-memory/index.md](durable-memory/index.md) first. It lists the chapters (architecture, build and test, status, open items). Then read [README.md](README.md) for usage.

## Build and test

```sh
make            # portable C++17 binary at build/lmsearch
make test       # SDK lock, schema parity and all .lms suites (needs lmscript)
```

## Rules for agents

- Keep changes small and focused; match the style of the surrounding code.
- Run the repository's tests before committing; do not weaken or delete tests to make them pass.
- Do not commit secrets, credentials, tokens or build output.
- Do not edit generated files (schemas, signatures, indexes) by hand; regenerate them with the repository's scripts.
- Update the matching durable-memory chapter when behavior, build steps or status change.
- Do not change CI workflows unless that is the task. Never force-push.
