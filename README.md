# TCP Chat Application

A terminal based, multi-client chat application for Linux. The project contains
a C++17 TCP server and client. Connections use TLS, the server uses a
single-threaded `epoll` event loop, and accounts are stored in a JSON file with
passwords hashed using Argon2id through libsodium.

This is an educational project. See [Current behavior and limitations](#current-behavior-and-limitations)
before deploying it beyond a learning or development environment.

## Features

- IPv4 TCP server with non-blocking sockets and `epoll`
- TLS 1.2 or newer for authentication and chat traffic
- Interactive terminal client with local `/help`, `/clear`, and `/exit`
  commands
- Account registration and login
- Argon2id password hashing using libsodium
- JSON credential persistence
- Chat messages broadcast to other connected clients
- Optional systemd installation using the included scripts

## Requirements

- Linux with systemd for the installer and service
- CMake 3.16 or newer
- C++17 compiler
- OpenSSL development libraries
- libsodium development libraries (server build)
- `pkg-config`

The installer supports apt, dnf, yum, and pacman package managers. It installs
dependencies and requires root access (it invokes `sudo` when available).

## Install

From the repository root, choose which binaries to build and install:

```sh
./install.sh both
./install.sh server
./install.sh client
```

The installer builds a Release configuration and installs binaries under
`/usr/bin/tcpserver/`. For a server install, it also creates the `tcpserver`
system user, installs configuration and database files if they do not already
exist, creates a self-signed TLS certificate if one is not already present,
installs the systemd unit, and enables and starts the service. Existing config,
database, and TLS files are preserved.

The INI configuration is installed for both server and client installs so the
client can read its TLS verification setting.

The installer currently requires systemd, even for a client-only install.

## Run

### Server

After installing the server, check the service:

```sh
systemctl status tcpserver
journalctl -u tcpserver -f
```

To stop or restart it:

```sh
sudo systemctl stop tcpserver
sudo systemctl restart tcpserver
```

The server reads `/etc/tcpserver/Config_file.ini` and listens on the configured
IPv4 address and port. The checked-in configuration uses `192.168.1.2`; edit
`listen_address` to an IPv4 address assigned to the server before starting it.
The server rejects an address that is not assigned to a local interface.

### Client

Run the installed client:

```sh
/usr/bin/tcpserver/client
```

The client prompts for the server's IPv4 address and connects on port `25565`.
It then offers registration or login and prompts for a username and password.
After authentication, type a message and press Enter to send it.

Available local chat commands:

| Command | Action |
| --- | --- |
| `/help` | Show the command list |
| `/clear` | Clear the terminal |
| `/exit` | Disconnect and exit |

The client retries failed connections every five seconds. Use Ctrl+C to stop
retrying.

## TLS certificate verification

The installer generates a self-signed server certificate at
`/etc/tcpserver/tls_files/server.cert` and its private key at
`/etc/tcpserver/tls_files/server.privkey`. The client verifies the certificate
chain against the operating system trust store by default and checks that the
certificate contains the IPv4 address entered in the client. Because the
installer's certificate is self-signed, clients will need to trust it
explicitly. Provide its PEM file through `CHAT_CA_CERT`:

```sh
CHAT_CA_CERT=/path/to/trusted-server-cert.pem /usr/bin/tcpserver/client
```

The generated certificate includes DNS names based on the install host and
`localhost`, plus the IP address `127.0.0.1`. It will only pass the client's IP
identity check when the entered address appears in the certificate's IP
subject alternative names. To connect by a different server IP, issue a
certificate containing that IP, or connect using a client that supports a
matching DNS name. Distributing the trusted PEM file between machines is an
operator responsibility.

For local development only, verification can be explicitly disabled:

Edit `/etc/tcpserver/Config_file.ini` and set:

```ini
[TLS_Files]
VerifyServerCertificate=false
```

This disables both certificate chain and IP identity checks. Do not use this
setting on untrusted networks. Set it back to `true` to restore verification.
The client reads the configuration when it starts.

## Configuration

The server loads `/etc/tcpserver/Config_file.ini`. The current loader reads:

| Section / key | Default | Current effect |
| --- | --- | --- |
| `[NETWORK] listen_address` | `127.0.0.1` in loader | Address to bind. The checked-in sample sets `192.168.1.2`. |
| `[NETWORK] listen_port` | `25565` | TCP port to bind. |
| `[NETWORK] max_connections` | `100` | Present in configuration; current server code does not apply this value as a global client limit. |
| `[NETWORK] connection_timeout` | `150` | Present in configuration; current server code does not enforce an idle timeout. |
| `[LOGS] LogPath` | `/var/log/tcpserver/log.txt` | Log file path. |
| `[LOGS] Run_Without_logging` | `false` | Configures whether file logging is disabled; journald remains available through systemd. |
| `[DATABASE] DatabasePath` | `/var/lib/tcpserver/credentials.json` | Present in configuration; current credential functions use the compiled path `/var/lib/tcpserver/credentials.json`. |
| `[TLS_Files] CertificateFile` | `/etc/tcpserver/tls_files/server.cert` | Server certificate PEM path. |
| `[TLS_Files] PrivateKeyFile` | `/etc/tcpserver/tls_files/server.privkey` | Server private key PEM path. |
| `[TLS_Files] VerifyServerCertificate` | `true` | Client: verify certificate chain and entered IPv4 address. Set `false` only for local development. |

The server also enforces a hard-coded limit of five simultaneous connections
from one IPv4 address. The `PID` settings in the loader/sample are not used by
the current server runtime; systemd tracks the server process.

The checked-in sample uses `Run_Without_file_logging`, while the loader reads
`Run_Without_logging`. To disable file logging, use the key name the loader
reads in `/etc/tcpserver/Config_file.ini`.

## Build from source

Build both programs:

```sh
cmake -S . -B build
cmake --build build
```

Build only the server or client:

```sh
cmake -S . -B build -DBUILD_CLIENT=OFF -DBUILD_SERVER=ON
cmake --build build
```

```sh
cmake -S . -B build -DBUILD_CLIENT=ON -DBUILD_SERVER=OFF
cmake --build build
```

The server requires libsodium and OpenSSL. The client requires OpenSSL. Both
programs read `/etc/tcpserver/Config_file.ini`; the client also prompts for an
IP address and uses port `25565`. A manual build alone does not install that
configuration file. The installer creates the config directory and installs
the INI for client and server installs.

## Uninstall

The uninstall script in the current repository is named `unninstall.sh`:

```sh
sudo ./unninstall.sh
```

This stops and removes the systemd unit and installed binaries while keeping
configuration, credentials, logs, and the `tcpserver` user. To remove those as
well:

```sh
sudo ./unninstall.sh --purge
```

**Warning:** `--purge` permanently deletes the installed configuration,
credential database, and logs.

## Current behavior and limitations

- The server is single-threaded and has no message history, offline delivery,
  private messaging, or chat rooms.
- Broadcasts go to other connected clients; a sender does not receive an echo
  from the server.
- The server accepts IPv4 addresses only.
- The configured global connection limit and idle timeout are not currently
  enforced; the server has a hard-coded per-IP connection limit of five.
- The client verifies the certificate chain and entered server IP by default.
  Set `VerifyServerCertificate=false` in the INI only for local development.
- The installer and service integration target systemd-based Linux systems.
- There is currently no automated test suite in the project.

## Project layout

```text
Client-side/       Terminal client
Server-side/       TCP/TLS server
common/            Configuration, logging, protocol helpers, service unit
DataBase/           Initial credential database file
install.sh          Build and installation script
unninstall.sh       Uninstallation script (filename as currently checked in)
CMakeLists.txt      CMake build configuration
```

## License and author

The project is open source and intended primarily for educational use. The
repository does not currently include a separate license file; check with the
author before relying on permissions for reuse or redistribution.

**Author:** Heitor Zanin Mello
