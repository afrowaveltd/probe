# Probe — Virtual Application Example

This example demonstrates **Probe in full context**:

* a small virtual application
* a complete Probe adapter
* realistic test data (valid / invalid / bench)
* and multiple output modes

The goal of this example is **education and reference**, not performance or feature depth.

Everything here is intentionally small, readable, and explicit.

---

## 1. What is the virtual application?

The virtual application is a **tiny expression language**.

It supports:

* integers
* `+`, `-`, `*`, `/`
* parentheses

Examples:

```bash
1 + 2 * 3
(1 + 2) * 3
```

The application is deliberately simple so that Probe behavior is easy to observe.

---

## 2. Project structure

```bash
examples/virtual_app/
  app/                # The virtual application logic
  adapter/            # Probe adapter for the app
  test_data/           # Folder-based tests
```

### app/

* `vapp_lexer.c` — tokenization
* `vapp_parser.c` — AST building
* `vapp_serializer.c` — canonical output

### adapter/

* `vapp_probe_adapter.c`
* `vapp_probe_adapter.h`

This adapter connects Probe suites to application logic.

---

## 3. Test suites

### lexer

Tests lexical analysis.

```bash
lexer/
  valid/
    numbers_simple/
    operators_basic/
  invalid/
    unknown_character/
```

Expected output:

* token stream (`expected.tokens.txt`)

---

### parser

Tests syntax and precedence.

```bash
parser/
  valid/
    precedence_01/     # 1 + 2 * 3
    parens_01/         # (1 + 2) * 3
  invalid/
    unbalanced_paren/
```

Expected output:

* AST or canonical form

---

### roundtrip

Tests full parse → serialize → parse consistency.

```bash
roundtrip/
  valid/
    simple_expr/
```

Expected output:

* canonical serialized expression

---

### bench

Measures performance.

```bash
bench/
  bench/
    expr_large/
```

Bench cases may include thresholds or repeat counts.

---

## 4. Running the example

From the Probe repository root:

```bash
probe --root examples/virtual_app/test_data all
```

Run only the lexer suite:

```bash
probe --root examples/virtual_app/test_data lexer
```

Run invalid tests only:

```bash
probe --root examples/virtual_app/test_data invalid
```

---

## 5. Interactive shell

The virtual application works particularly well with the Probe shell:

```bash
probe shell
```

Inside the shell:

```bash
probe> root examples/virtual_app/test_data
probe> suite parser
probe> preset quick
probe> run
```

---

## 6. Example failure output (pretty)

```bash
[FAIL] parser/unbalanced_paren

(1 + 2
     ^
error: unexpected end of input
```

Verbose mode shows context and caret position.

---

## 7. JSON output

```bash
probe --root examples/virtual_app/test_data all --format json
```

Example snippet:

```json
{
  "suite": "parser",
  "case": "unbalanced_paren",
  "status": "FAIL",
  "message": "unexpected end of input"
}
```

---

## 8. JUnit output (CI)

```bash
probe --root examples/virtual_app/test_data all --format junit > report.xml
```

Exit code:

* `0` — all tests passed
* `1` — one or more tests failed

---

## 9. Adapter overview

The adapter maps suites to runners:

* `lexer` → `vapp_lexer_run()`
* `parser` → `vapp_parser_run()`
* `roundtrip` → `vapp_roundtrip_run()`
* `bench` → `vapp_bench_run()`

Each runner:

* receives case paths
* executes application logic
* returns normalized status and message

---

## 10. Exit code handling in host applications

### Embedded usage

```c
int rc = probe_run(&config, &adapter);
if (rc == 0) {
    printf("All tests passed\n");
} else if (rc == 1) {
    printf("Some tests failed\n");
} else {
    fprintf(stderr, "Probe error: %d\n", rc);
}
return rc;
```

### CLI usage

```bash
probe all
if [ $? -ne 0 ]; then
  echo "Tests failed"
fi
```

---

## 11. Why this example matters

This virtual application exists to show:

* how Probe discovers tests
* how adapters are structured
* how failures are reported
* how different output formats behave

It is intentionally simple, readable, and complete.

Use it as:

* a learning tool
* a reference implementation
* a template for your own projects

---

Probe does not require examples.
But examples make tools human.
