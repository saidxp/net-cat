# Net-Cat

Net-Cat is a Go TCP chat server with two rooms. Clients connect from a terminal with Netcat (`nc`); no custom client is needed.

## Run locally

Use Go 1.23.2 or newer and a Netcat client. From the repository root:

```sh
cd main
go run .
```

The server listens on TCP port `8989` by default. To use another port, run `go run . 9000` instead. Start it in `main/` so it can read the [welcome banner](main/file.txt) from its working directory.

In a separate terminal, connect to the same port:

```sh
nc 127.0.0.1 8989
```

At the prompts, enter a name using only `A–Z` or `a–z`, then choose room `1` or `2`. Open a second terminal and join the same room with a different name. Type a message and press Enter: the other client sees a line such as `[2025-01-20 14:05:08][Alice]:Hello`. Only clients in that room receive the message. Press Ctrl+C in a client to leave; the room is notified when someone joins or leaves.

## How it works

- The [listener](main/main.go) starts a goroutine per admitted connection. A buffered channel with ten slots limits active handlers across both rooms. When all slots are taken, the next accepted client is told to wait until a slot opens.
- Each [connection handler](ProcessFunction/HandleConnection.go) sends the room, sender, and message text over a shared Go channel. A single [dispatcher](ProcessFunction/Serveclient.go) timestamps the message, writes it to the room transcript, and sends it to the other members of that room.
- New arrivals see their room’s earlier messages from the current run. The server writes `1.txt` and `2.txt` as rooms are first used, and recreates `log.log` at startup. It does not reopen old transcripts: **move any existing room transcript files out of `main/` before restarting** if you want to keep them and start a fresh session.
