# Minitalk

**Text communication between two processes using UNIX signals.**

A 42 curriculum project written in C. The server prints its process ID and waits for signals; the client encodes each character into eight bits and sends them with `SIGUSR1` and `SIGUSR2`.

## How it works

```text
Client → character → 8 signals → Server → reconstructed character → terminal
```

- `SIGUSR1` represents a set bit; `SIGUSR2` represents an unset bit.
- Bits are sent from least significant to most significant.
- The server uses `sigaction` with `SA_SIGINFO` to identify the sender.
- The client uses a fixed delay between signals.
- The bundled `ft_printf` implementation prints status and error messages.

## Build

Use Linux or macOS with a C compiler. Native Windows does not provide these UNIX signal APIs; use a Linux environment such as WSL.

```bash
git clone https://github.com/HamzaDazIA/minitalk.git
cd minitalk
```

**Current Makefile limitation:** the pattern rule depends on `minitalk.h`, which is absent from the repository. The actual headers are `client.h` and `server.h`. Until the rule is corrected, compile directly:

```bash
cc -g client.c ft_printf/*.c -o client
cc -g server.c ft_printf/*.c -o server
```

## Run

In the first terminal:

```bash
./server
```

The server prints a line such as `Server PID: 12345`.

In a second terminal, replace `12345` with the displayed PID:

```bash
./client 12345 "Hello from Minitalk!"
```

The message appears in the server terminal. The client takes exactly two arguments: the server PID and a nonempty message. Stop the server with `Ctrl+C`.

The server prints received characters without adding a newline. For a message with a trailing newline in Bash:

```bash
./client 12345 $'Hello from Minitalk!\n'
```

## Scope and limitations

- Send messages from one client at a time. The server resets its partial character when the sender PID changes.
- Transmission uses timing delays rather than acknowledgements; delivery is not guaranteed under heavy load.
- The client sends the message bytes without a terminating NUL byte.
- Empty and whitespace-only messages are rejected.

## Repository layout

| Path | Purpose |
| --- | --- |
| [client.c](client.c) / [client.h](client.h) | Argument validation and bit transmission |
| [server.c](server.c) / [server.h](server.h) | Signal handling and byte reconstruction |
| [ft_printf/](ft_printf/) | Formatted output helpers |
| [Makefile](Makefile) | Build and cleanup targets; see the build note above |

## Learning focus

Inter-process communication, process IDs, bitwise operations, signal handling, and the constraints of asynchronous communication.
