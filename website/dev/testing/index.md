# Testing

Use this guide to add testing to a project created from the template. The template's CI runs Prek. Set up pytest and add a separate CI step once your project has tests.

## Test Types

| Type | Purpose |
| --- | --- |
| [Unit](unit-tests.md) | Test a single function or class in isolation |
| [Integration](integration-tests.md) | Test multiple components together |
| [Property-based](property-tests.md) | Verify invariants across many generated inputs |
| [Optional markers](optional-markers.md) | Group slow tests or tests that depend on optional local setup |

## Running Tests

After [initializing your Python project](../setup/from-template.md#initialize-the-python-project), add the test dependencies from its root:

```bash
uv add --dev pytest pytest-cov
```

Once you have tests, run them with `uv run pytest`. To report coverage, run `uv run pytest --cov --cov-report=term-missing`. If your project adopts a minimum coverage threshold, add `--cov-fail-under` with the chosen value and use the same command in CI.

## File Layout

When tests are added, use a standard `tests/` layout:

```text
tests/
  conftest.py
  unit/
    test_example.py
  integration/
    test_example_flow.py
  property/
    test_example_properties.py
```

Keep tests small, deterministic, and independent of network access by default.

## Related

- [Unit Tests](unit-tests.md)
- [Integration Tests](integration-tests.md)
- [Property-Based Tests](property-tests.md)
- [Optional Test Markers](optional-markers.md)
- [Developer Setup](../setup/index.md)
