# Configuration and Operations

This guide covers the installed server's INI file, TLS files, log locations,
and systemd service. The installer places the server configuration at
`/etc/tcpserver/Config_file.ini` and installs the service as `tcpserver`.

## Configure the Server

Edit the INI file as an administrator:

```sh
sudoedit /etc/tcpserver/Config_file.ini
```

Set `listen_address` to an IPv4 address assigned to the server. The server
checks that this address belongs to a local interface before it starts. Set
`listen_port` to the port clients should use; the client currently connects on
port `25565`, so keep that value unless the client is changed too. After
editing settings, restart the service as described below.

## INI Settings

| Section and key | What it controls | Current behavior |
| --- | --- | --- |
| `[NETWORK] listen_address` | IPv4 interface to bind | Used by the server; must be assigned to a local interface. |
| `[NETWORK] listen_port` | Server TCP port | Used by the server. The client currently uses `25565`. |
| `[NETWORK] max_connections` | Intended connection limit | Read from the file, but the current listener uses a fixed backlog of 100; this setting does not change that value. |
| `[NETWORK] connection_timeout` | Intended idle timeout in seconds | Read from the file, but no idle timeout is currently enforced. |
| `[TLS_Files] CertificateFile` | Server certificate PEM path | Required by the server. The checked-in sample is blank; set it to the certificate path. |
| `[TLS_Files] PrivateKeyFile` | Server private key PEM path | Required by the server. The checked-in sample is blank; set it to the key path. |
| `[TLS_Files] VerifyServerCertificate` | Client certificate and IP verification | Used by the client. Keep `true`; the client can trust a PEM file through `CHAT_CA_CERT`. |
| `[LOGS] LogPath` | File log path | Used by the server when file logging is enabled. |
| `[LOGS] Run_Without_logging` | Disable file logging | When `true`, logs still go to the systemd journal. The exact key spelling matters. |
| `[DATABASE] DatabasePath` | Intended credential database path | Read from the file, but the current credential code uses `/var/lib/tcpserver/credentials.json`. |

The checked-in sample uses `Run_Without_file_logging`, which the loader does
not read. To disable file logging, use `Run_Without_logging`. PID entries in
the sample are not used by the server; systemd tracks the process.

## Paths and TLS Files

The installer uses these paths:

| Path | Purpose |
| --- | --- |
| `/etc/tcpserver/Config_file.ini` | Server and client configuration. |
| `/etc/tcpserver/tls_files/server.cert` | Installer-generated server certificate. |
| `/etc/tcpserver/tls_files/server.privkey` | Installer-generated server private key. |
| `/var/lib/tcpserver/credentials.json` | Credential database used by the server. |
| `/var/log/tcpserver/log.txt` | File log when enabled. |
| `/usr/bin/tcpserver/server` | Installed server executable. |

The installer creates a self-signed certificate if certificate files do not
already exist, but the server still needs `CertificateFile` and
`PrivateKeyFile` set to their paths in the INI. The certificate must match the
IP clients enter. For clients that verify the certificate, provide its trusted
PEM file with `CHAT_CA_CERT=/path/to/server.cert` when launching the client.
Keep the private key readable by the `tcpserver` service account and do not
share it with clients.

## Start and Verify the Service

The installer enables and starts the service. Check its state with:

```sh
systemctl status tcpserver
```

Useful service commands:

```sh
sudo systemctl start tcpserver
sudo systemctl stop tcpserver
sudo systemctl restart tcpserver
sudo systemctl enable tcpserver
sudo systemctl disable tcpserver
```

After a configuration change, run `sudo systemctl restart tcpserver`, then
check `systemctl status tcpserver` for `active (running)`. If it does not
start, inspect the journal for the startup error.

## Inspect Logs

The service writes to journald, including when file logging is disabled. Follow
new service messages with:

```sh
journalctl -u tcpserver -f
```

Show recent entries without following:

```sh
journalctl -u tcpserver -n 50 --no-pager
```

When file logging is enabled and `LogPath` is set to its default, inspect or
follow `/var/log/tcpserver/log.txt`:

```sh
sudo tail -n 50 /var/log/tcpserver/log.txt
sudo tail -f /var/log/tcpserver/log.txt
```
