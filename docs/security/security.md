# Security Notes

This guide summarizes the protections implemented by the current client,
server, and installer, along with limits that operators should account for.
It describes the repository's current behavior; it is not a security audit.

## TLS and Server Verification

The client and server require TLS 1.2 or newer. The client verifies the
certificate chain and the IP address entered at startup when
`VerifyServerCertificate=true` in `/etc/tcpserver/Config_file.ini`. It uses
system trusted certificates by default. To trust a server certificate that
is not in the system store, set `CHAT_CA_CERT` to a PEM certificate file when
launching the client. The certificate must contain the server IP in its IP
subject alternative names.

The installer creates a self-signed RSA certificate when its TLS files do not
already exist. Its subject alternative names include the install host name,
`localhost`, and `127.0.0.1`; other server IPs require a certificate issued
with the correct IP address. Distribute the public certificate through a
trusted channel. Never distribute the private key. Setting
`VerifyServerCertificate=false` disables both chain and IP identity checks and
leaves the client unable to confirm which server it reached.

The server does not request client certificates. Authentication uses the
application's username and password exchange inside the TLS connection.

## Passwords and Credential Storage

The server hashes registration passwords with libsodium's Argon2id password
hash API and verifies logins against the stored hash. The JSON database at
`/var/lib/tcpserver/credentials.json` stores usernames, password hashes, the
registration IP, and account creation timestamps; it does not store the
plaintext password. The configured `DatabasePath` key is currently not used
by the credential code, which uses the path above.

The client currently requires registration passwords to be 6–32 characters
and usernames to be 1–50 characters. It does not enforce a password complexity
rule. Authentication throttling or account lockout is not implemented by the
server; the client's three attempts apply only to local input validation.
The server does prevent a username from being logged in from two active
connections at once and limits each source IP to five simultaneous
connections.

## File and Service Permissions

The installer runs the service as the unprivileged `tcpserver` account and
configures systemd filesystem restrictions. It assigns the credential and log
directories to that account with mode `750`; the initial credential file and
log file use mode `640`. The TLS directory is `root:tcpserver` with mode
`750`, the private key is `tcpserver:tcpserver` with mode `600`, and the
certificate is mode `640`. The installed config is root-owned and mode `644`;
the service can read it but cannot edit it. Keep these restrictions intact
when changing paths or replacing files.

## Current Limitations

- A self-signed certificate is only trustworthy to a client after the client
  is given that certificate through a trusted channel. The generated
  certificate does not automatically cover a server's non-loopback IP.
- Disabling certificate verification permits server impersonation and should
  be limited to isolated local development.
- There is no server-side login rate limit, lockout, or password complexity
  policy. Use unique passwords and restrict network access to the service.
- The server stores credential records in a local JSON file. Protect backups
  and the host filesystem as carefully as the live database.
- The configured global connection limit and idle timeout are not enforced;
  `max_connections` and `connection_timeout` are currently read but do not
  control those behaviors.
