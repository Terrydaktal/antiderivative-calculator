# antiderivative-calculator

An antiderivative and differentiation calculator with a LaTeX-rendered graphical interface, developed in 2016. The GUI is built using the Kivy language (`calculator.kv`), while symbolic computation, expression preprocessing, plotting, and LaTeX image rendering are implemented in Python (`main.py`, `sympy_abs_sign_addon.py`, `decorator.py`). This tool requires a TeXLive installation to render LaTeX output.

![Screenshot](ex.png)

## Features

- **Symbolic & Definite Integration**: Computes indefinite antiderivatives (appending `+ C`) and definite integrals with lower/upper limits (including `oo` / `-oo`), displaying both the exact symbolic form and a numeric evaluation (`.evalf()`) when applicable.
- **Symbolic Differentiation**: Computes symbolic derivatives with respect to a configurable variable (default `x`).
- **LaTeX-Rendered Display**: Renders input expressions, results, and error messages as high-contrast LaTeX images inside horizontally scrollable Kivy views.
- **Expression Plotting**: Opens a `Plot` popup graphing the most recently computed expression over a configurable symmetric axis range (default `[-20, 20]`).
- **Calculation History**: Persists past calculations in plain-text files (`save.txt` and `raw.txt`), lets you browse history in pages of 3, and supports one-click recomputation.
- **Bilingual UI**: Runtime language toggle between English and German (`Settings` screen).
- **`Abs` / `sign` Preprocessing**: Rewrites `Abs(...)` and `sign(...)` expressions into SymPy `Piecewise` forms so they can be integrated or differentiated symbolically.

## Project Structure

```text
antiderivative-calculator/
├── README.md
├── calculator.kv
├── decorator.py
├── ex.png
├── main.py
└── sympy_abs_sign_addon.py
```

At runtime, the application also creates/updates the following files in the current working directory:
- `save.txt` — newline-delimited history of rendered LaTeX input expressions.
- `raw.txt` — newline-delimited history of raw expressions and limits (`<expr>¦<lower>¦¦<upper>;`).
- `<6-random-letters>.png` — temporary rendered LaTeX equation and plot images (cleaned up periodically by `clear()`).

## Scripts / Modules / Components

### `main.py`
The application entry point and core engine, combining SymPy computation, Matplotlib/LaTeX rendering, Seaborn plotting, plain-text history storage, and the Kivy application classes.

- **Inputs**:
  - User input from the Kivy GUI (`MainScreen` expression box `entry`, upper/lower limit inputs `ulim`/`llim`, `SettingsScreen` controls, and `HistScreen` navigation/recompute buttons).
  - Previously saved history from `save.txt` and `raw.txt` in the working directory.
- **Outputs**:
  - Temporary `.png` images of rendered LaTeX input/output expressions and function plots displayed inside the Kivy UI.
  - Appended history entries written to `save.txt` and `raw.txt`.
  - Diagnostic messages printed to `stdout`.
- **Key Functions & Classes**:
  - `parse(i)` — normalizes inverse trig aliases (`arcsin`, `arccos`, `arctan`, `arccot`, `arcsec`, `arccsc` → `asin`, `acos`, `atan`, `acot`, `asec`, `acsc`) and `e^` → `E^`, then parses with `sympy.parsing.sympy_parser.parse_expr` (`standard_transformations`, `convert_xor`, and `implicit_multiplication_application`).
  - `formatinp(calculation, mode, ul, ll)` — wrapped with `@timeout(tt)`; preprocesses via `sympy_abs_sign_addon.adjust()`, validates integral limits (`limiterror`, `onelimit`), executes `sympy.integrate` or `sympy.diff`, and delegates LaTeX formatting to `integration()` or `differentiation()`.
  - `render(expr, path, err)` — renders a LaTeX math string to a `.png` image via Matplotlib (`fontsize=50`, white text, cropped to the text bounding box). Enables `rcParams['text.usetex']` with `\usepackage{amsmath}` when `'begin' in expr or err` (otherwise sets `\usepackage{unicode-math}`). Raises `Exception('oversized')` if the rendered width exceeds `8000` px, then calls `clear()`.
  - `plot()` — loads the latest expression from `raw.txt`, samples points across `[-axesscope, axesscope]` with step `0.1` via `xfrange()` and `trymap()`, saves an 8×8-inch Matplotlib/Seaborn plot (or an unplottable notice) to a random `.png`, and returns its path.
  - `commit(expr, rawexpr)` / `access(x, file)` — appends to and reads reverse-indexed entries from `save.txt` and `raw.txt`.
  - `clear()` — removes `.png` files in the current working directory whose `st_ctime` is older than 20 seconds.
  - Kivy UI classes: `CalculatorApp`, `Manager(ScreenManager)`, `MainScreen`, `HistScreen`, `SettingsScreen`, `GraphPopupClass`, `ClearPopupClass`, `DeactivatableButton`, and `CustButton`.

