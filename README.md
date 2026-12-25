# ft_irc

`ft_irc` is a learning project for the 42 school curriculum. It implements a small Internet Relay Chat (IRC) server in C++98 that accepts multiple clients, processes IRC commands, and supports channels and channel operators.

The server was developed at **Ecole 42 Heilbronn**.

## Features

- IPv6 TCP listening socket
- Non-blocking I/O handled with `poll()`
- Multiple simultaneous client connections
- IRC-style registration with `PASS`, `NICK`, and `USER`
- Direct and channel messages
- Channel creation, joining, leaving, invitations, topics, kicking, and operator management
- Partial `MODE` support:
  - `i` - invite-only channel
  - `t` - only channel operators may change the topic
  - `k` - channel password/key
  - `l` - maximum number of users
  - `o` - grant or remove channel operator status
- `PING`/`PONG` keepalive handling
- Numeric IRC replies for common successes and errors
- CRLF-aware command parsing

## Supported commands

| Command | Purpose |
| --- | --- |
| `CAP` | Minimal capability negotiation support |
| `PASS` | Authenticate with the server password |
| `NICK` | Set or change the nickname |
| `USER` | Set the username and real name |
| `PING` | Test the connection |
| `PONG` | Respond to a server keepalive |
| `JOIN` | Join one or more channels |
| `PART` | Leave one or more channels |
| `KICK` | Remove a user from a channel |
| `INVITE` | Invite a user to a channel |
| `TOPIC` | Read or change a channel topic |
| `MODE` | Read or change channel modes |
| `PRIVMSG` | Send a private or channel message |
| `NOTICE` | Send a notification |
| `QUIT` | Disconnect from the server |

## Requirements

- A POSIX environment such as Linux or macOS
- `c++` with C++98 support
- `make`

The implementation uses Unix socket and system APIs including `socket`, `bind`, `listen`, `accept`, `recv`, `send`, `fcntl`, `close`, and `poll`. It is intended for Unix-like systems.

## Build

From the project root:

```bash
make
```

This creates the `ircserv` executable and object files in `obj/`.

Useful build targets:

| Command | Description |
| --- | --- |
| `make` or `make all` | Build `ircserv` |
| `make run` | Build and start the server on port `12345` with password `password` |
| `make clean` | Remove object files |
| `make fclean` | Remove object files and the executable |
| `make re` | Rebuild the project from scratch |

## Run

The server requires a port and a password:

```bash
./ircserv <port> <password>
```

Example:

```bash
./ircserv 12345 password
```

The password must be at least six characters and cannot contain whitespace. The port must be between `1024` and `65353`, inclusive.

To stop the server, press `Ctrl+C`.

## Connect to the server

You can connect with an IRC client such as Irssi or use `telnet` for a simple interactive test.

On Ubuntu or Debian with WSL, install Irssi with:

```bash
sudo apt-get install irssi
```

Start Irssi and connect to the server:

```text
irssi
/connect localhost 4242 password
```

The password in this example must match the password passed to `ircserv`.

For a minimal terminal-only test with `telnet`:

```bash
telnet localhost 12345
```

After connecting, register with the server password, nickname, and username:

```irc
PASS password
NICK alice
USER alice 0 * :Alice Example
```

Registration requires all of the following:

1. A valid password with `PASS`
2. A valid nickname with `NICK`
3. A username and real name with `USER`

Nicknames must contain at least three characters and no more than 18 characters. Channel names must begin with `#` and must not contain spaces, commas, colons, or bell characters.

## Example session

Join a channel and send a message:

```irc
JOIN #test
TOPIC #test :A test channel
PRIVMSG #test :Hello from the channel
PART #test :Leaving
QUIT :Goodbye
```

Channel operator example:

```irc
MODE #test +i
MODE #test +t
MODE #test +k secret123
MODE #test +l 10
MODE #test +o bob
MODE #test
```

To test with two users, open two clients and connect both to the same server:

```text
Client 1: PASS password -> NICK alice -> USER alice 0 * :Alice -> JOIN #test
Client 2: PASS password -> NICK bob   -> USER bob 0 * :Bob     -> JOIN #test
```

Then try:

```irc
PRIVMSG bob :Private message
PRIVMSG #test :Message to every user in the channel
INVITE bob #test
KICK #test bob :Reason
```

## Channel modes

| Mode | Argument | Description |
| --- | --- | --- |
| `+i` / `-i` | None | Enable or disable invite-only access |
| `+t` / `-t` | None | Restrict topic changes to channel operators |
| `+k <key>` / `-k` | Key | Require or remove a channel key |
| `+l <limit>` / `-l` | Number | Set or remove a channel user limit |
| `+o <nick>` / `-o <nick>` | Nickname | Grant or remove channel operator status |

Channel modes can only be changed by an existing channel operator. The user who creates a channel becomes its first operator.

## Project structure

```text
.
├── main.cpp                 # Program entry point and argument validation
├── server/                  # Socket setup, poll loop, client I/O, server state
├── user/                    # Connected-user state and input buffering
├── channel/                 # Channel members, operators, modes, and broadcasts
├── lexer/                   # IRC command lexer
├── token/                   # Lexical token types
├── command/                 # Parsed command representation
├── commandHandler/          # Command dispatch and IRC command implementations
├── utils/                   # Input validation and utility functions
└── Makefile
```

### Processing flow

1. `main.cpp` validates the port and password, then creates a `Server`.
2. `Server::init()` creates an IPv6 socket, binds it to the requested port, and adds it to the `poll()` list.
3. New connections are accepted and stored as `User` objects.
4. Received bytes are appended to each user's buffer.
5. Complete CRLF-delimited commands are extracted.
6. `Lexer` splits each command into a `Command` object.
7. `CommandHandler` dispatches the command to its implementation.
8. Responses and broadcasts are sent through the server socket API.

## Implementation notes

- The server is compiled with `-std=c++98`.
- The project does not add third-party IRC libraries.
- Socket descriptors and client state are managed inside `Server`.
- Channel and user relationships are maintained as sets of pointers.
- Numeric replies follow IRC-style response formats where applicable.
- This project is intended as a 42 learning implementation and may not implement every RFC 1459/RFC 2812 behavior or modern IRC extension.
