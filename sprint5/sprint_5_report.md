# Sprint 5 Report: Impairment Testing, Reconnection & Architecture

## Part A: Impairment & Stateful Reconnection Testing

### A.1 CML Link Condition Parameters

Link tested: R1 <--> Game Server (`Gi0/3`)

| Setting | Value |
|---|---|
| Latency | 120 ms |
| Jitter | 20 ms |
| Packet loss | 8% |

![CML link condition panel](screenshots/link_condition_panel.png)

### A.2 Wireshark Link Degradation Analysis

Capture file: [`sprint_5_degraded_network.pcap`](sprint_5_degraded_network.pcap), taken on the `Gi0/3` link, with link conditions enabled, while two clients played a full game.

**TCP retransmissions** (`tcp.analysis.retransmission`)

![capture filtered on retransmission](screenshots/retransmissions.png)

> The capture has 6 retransmissions: the server's SYN-ACK (frame 12) and five data segments (frames 40, 114, 152, 240, 310). Each was resent about 0.4 to 1.0 seconds after the original.

**Duplicate ACKs** (`tcp.analysis.duplicate_ack`) and out-of-order delivery

![capture filtered on out-of-order](screenshots/out-of-order.png)

> The capture contains 2 out-of-order segments (frames 42 and 312). In both cases the server sent an ACK and its reply almost at the same time, but the ACK was captured first, so Wireshark flagged the reply as out of order. This is just two packets swapping places, which fits the 20 ms of jitter on the link. It happens right after a retransmitted request (frames 40 and 310). No data was missing, so no duplicate ACK was needed.

![capture filtered on duplicate_ack](screenshots/duplicate_ack.png)

> The capture contains no duplicate ACKs. A duplicate ACK is sent when a receiver gets data after a gap and repeats its last acknowledgment. My game sends one small message at a time and then waits for the reply, so after a lost packet there is usually no later data to trigger duplicate ACKs. TCP recovers through a retransmission timeout instead, which is the behavior shown in the retransmission analysis above (waits of about 0.4 to 1.0 seconds).

**Timeouts and RTT delays**

![capture showing delays](screenshots/delays.png)

> The time between a data packet and its ACK is about 120 to 130 ms (for example frames 53 and 54), matching the 120 ms latency set on the link.

### A.3 Stateful Reconnection Console Logs

**Abrupt disconnect (Ctrl+C on Client 1)**

![server log](screenshots/disconnect_server_log.png)

![client 2 notice](screenshots/disconnect_client.png)

**Reconnect (same player name)**

![server log](screenshots/reconnect_server_log.png)

![client 1's restored game](screenshots/reconnect_client1.png)

![client 2 notice](screenshots/reconnect_client2.png)

---

## Part B: Architectural Choices & Project Retrospective

### B.1 Concurrency Model: Threads vs. Selectors

The server uses one thread per client with blocking sockets. A single main thread accepts connections and starts a worker thread for each client. All shared game state is protected by one `threading.Lock` (`game_lock`).

| Factor | Threads (chosen) | Selectors (`select` / `selectors`) |
|---|---|---|
| Resource overhead | One thread per client, which is small for a two-player game | One thread for all clients, lowest memory |
| Context switching | OS switches between threads, negligible at this size | None, one event loop |
| Synchronization | Needs a lock around shared state, plus care to avoid sending while holding it | No locks, since only one thing runs at a time |
| State isolation | Each worker owns its socket, game state is shared under the lock | Per-connection state kept in a table by the loop |
| Code complexity | Simple blocking `recv`, each client's code reads top to bottom | Must handle partial reads and writes as state machines |
| Scalability | Fine for a few clients, poor for thousands | Scales much better |

**Why threads:** with two players per game, scalability is not a problem, and blocking reads kept the code simple and close to the FSM design. A selector loop would have forced me to manage partial message reads manually.

**How the lock is used:**
- A worker reads a message from its socket *outside* the lock and handles it *inside* the lock, so a slow client never blocks the other.
- Sends that fail while the lock is held are recorded and handled after the lock is released.
- The 60 second reconnect timer runs on its own thread (`threading.Timer`) and takes the same lock before changing any state, so a rejoin and a timeout can never happen at the same time.

**Client side:** the client uses a background keyboard-reader thread and a `queue.Queue`, so input typed when it isn't the player's turn is discarded instead of being used later.

### B.2 Library Choices

All libraries are from the Python standard library.

| Library | Used in | Why |
|---|---|---|
| `socket` | both | TCP connections, DNS lookup (`gethostbyname`), socket options |
| `struct` | both | Packs and unpacks the 4-byte big-endian length prefix |
| `json` | both | Encodes and decodes message bodies as UTF-8 JSON |
| `threading` | both | Worker threads, the game lock and the reconnect timer on the server; keyboard thread on the client |
| `queue` | client | Passes typed lines from the keyboard thread to the prompt |
| `argparse` | both | `-p` and `-i` command-line flags with validation and help text |
| `logging` | server | Timestamped log of every FSM transition and connection event |
| `select` | client | Quick check whether the server has already sent another message |
| `random` | client | Random ship placement |
| `time` | both | Message timestamps |
| `sys`, `os` | client | Reading input, flushing output, and exiting cleanly |

`selectors` was not used, because the server uses threads.

### B.3 Project Retrospective

**What went right**
- **Protocol framing:** the length prefix plus JSON made messages easy to read in Wireshark and robust against TCP splitting data.
- **Design first:** the FSM and concurrency documents were written before the code, so the server follows the same states it was designed with.
- **One lock:** a single game lock kept the shared state simple and avoided deadlocks.
- **Reconnection:** rejoining reuses the normal `CONNECT` message, so the protocol needed only two new messages (`PLAYER_STATUS` and `STATE_RESUME`).
- **Network deployment:** the game works through the routed CML network using DNS names, and it stayed playable with 8% packet loss.

**What could be improved**
- **Rejoin security:** a returning player is identified only by their name, so anyone who connects with the same name (whether they know it, guess it, or just happen to have the same name) could take over a disconnected seat during the 60 second hold. A random session token issued at the start of the game would fix this.
- **One game at a time:** the server hosts a single game and then opens a new lobby. Supporting several games would need one game object per room.
- **Roadblocks:** early on, text typed while waiting for the opponent was kept and used on the player's next turn. Fixing it required the keyboard reader thread and queue. Another challenge was handling many disconnect paths (quit, reset, failed send, timeout) consistently.
- **Detecting silent drops:** the server only notices a lost connection when the OS reports it. A heartbeat message or TCP keepalive would detect a dead connection sooner.
- **Prompt handling:** a client waiting at a prompt does not read server messages until the player answers. Reading the socket in its own thread would show updates, such as the opponent's disconnect notice, immediately.