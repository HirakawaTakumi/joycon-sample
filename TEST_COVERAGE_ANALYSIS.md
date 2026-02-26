# Test Coverage Analysis

## Current State

**Test coverage: 0%** — The repository contains no test files, no test framework configuration, and no CI/CD pipeline.

| Metric               | Value |
|----------------------|-------|
| Source files          | 3     |
| Test files            | 0     |
| Lines of code         | ~134  |
| Test framework        | None  |
| CI/CD                 | None  |
| `requirements.txt`    | None  |

---

## Source File Breakdown

### `joycon_mouse.py` (116 lines) — Main application

Contains 4 async functions and a `main()` entrypoint:

| Function          | Lines | Testable Logic |
|-------------------|-------|----------------|
| `mouse_event()`   | 9–33  | Button-to-action mapping, sensitivity mode clamping (`0–3`) |
| `stick_event()`   | 35–58 | Stick offset calculation, deadzone threshold (150), sensitivity scaling (4 levels) |
| `led_event()`     | 60–74 | Sensitivity mode to LED lamp mapping |
| `accel_event()`   | 76–87 | Accelerometer threshold detection for browser navigation |
| `main()`          | 89–116| Hardware init + event loop (integration-level) |

### `joycon_sensor.py` (14 lines) — Sensor debug utility

All logic at module level. Reads accelerometer data in a loop.

### `check_joyconlist.py` (5 lines) — HID device enumerator

All logic at module level. Lists connected HID devices.

---

## Proposed Test Improvements

### Priority 1: Add a test framework and project configuration

Before any tests can be written, the project needs basic infrastructure:

- Add `requirements.txt` (or `pyproject.toml`) declaring runtime and dev dependencies.
- Add `pytest` as a dev dependency.
- Add a `conftest.py` with common fixtures (e.g., mock JoyCon objects).

### Priority 2: Unit tests for `joycon_mouse.py` core logic

This is the highest-value file to test. Each function has well-defined input/output behavior that can be validated by mocking the hardware and IO libraries.

#### 2a. `mouse_event()` — Button handling

- **Sensitivity clamping**: Verify that `sen_mode` never goes below `0` or above `3` regardless of how many times SR/SL are pressed.
- **Button dispatch**: Verify that each button (`zr`, `r`, `x`, `b`, `sr`, `sl`) triggers the correct action (left click, right click, scroll up, scroll down, sensitivity up, sensitivity down).
- **Mutual exclusion**: Verify that only one action fires per call (the `elif` chain).
- **No-op on no button pressed**: Verify nothing happens when all button values are `0`.

#### 2b. `stick_event()` — Analog stick to mouse movement

- **Deadzone filtering**: Inputs within the 150-unit threshold should produce no mouse movement.
- **Boundary conditions**: Inputs at exactly ±150 from the offset should not trigger movement; inputs at ±151 should.
- **Sensitivity scaling**: Verify that each `sen_mode` (0–3) applies the correct multiplier (0.005, 0.01, 0.015, 0.02).
- **Offset correction**: Verify that raw stick values are correctly adjusted by `StickOffset_X=2070` and `StickOffset_Y=1750`.
- **Direction inversion**: Verify the Y-axis is inverted (negated) as the code intends.
- **Integer truncation**: Verify that the final mouse delta is correctly truncated to int.

#### 2c. `accel_event()` — Accelerometer-based navigation

- **Forward threshold**: Accel Y ≤ -4000 should trigger `browserforward`.
- **Back threshold**: Accel Y ≥ 4000 should trigger `browserback`.
- **Dead band**: Values between -4000 and 4000 (exclusive) should trigger neither.
- **Boundary values**: Test exact values at -4000, 4000, -3999, 3999.

#### 2d. `led_event()` — LED feedback

- **Mode-to-lamp mapping**: `sen_mode` 0→lamp 1, 1→lamp 2, 2→lamp 3, 3→lamp 4.
- **Correct label text**: Verify the `sen_txt` values for each mode.

### Priority 3: Refactoring to improve testability

Several patterns in the current code make testing harder than necessary. These refactorings would enable higher-quality tests:

1. **Extract sensitivity logic into a pure function.** The sensitivity multiplier lookup (`sen_mode → float`) is currently embedded in `stick_event()`. Extracting it (e.g., `get_sensitivity(mode: int) -> float`) makes it trivially testable without mocking.

2. **Extract deadzone check into a pure function.** A function like `apply_deadzone(value: float, threshold: float) -> float` can be unit tested with simple numeric assertions.

3. **Replace global `sen_mode` with a class or passed state.** The global mutable variable makes tests order-dependent and requires manual reset between test cases. Wrapping the state in a class (e.g., `JoyConMouseController`) would enable isolated tests.

4. **Refactor module-level scripts** (`joycon_sensor.py`, `check_joyconlist.py`). Move their logic into functions behind `if __name__ == '__main__'` guards so they can be imported without side effects.

5. **Dependency injection for hardware calls.** Functions currently call `mouse.click()`, `mouse.move()`, `pyautogui.hotkey()`, and `joycon.set_player_lamp_on()` directly. Accepting these as injected callables (or using a wrapper class) would eliminate the need for `unittest.mock.patch` in every test.

### Priority 4: Integration / end-to-end tests

- **`main()` event loop**: Test that a single iteration correctly reads status and dispatches to all four event handlers (with a mocked JoyCon).
- **Full scenario**: Simulate a sequence of controller states (button presses, stick movements, tilts) and verify the resulting series of mouse/keyboard actions.

### Priority 5: CI/CD and quality tooling

- Add a GitHub Actions workflow that runs `pytest` on every push/PR.
- Add a linter (`flake8` or `ruff`) to catch issues like the misspelling `threthold` (should be `threshold`) and `accel_foward` (should be `accel_forward`).
- Add type checking (`mypy`) since the functions already have some type hints.

---

## Suggested Test File Structure

```
joycon-sample/
├── tests/
│   ├── __init__.py
│   ├── conftest.py              # Shared fixtures, mock JoyCon factory
│   ├── test_mouse_event.py      # Button handling tests
│   ├── test_stick_event.py      # Analog stick tests
│   ├── test_accel_event.py      # Accelerometer tests
│   ├── test_led_event.py        # LED mapping tests
│   └── test_main_integration.py # End-to-end event loop test
├── requirements.txt
├── requirements-dev.txt         # pytest, flake8, mypy
└── pyproject.toml               # (optional) modern config
```

---

## Summary of Recommendations

| Priority | Area | Effort | Impact |
|----------|------|--------|--------|
| P1 | Add pytest + requirements.txt | Low | Enables all testing |
| P2a | Unit tests for `mouse_event()` | Low | Catches sensitivity clamping bugs |
| P2b | Unit tests for `stick_event()` | Medium | Catches deadzone / scaling regressions |
| P2c | Unit tests for `accel_event()` | Low | Catches threshold boundary bugs |
| P2d | Unit tests for `led_event()` | Low | Catches mode/lamp mismatches |
| P3 | Refactor globals & extract pure functions | Medium | Makes tests simpler and more reliable |
| P4 | Integration tests for `main()` loop | Medium | Validates end-to-end behavior |
| P5 | CI/CD + linting + type checking | Medium | Prevents regressions automatically |
