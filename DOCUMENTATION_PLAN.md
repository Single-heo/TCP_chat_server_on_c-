# Documentation plan and review notes

This is a working plan for documenting the TCP chat application. Review the
scope and the code behavior notes before turning this into user documentation.

## Suggested documentation set

1. **README (project overview and quick start)**
   - What the application does and supported platform.
   - Prerequisites, build options, installation choices, and first run.
   - Links to the detailed guides below.
2. **User guide**
   - Starting the client, connecting to a server, registering/logging in,
     sending chat messages, and disconnecting.
   - Explain what the user sees on success and common connection/auth errors.
3. **Configuration and operations guide**
   - INI settings, paths, TLS files, logging, service commands, and how to
     inspect service logs.
   - Explain the installer-created directories and service account.
4. **Protocol and architecture guide**
   - Newline-delimited message framing, auth message format, server event loop,
     client state, broadcast behavior, and disconnect/shutdown flow.
   - Keep this aimed at contributors and readers studying the implementation.
5. **Security notes**
   - TLS behavior and certificate verification, password hashing, credential
     storage, permissions, and current limitations.
6. **Contributor/build guide**
   - Build targets, dependencies, source layout, and where to make common
     changes. Add testing instructions after a test suite exists.

## Suggested order

1. Review and correct the behavior notes below.
2. Align README claims and commands with the implementation.
3. Write the configuration/operations and user guides from verified behavior.
4. Document protocol and architecture for contributors.
5. Add security guidance and link all guides from the README.

## Source-based notes for review

These notes were gathered from the current source and should be confirmed before
being treated as promises to users.

### Behavior reflected in source

- The project builds as C++17 and uses Linux APIs, including `epoll`; CMake has
  independently selectable `BUILD_CLIENT` and `BUILD_SERVER` options.
- The server reads `/etc/tcpserver/Config_file.ini`. The INI loader defines
  settings for listen address/port, connection limits, timeout, logs, database,
  PID file, and TLS certificate/key paths.
- Server and client code both use OpenSSL and TLS 1.2 or newer. The installer
  generates a self-signed certificate when needed. The client can load a CA
  certificate using `CHAT_CA_CERT`; if none is provided, certificate
  verification is disabled and the client prints a warning.
- The server uses non-blocking sockets and an edge-triggered `epoll` loop.
  Client input is accumulated until newline delimiters, then processed as
  complete records.
- Account records are stored in JSON, and password hashing/verification uses
  libsodium's Argon2id password-hash APIs.
- The client asks the user to choose register or login and prompts for
  credentials. The protocol forms are `/register username|password\n` and
  `/login username|password\n`. The interactive prompt is the documented
  workflow; verify any direct command behavior before documenting it.
- Authenticated chat messages are sent over TLS. The server broadcasts chat
  messages to connected clients according to its message handler.
- SIGINT/SIGTERM request shutdown; cleanup is performed in the server event
  loop. The installer targets systemd systems.

### README items to reconcile

- The opening says TLS is planned, but TLS is implemented in both endpoints.
- The client command table presents `/register` and `/login` as user-entered
  commands. Source currently exposes an interactive choice and credential
  prompts; verify whether typed slash commands are supported in the final
  client flow.
- The README says no manual dependency installation is needed for normal
  installation. Clarify supported distributions/package managers and required
  privileges based on `install.sh`.
- The config loader includes several settings whose use is not yet confirmed
  from this review (for example timeout, PID path, and configured database
  path). Document only settings that the running code actually honors.
- The README claims a connection limit and per-IP limit. Verify how these are
  applied and whether configured `max_connections` is used before documenting
  exact limits.
- The README's uninstall description names `uninstall.sh`, while the source
  tree currently lists `unninstall.sh` (three n's). Decide whether to rename it
  or correct the documented command.
- The README describes "secure user authentication" and TLS together. Make
  clear that the default client mode does not verify the server certificate;
  users need to configure a CA certificate for server identity verification.

## Questions to settle during review

- Which Linux distributions and package managers should be officially listed?
- Should the installer remain the primary path, or should manual build/run be
  fully supported for development?
- What certificate distribution procedure should users follow so the client
  can verify the server?
- Which configuration values are operational today versus placeholders or
  planned features?
- Should the project document the current protocol as a private implementation
  detail, or support third-party clients?

## Review checklist

- [ ] README statements and example commands match the current source.
- [ ] Installer behavior and supported platforms are confirmed.
- [ ] Config keys, defaults, and actual effects are verified.
- [ ] TLS certificate setup and verification steps are clear and accurate.
- [ ] Client interaction and supported commands are confirmed end to end.
- [ ] Security statements describe observable behavior and limitations.
- [ ] User-facing setup is separated from contributor/architecture material.
