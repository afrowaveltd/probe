# Probe — Design

> Probe observes. It does not guess.
> It reports. It does not judge.
> Then it gets out of the way.

This document defines the **behavioral contract** of Probe.
It describes how Probe behaves, what it promises, and what it deliberately avoids.

Probe is designed in the Afrowave style:
**technically precise, human-first, calm, and inviting**.

---

## 1. What is Probe

Probe is a **data-driven test engine**.

It discovers tests from folders, runs them through adapters, and produces clean,
predictable output for humans and machines.

Probe is not a framework, not a macro system, and not a DSL.
It is an engine that applies the same rules, everywhere, every time.

Probe supports two primary modes:

* **One-shot CLI** (for scripts, CI, automation)
* **Interactive shell** (fdisk-style, for exploration and daily work)

---

## 2. Non-goals

Probe intentionally does **not** attempt to:

* Hide errors or auto-correct failures
* Generate tests from code
* Replace debuggers or profilers
* Enforce project-specific logic
* Become a universal mocking framework

Probe prefers clarity over cleverness.

---

## 3. Mental model

Probe uses a small set of stable concepts:

* **Suite** — a logical group of tests (e.g. `lexer`, `parser`)
* **Case** — a single test, represented by a folder
* **Runner** — adapter code that executes a case
* **Preset** — a named collection of rules
* **Root** — the directory where test data lives

One case is one folder.
One folder is one test.

---

## 4. Default behavior (no configuration)

Configuration is optional.
If no config file is present, Probe operates entirely by convention.

### 4.1 Root discovery

Probe discovers the test root using the following precedence:

1. `--root <path>`
2. `SMART_TESTS_ROOT` environment variable
3. Automatic search:

   * `./test_data`
   * `../test_data`
   * `../../test_data`
   * `./tests/test_data`
4. Interactive prompt (TTY only)

If no root is found and Probe is not running interactively,
it prints help and exits with code `2`.

---

### 4.2 Test structure

By convention, tests are organized as:

```sh
<root>/
  <suite>/
    valid/
      <case>/
        input.*
        expected.*      (optional)
    invalid/
      <case>/
        input.*
        expected.err.*  (optional)
    bench/              (optional)
```

A **case** is any directory that contains an input file.

---

### 4.3 Expectations

* `valid` cases are expected to **pass**
* `invalid` cases are expected to **fail**
* `bench` cases measure performance and may have thresholds

If no expected output is present, Probe only checks pass/fail semantics.

---

### 4.4 Built-in presets

Without configuration, Probe provides built-in presets:

* **quick** (default)

  * stable subset of tests
  * capped total count

* **all**

  * run everything

* **valid**

  * only valid cases

* **invalid**

  * only invalid cases

* **bench**

  * benchmark cases with repeat runs

Presets are deterministic.

---

## 5. Configuration is optional

If present, Probe reads `test_config.ajis` from the root directory.

Configuration:

* extends default behavior
* never replaces it entirely
* is **additive**

If configuration is missing or invalid, Probe:

* emits a warning
* falls back to defaults

Probe must always be usable without configuration.

---

## 6. CLI modes

### 6.1 One-shot mode

Used for scripts and CI:

```bash
probe all
probe lexer --preset quick
```

Behavior is fully controlled by flags.
No interaction is attempted.

---

### 6.2 Shell mode

Shell mode provides a persistent session.

It is entered when:

* `probe shell` is invoked
* or `probe` is run with no arguments in a TTY

The shell holds state and avoids repeated flags.

---

## 7. Shell behavior (fdisk-style)

The shell maintains a session state:

* root
* suite
* preset
* kind
* filter
* output format
* pager mode
* mock profile

Commands are short, predictable, and discoverable:

* `root`, `suite`, `preset`, `kind`, `filter`
* `ls`, `lt`, `run`, `fails`, `rerun`
* `show`, `doctor`, `help`, `quit`

Short aliases are allowed (`r`, `l`, `q`).

---

## 8. Test execution contract

Probe core does not know project logic.

Execution is delegated to **adapters** via runners.

For each case, the runner receives:

* case metadata
* paths to input and expected files
* selected mock profile and parameters

The runner returns:

* status (OK / FAIL / XFAIL / SKIP)
* a short message
* optional artifacts

Probe never interprets domain data.

---

## 9. Output and reporting

Probe supports multiple output formats:

* **pretty** — human-friendly (default)
* **text** — plain
* **json** — machine-readable
* **junit** — CI integration

Output format does not affect execution semantics.

---

## 10. Pager and TTY rules

Probe uses a pager only when appropriate:

* output is a TTY
* output is expected to be long
* pager is not disabled

Default pager:

```sh
less -R -F -X -S
```

Pager is disabled automatically in CI environments.

---

## 11. Exit codes

Probe uses stable exit codes:

* `0` — all tests passed
* `1` — one or more tests failed
* `2` — usage, discovery, or configuration error
* `3` — internal error

Exit codes are part of the compatibility contract.

---

## 12. Portability contract

Probe defines a portable testing culture:

* folder-based tests
* optional declarative config
* stable presets and semantics
* predictable outputs

These concepts must remain compatible across implementations
in other languages.

---

## 13. Future extensions (non-breaking)

Allowed future extensions include:

* additional output formats
* optional TUI (ncurses)
* richer mock profiles
* distributed execution helpers

Core behavior and defaults must remain stable.

---

## Closing note

Probe exists to make failure visible,
not frightening.

A test engine should be boring when things work
and unmistakable when they do not.

Probe prefers calm certainty over noisy confidence.
