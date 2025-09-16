#  Elixir Testing Cheat Sheet

Quick reference for ExUnit, tags, coverage, and common testing patterns in Elixir.

---

##  Running Tests

```bash
# Run all tests
mix test

# show test coverage
mix test --cover

# Run only tests in a file
mix test test/my_app/accounts_test.exs

# Run a specific line (test case)
mix test test/my_app/accounts_test.exs:42

# Run only tests matching `:focus` tag
mix test --only focus

# Exclude slow tests
mix test --exclude slow
```
---

# Tagging tests

### tagging individual tests 

```ex

  @tag :focus
  test "this will run only with --only focus" do
    assert 1 + 1 == 2
  end

  # tests marked with skip are skipped in mix test
  @tag :skip
  test "this will run only with --only focus" do
    assert 1 + 1 == 2
  end

```

### tagging group of tests
```ex 
describe "math operations" do
  @describetag math: true

  test "addition" do
    assert 2 + 2 == 4
  end

  test "multiplication" do
    assert 2 * 3 == 6
  end
end
```

### tagging module
```ex 
defmodule MyApp.ExampleTest do
  use ExUnit.Case, async: true, tags: [api: true]

  test "api call works" do
    assert 200 == 200
  end
end

```

---