### `calculator.kv`
Kivy language (`.kv`) layout definition automatically loaded by `CalculatorApp`.

- **Inputs**: Bound to `CalculatorApp` and the screen/popup classes in `main.py`; uses `kivy.clock.Clock` for post-render image sizing (`Clock.schedule_once(root.remaster, 0.1)`).
- **Outputs**: Defines the widget hierarchy, transitions, button bindings, and popups for the entire desktop UI:
  - `MainScreen` (`mainscr`): upper/lower limit fields (`ulim`, `llim`), main expression input (`entry`), `Differentiate` and `Integrate` buttons, two `ScrollView` panes (`inpexpr`, `outpexpr`), and bottom navigation (`History`, `Clear`, `Graph`, `Settings`).
  - `HistScreen` (`histscr`): `go back`, `load more`, `load previous`, and `most recent` pagination buttons plus 3 scrollable history slots (`one`, `two`, `three`), each paired with a `recompute` button.
  - `SettingsScreen` (`settingscr`): configuration inputs for timeout (default `15`), axes extent (default `20`), global variable of integration/differentiation (default `x`), `Clear history` trigger, and `English` / `German` language toggles.
  - `ClearPopupClass` & `GraphPopupClass`: modal confirmation dialog for clearing history and modal plot viewer (`525×600`).

### `decorator.py`
Provides a reusable thread-based timeout decorator used to guard symbolic calculations in `main.py`.

- **Inputs**: `timeout: int` (seconds) passed to `@timeout(timeout)`, wrapping any callable and its `*args, **kwargs`.
- **Outputs**: Returns the wrapped function's return value if it completes before the timeout; otherwise raises an `Exception` (`function [<name>] timeout [<seconds> seconds] exceeded!`) or re-raises any `BaseException` raised inside the worker thread.
- **Implementation**: Executes the wrapped callable in a daemon `threading.Thread` and waits with `thread.join(timeout)`.

### `sympy_abs_sign_addon.py`
Preprocessing helper module imported by `main.py` to rewrite `sign(...)` and `Abs(...)` calls into explicit SymPy `Piecewise` expressions before symbolic integration or differentiation.

- **Inputs**: `adjust(xl, wrt, ref_calculation, mode)` receives the SymPy variable symbol (`xl`), differential string (`wrt`, e.g. `'dx'`), raw expression string (`ref_calculation`), and mode (`'itgr'` or `'diffr'`).
- **Outputs**: Returns a modified expression string where:
  - `sign(...)` is replaced with a `Piecewise` definition (2-branch for even powers/roots, 3-branch otherwise) during integration, or `'0'` during differentiation, preserving a leading `-` when `sign(-...)` is detected.
  - `Abs(...)` is replaced with `coeff*xl**ind` for even powers/roots, or `Piecewise((coeff*xl**ind, xl >= 0), (-coeff*xl**ind, True))` otherwise.
- **Helper**: `indfind(ref_calculation, pos, off, wrt)` scans inside `sign(...)` / `Abs(...)` for `<var>^<n>` and returns the integer exponent (defaulting to `1`).

### `ex.png`
Composite screenshot showing two example sessions of the calculator:
1. Definite integration of `e^(-x^4)` from `-oo` to `oo`, displaying both `\Gamma(1/4)/2` and `1.81280495411095`.
2. Differentiation of `arcsin(arccos(erf(x)/x))` with respect to `x`.

## Application Flow & Execution Order

The application is launched via a single entry point (`main.py`), which automatically loads `calculator.kv`. Each calculation follows this internal pipeline:

```text
User Input (calculator.kv: entry, llim, ulim)
   │
   ▼
MainScreen.calculate() [main.py]
   │
   ├─► formatinp() [@timeout(tt) from decorator.py]
   │      ├─► adjust() [sympy_abs_sign_addon.py]   (rewrites Abs / sign)
   │      ├─► parse()  [main.py]                   (normalizes trig/e^, parses via SymPy)
   │      ├─► sympy.integrate() / sympy.diff()     (symbolic evaluation)
   │      └─► integration() / differentiation()    (formats LaTeX input & output)
   │
   ├─► render() [main.py]                          (Matplotlib + TeXLive → .png)
   ├─► commit() [main.py]                          (appends to save.txt & raw.txt)
   ├─► MainScreen.displ()                          (renders result or error → .png)
   └─► MainScreen.remaster()                       (scales via Pillow & reveals images)
```

