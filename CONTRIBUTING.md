# Contributing to fsm

fsm is a lightweight C++20 finite state machine library. It is intentionally CMake-based and header-only, with a runtime table-driven API, guard predicates, entry/exit actions, and GraphViz DOT export.

## Getting started

The same basic commands CI or local validation should run:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
```

To build documentation when Doxygen is available:

```sh
cmake --build build --target doc
```

## Source style

- `.clang-format` is mandatory. Run `clang-format -i` on every modified `.hpp` / `.cpp` file before submitting.
- Match the existing style; do not reformat unrelated code.
- CMake is the build system for this project. Update `CMakeLists.txt` and tests when adding or removing public headers or test files.

## C++ rules

- C++20 only.
- Keep the public API header-only unless there is a documented reason to add compiled sources.
- Prefer explicit state/event types and avoid hidden dynamic ownership in the FSM core.
- Preserve void-context support and existing runtime FSM semantics.

## Tests

- Add a test for every bug fix.
- Add a test for every new feature.
- Tests live in `test/` and are run via CTest.
- Keep tests deterministic and avoid timing-dependent behaviour.

## Commits

Use Conventional Commits:

- `feat: ...` new feature
- `fix: ...` bug fix
- `doc: ...` documentation only
- `test: ...` test-only changes
- `chore: ...` build, CI, release work
- `refactor: ...` code change that neither fixes a bug nor adds a feature

Keep the subject under ~70 characters. Use the body to explain _why_ the change is needed, not _what_ the diff already shows.

## Pull requests

- Open an issue first for non-trivial changes so the design can be agreed before implementation.
- Keep PRs focused. One feature or one fix per PR.
- All local build and CTest checks should pass before review.

## When in doubt

Open an issue and discuss before writing code. The library is small enough that even modest design changes have outsized implications.
