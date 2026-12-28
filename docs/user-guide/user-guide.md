# User Guide

This guide explains how to connect to the TCP chat application and use its
client to register or log in and send messages. Follow the steps below to
start chatting. Screenshots can be added alongside these instructions later.

### Start the Client and Connect to a Server

Run the client from a terminal. After installing the client, its executable is
located at `/usr/bin/tcpserver/client`; start it with:

```sh
./usr/bin/tcpserver/client
```

The client asks for the server's IPv4 address. Enter the address and press
Enter. The client connects using port `25565`.

### Register or Log In

After connecting, choose `1` to register a new account or `2` to log in with an
existing account. Enter your username and password when prompted. Registration
requires a password of at least six characters; usernames can be up to 50
characters and passwords up to 32 characters.

### Send Chat Messages

Once authenticated, type your message in the terminal and press Enter to send
it.

## Errors

### The Client Cannot Connect

Check that the address is a valid IPv4 address and that the server is running
and reachable on port `25565`. “Connection refused” usually means the server is
not listening at that address and port. A timeout or unreachable-network message
can mean the address is incorrect or a network or firewall is blocking the
connection. The client retries every five seconds; press Ctrl+C to stop it.

### A Secure Connection Cannot Be Established

The client may report a TLS handshake or certificate error if the server
certificate is not trusted, is expired, or does not include the IP address you
entered. If the server uses a self-signed certificate, ask the server operator
for the trusted certificate PEM file and start the client with its path in
`CHAT_CA_CERT`, for example:

```sh
CHAT_CA_CERT=/path/to/trusted-server-cert.pem /usr/bin/tcpserver/client
```

Make sure the address you enter matches an IP address in the certificate.

### Configuration Could Not Be Loaded

If the client says it cannot load `/etc/tcpserver/Config_file.ini`, check that
the client installation includes this file and that it is readable. The client
needs the configuration file before it can connect.

### Registration or Login Fails

Check that the username is not empty, is no longer than 50 characters, and does
not contain `|`. Passwords must be 1–32 characters for login; new account
passwords must be 6–32 characters. For login, check the username and password
and make sure the account already exists. For registration, try a different
username if the name is already in use. If the client reports that it received
no response, check that the server is still running and reachable.

### The Server Disconnects

If “Server disconnected” appears during chat, the connection ended. Check with
the server operator that the service is running, then start the client again
to reconnect.

### An Unknown Command Is Reported

Chat commands are local and begin with `/`. Use `/help` to see the supported
commands. To send a chat message that begins with a slash, note that the client
will treat it as a command.

## Screenshot:
![[Example_screenshot.png|700]]