Optional actions after a calculation:
- **Graph**: `MainScreen.graphpopupopen()` → `GraphPopupClass.getsource()` → `plot()` reads the newest line of `raw.txt`, evaluates points across `[-axesscope, axesscope]`, and saves a Matplotlib/Seaborn plot image.
- **History**: `HistScreen.retrieval(n)` renders entries from `save.txt` in pages of 3; `HistScreen.recompute(n)` reads the matching entries from `raw.txt` and `save.txt` and replays `calculate()` → `displ()` → `remaster()`.

## Prerequisites / Dependencies

- **Python 3** (uses Python 3 function annotations; originally developed in 2016)
- **TeXLive** (required for Matplotlib `usetex` rendering with `amsmath` and `unicode-math`, plus `dvipng` / Ghostscript as required by Matplotlib's TeX backend)
- **Python packages**:
  - `kivy >= 1.9.1` (`kivy.require('1.9.1')`)
  - `sympy`
  - `matplotlib` (see compatibility note below regarding `text.latex.unicode`)
  - `seaborn`
  - `Pillow` (`PIL.Image`)

## Usage

Run the application from a clean working directory (or after reviewing the caveats below):

```bash
python main.py
```

### Supported Expression Input

- Standard algebraic expressions with `^` for exponentiation and implicit multiplication (e.g., `2x^3`, `e^(-x^4)`).
- Inverse trig aliases: `arcsin`, `arccos`, `arctan`, `arccot`, `arcsec`, `arccsc`, as well as SymPy functions such as `erf(x)`, `Abs(...)`, and `sign(...)`.
- **Definite integrals**: Enter the upper limit in the top-left box (`ulim`) and the lower limit in the bottom-left box (`llim`), then click **Integrate**. Both limits must be supplied together (symbolic limits such as `oo` and `-oo` are supported). Leaving both blank computes an indefinite antiderivative.
- **Differentiation**: Leave both limit boxes empty and click **Differentiate** (providing limits while differentiating displays an error).
- **Settings**: Press `Enter` inside a `Settings` text field to submit changes (`on_text_validate`). Switch UI text between English and German with the **English** / **German** buttons.

## Notes & Caveats

Because this repository preserves a 2016 codebase as-is, keep the following code-level caveats in mind before running it on modern systems:

1. **Syntax & indentation issues in `main.py`**:
   - Line 56 contains a truncated string literal: `fig.set_facecolor('` (missing the closing hex color and parenthesis, e.g., `fig.set_facecolor('#000000')`, likely stripped when `#` comments were removed).
   - Line 303 has a 15-space `else:` instead of 16 spaces, causing an `IndentationError` under Python 3.
   Both lines must be repaired before `main.py` can execute.
2. **Legacy Matplotlib / Seaborn compatibility**:
   - `main.py` sets `rcParams['text.latex.unicode']`, which was deprecated and removed in Matplotlib 3.x. Running on modern Matplotlib requires removing or guarding that key (and checking `seaborn.set()` / `despine()` behavior).
3. **Working-directory `.png` cleanup (`clear()`)**:
   - `clear()` deletes **every** `.png` file in the current working directory whose `st_ctime` is older than 20 seconds (`f.endswith('.png')`). Running `main.py` directly inside the repository root will delete `ex.png` after the first render; run it from a separate working directory or guard `ex.png`.
4. **Known 2016 behavioral quirks**:
   - `@timeout(tt)` in `main.py` binds `tt = 15` at module import time, so changing the timeout in `Settings` does not update the active decorator timeout. Additionally, `SettingsScreen.tt()` and `SettingsScreen.axesscope()` receive string values from `TextInput.text` and evaluate `inp > 0` / `abs(inp)` before casting to `int`, which silently fails inside `try/except`.
   - Clicking **Differentiate** or **Integrate** with an empty expression reaches `try: int(j)` (`main.py:310`), where `j` is undefined (raising `NameError` rather than `TypeError`).
   - `trymap()` and `formatinp()` call Python's `eval()` on expression/variable strings; only enter trusted mathematical expressions.
