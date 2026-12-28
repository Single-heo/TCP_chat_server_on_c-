# Protocol and Architecture

This guide describes the current implementation for contributors and readers
studying the code. The client and server exchange application messages over a
TLS connection (TLS 1.2 or newer); the protocol is a small newline-delimited
text protocol, not a separately versioned public API.

## Message Framing

TCP and TLS deliver a byte stream, so one read is not guaranteed to contain
exactly one application message. The server appends decrypted bytes to a
per-client `read_buffer`, then extracts each complete record ending in `\n`.
Partial records stay buffered for a later read, and multiple complete records
in one buffer are processed in sequence. The client uses the same newline
boundary when displaying server messages. A chat message is sent with a
trailing newline; the server trims the record before processing it.

## Authentication Messages

The interactive client asks the user to register or log in, then sends one of
these records over TLS:

```text
/register <username>|<password>\n
/login <username>|<password>\n
```

The first `|` separates username from password. The server recognizes the
prefix, trims both values, and returns a newline-terminated success or error
message. Registration stores an Argon2id password hash in the JSON credential
database; login verifies the supplied password against that hash. Usernames
must be unique in the database, and an account already online cannot log in a
second time.

After successful authentication, the server associates the username with the
client socket. Other non-authentication records from that socket are treated
as chat messages. The server does not require the client to re-send its
username with each message.

## Server Event Loop and Client State

The server is single-threaded. It creates a non-blocking IPv4 listener, adds
the listener to `epoll` with edge-triggered input events, and accepts pending
connections until the accept queue is empty. Client sockets are tracked by
file descriptor in a map. Each entry holds its TLS object, peer IP and port,
handshake state, authenticated username, and partial-message buffer. The
server limits each source IP to five simultaneous connections.

The event loop waits in `epoll_wait`, handles new connections, advances TLS
handshakes when OpenSSL needs readable or writable events, and reads client
data. Complete records are dispatched to authentication or chat handling.
The client has its own username and input buffer; its `select` loop watches
terminal input and the TLS socket so messages from peers can be shown while
the user types.

## Broadcast Behavior

An authenticated chat record is prefixed with the sender's username and
broadcast to every other active client socket. The sender does not receive an
echo. If a broadcast write to a peer fails fatally, the server removes that
peer after finishing the current broadcast iteration.

## Disconnect and Shutdown

The client handles `/exit` locally, restores terminal settings, and closes its
socket. When a peer closes or a TLS read fails, the server removes the socket
from `epoll`, closes it, frees its TLS state, and releases its online username.

SIGINT and SIGTERM only set the server's atomic shutdown flag in the signal
handler. The event loop notices the flag (its wait is capped at one second),
then closes active client connections and logs that it exited. This keeps
socket and container cleanup in normal execution context rather than inside
the signal handler.
