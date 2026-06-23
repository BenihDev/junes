## 2025-02-26 - Lazy Importing Heavy Modules in CLI
**Learning:** Initializing heavy network libraries like `requests` at the module level severely impacts CLI startup time, even for commands that don't make network requests (like `--help`).
**Action:** Use lazy importing (importing inside the functions that actually need the library) to defer the cost until the library is actually used, dramatically speeding up general CLI responsiveness.

## 2025-02-27 - Lazy Importing Format Modules in CLI
**Learning:** Initializing heavy formatting libraries like `tabulate` at the module level heavily impacts CLI startup time, saving over 100ms when used lazily.
**Action:** Use lazy importing (importing inside the functions that actually need the library) to defer the cost until the library is actually used, further speeding up CLI responsiveness for default formats.

## 2025-03-01 - Lazy Importing Configuration Modules in CLI
**Learning:** Initializing configuration modules like `tomllib` and `tomli_w` at the module level impacts CLI startup time since they are heavily loaded, especially when the CLI only needs simple command help functionality.
**Action:** Use lazy importing by importing inside the `init_config` and `load_config` methods inside the `ConfigManager` class that actually require them. This speeds up general CLI responsiveness.

## 2025-03-17 - Lazy Importing ConfigManager in CLI
**Learning:** Initializing configuration modules like `junes.config` that load heavy modules (`tomllib` / `pathlib`) at the top-level affects CLI startup time significantly.
**Action:** Delay the import of configuration managers to when they are needed by the CLI instead of eagerly loading them for all commands.
