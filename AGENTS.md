# Repository Guidelines

## Project Structure & Module Organization

`Client-side/` contains the terminal client, and `Server-side/` contains the TCP/TLS server. Shared logging, configuration, input helpers, and vendored dependencies live under `common/`; the starter credential JSON is in `DataBase/`. `CMakeLists.txt` defines the C++17 targets. `install.sh` installs binaries and configures the systemd service; `unninstall.sh` removes the installation. There is no separate test directory or automated test suite.

## Build, Test, and Development Commands

- `cmake -S . -B build` configures both programs in `build/`.
- `cmake --build build` compiles the client and server.
- `cmake -S . -B build -DBUILD_CLIENT=OFF -DBUILD_SERVER=ON` configures a server-only build; reverse the options for client-only.
- `./install.sh both` installs both programs and the server service. This requires root or `sudo`, supported Linux packages, and systemd; use `client` or `server` to select one target.

The client needs OpenSSL development files. The server also needs libsodium and `pkg-config`. For local development, build with CMake rather than running the privileged installer.

## Coding Style & Naming Conventions

Use C++17 and the existing compiler warnings (`-Wall -Wextra -Wpedantic`). Match nearby code: four-space indentation, braces on their own lines for functions and control blocks, and descriptive names. Existing filenames use mixed conventions (for example, `Client-main.cpp` and `server_header_definition.cpp`), so keep established names within each area instead of renaming unrelated files. Keep changes focused and avoid editing vendored code in `common/nlohmann/` or `common/simpleini/` unless the dependency itself is the subject of the change.

## Testing Guidelines

No automated test framework or coverage requirement is configured. For C++ changes, configure and build with CMake, then exercise the affected client or server behavior locally when practical. Do not claim automated test coverage unless a test suite is added and run.

## Commit & Pull Request Guidelines

Recent commits use short, direct descriptions, often imperative (for example, “Updating the tls config”); no strict prefix convention is established. Use a concise subject describing the change. Pull requests should explain the user-visible or operational effect, list build or manual checks performed, and call out configuration or installation changes. Include terminal output or screenshots only when they clarify a UI or runtime change.

## Security & Configuration

Do not commit private TLS keys, real credentials, or user-specific configuration. Preserve certificate verification by default; disabling it is intended only for local development. Changes to installed paths or systemd behavior should be reflected in the installer and README.
