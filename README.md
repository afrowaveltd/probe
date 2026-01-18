# Probe

Probe is a smart, data-driven test engine for C projects.

It discovers tests from folders, runs them through adapters, and prints clean,
predictable results. Probe supports both one-shot CLI runs and an interactive
shell mode inspired by classic Unix tools (fdisk-style).

---

## Why Probe?

Probe is not a test framework full of macros or magic. It is a **test engine**.

* Tests are **data**, not code
* Structure over configuration (config is optional)
* Predictable behavior across projects
* Clean output for humans and CI
* Designed to be portable across languages

Probe aims to define a *test culture*, not just a tool.

---

## Core ideas

* **Folder-based discovery** – tests live in directories
* **Suites** – logical groups of tests (lexer, parser, serializer, ...)
* **Cases** – one test = one folder with input and optional expected output
* **Adapters** – small glue code that connects Probe to your project
* **Presets** – named collections of rules (quick, all, ci, bench)

---

## Default test structure (no config required)

By convention, Probe looks for tests in a `test_data` directory:

```sh
test_data/
  <suite>/
    valid/
      <case>/
        input.*
        expected.*   (optional)
    invalid/
      <case>/
        input.*
        expected.err.* (optional)
    bench/           (optional)
```

If no configuration file is present, Probe uses this structure automatically.

---

## Quick start

Run all discovered tests:

```bash
probe all
```

Run a single suite:

```bash
probe lexer
```

List discovered suites:

```bash
probe --list
```

Enter interactive shell mode:

```bash
probe shell
```

---

## Interactive shell (fdisk-style)

Probe includes an optional interactive shell for exploratory work.

Example session:

```sh
probe> root ./test_data
probe> suite lexer
probe> preset quick
probe> run
probe> fails
probe> quit
```

The shell keeps state (root, suite, preset, filters) so you don't need to repeat
long command lines.

---

## Presets (built-in)

Even without config, Probe provides built-in presets:

* **quick** (default) – small, fast subset of tests
* **all** – run everything
* **valid** – only valid tests
* **invalid** – only invalid tests
* **bench** – benchmarks and repeated runs

Presets can be extended or overridden by configuration.

---

## Configuration (optional)

Probe does **not** require configuration to run.

If present, Probe reads a configuration file (preferably `test_config.ajis`) to:

* define custom presets
* map suites to runners
* define aliases (e.g. `probe valid`)
* define mock profiles
* tweak defaults (pager, format, timeouts)

If the config is missing or invalid, Probe falls back to default behavior.

---

## Configuration discovery order

1. `--config <path>`
2. `SMART_TESTS_CONFIG` environment variable
3. `<root>/test_config.ajis`
4. `<root>/test_config.json` (fallback)
5. `./smart-tests.config`
6. `~/.config/probe/config`

---

## Output formats

Probe supports multiple output formats:

* **pretty** – human-friendly (default)
* **text** – plain text
* **json** – machine-readable
* **junit** – CI integration

Example:

```bash
probe all --format junit > results.xml
```

---

## Pager support

For large outputs, Probe automatically uses a pager when appropriate.

Default pager:

```bash
less -R -F -X -S
```

Pager behavior can be controlled via:

```bash
--pager auto|always|never
```

Pager is automatically disabled in CI environments.

---

## Exit codes

* `0` – all tests passed
* `1` – at least one test failed
* `2` – usage, discovery, or configuration error
* `3` – internal error

---

## Portability

Probe is designed to be portable:

* Core concepts are language-agnostic
* Planned ports: Rust, C#, Go, Python
* Same test structure and semantics across implementations

The goal is *one testing culture, many languages*.

---

## Philosophy

Probe does not hide failures.
Probe does not guess intent.
Probe observes, reports, and gets out of the way.

> Tests should be boring.
> Failures should be obvious.
> Tools should be honest.

---

## License

TBD (project license will be defined here).
