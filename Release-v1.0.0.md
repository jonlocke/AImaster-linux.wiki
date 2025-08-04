# Release: v1.0.0 – Initial Linux CLI Release

**Tag:** `v1.0.0`
**Title:** `Initial Linux CLI release with streaming, code saving, and command set`

---

### ✨ Initial Features
- **Ported** Windows Ollama CLI code to Linux using `libserialport` and `libreadline`.
- Added `config.txt` runtime loading for:
  * Serial port and baud rate
  * Ollama API URL
  * Model name
- Added `cmds.txt` runtime loading for command descriptions.

### 🛠 Features
- **Streaming LLM responses**:
  - Implemented streaming output from Ollama using `CURLOPT_WRITEFUNCTION`.
  - Supports both serial output (if available) and console output.
  - Logs responses to `log.txt` when in console mode.
- **Command set**:
  - `ASK <question>` — Sends a one-off prompt to Ollama and streams the response.
  - `READ` — Sends a file’s contents with contextual instructions to Ollama.
  - `RESET` — Clears chat history.
  - `WHO` — Displays current configuration.
  - `HELP` — Lists available commands.
  - `DIAG` — Toggles diagnostic mode for raw JSON chunk output from Ollama.
- **Code extraction**:
  - Saves fenced code blocks (```…```) from LLM responses to timestamped files in `code/` directory.
- **Serial fallback**:
  - If no serial port is detected, operates in console mode automatically.
- **File existence check** for `READ` to prevent invalid file reads.

### 📂 Files Created
- `include/config.h` (initial) — Original config struct and loader (later replaced in v1.1.0).
- `src/config.cpp` — Parsed `config.txt` and `cmds.txt` (later replaced in v1.1.0).
- `src/main.cpp` — Command loop and processing integration.
- `src/ollama_client.cpp` — Ollama API calls and streaming handling.
- `src/serial_handler.cpp` — Serial port initialization and data transmission.
- `Makefile` — Initial build configuration for Linux.
