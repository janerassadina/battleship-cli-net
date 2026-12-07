# Networked Battleship (CLI)

A two-player Battleship game played from the command line over TCP. A multithreaded server hosts the game, and two clients connect to it by DNS name. The server is authoritative: it checks every move, tracks both fleets, enforces turn order and decides the winner, while the clients only draw the boards and send the player's choices. Messages use a custom protocol of a 4-byte length prefix followed by a JSON body, and the server's behavior follows a finite state machine from waiting for players to game over.

The project was built and tested on a Cisco Modeling Labs (CML) network with one router and three subnets, where the router acts as the default gateway, DHCP server and DNS server. It was also tested under link impairment (added delay, jitter and packet loss). If a player's connection drops, the server holds the game for 60 seconds so they can rejoin without losing anything.

Video walkthrough: [sprint_5_video_walkthrough.mp4](sprint_5_video_walkthrough.mp4)

## Requirements

- Python 3 (standard library only, nothing to install)
- For the full setup: a CML lab (see `sprint_4_topology.yaml`) with a DNS name for the server, such as `server.rassadina.edu`

## Running

Start the server (it listens on all interfaces, `0.0.0.0`):

```
python3 src/server.py -p 8080
```

Start each client in its own terminal:

```
python3 src/client.py -i server.rassadina.edu -p 8080
```

Enter a player name when asked. The game starts when two players have connected.

### Command-line flags

| Program | Flag | Meaning |
|---|---|---|
| `server.py` | `-p PORT` | Port to listen on (1024–65535) |
| `client.py` | `-i HOST` | Server DNS name |
| `client.py` | `-p PORT` | Server port (1024–65535) |

## How to play

- Place your ships by hand, or type `R` for random placement.
- Enter a target such as `B7` on your turn. A hit lets you go again, and a miss passes the turn.
- Type `quit` to leave and forfeit.

## Disconnect and reconnect

- If a client crashes or loses connection (for example Ctrl+C), the server keeps the game and tells the opponent.
- Run the client again with the **same player name** within 60 seconds to rejoin. Both players receive the current boards, score and turn, and play continues.
- After 60 seconds without a rejoin, the opponent wins by forfeit.

## Repository layout

```
README.md
sprint_5_video_walkthrough.mp4        video walkthrough
src/
  server.py                           server
  client.py                           client
sprint0/
  sprint_0_sow.md                     statement of work
sprint1/
  sprint_1_protocol.md                application protocol
  sprint_1_fsm.md                     finite state machine
sprint2/
  sprint_2_concurrency.md             concurrency design
sprint3/
  sprint_3_execution_log.md           localhost execution log
  screenshots/                        execution log screenshots
sprint4/
  sprint_4_network_report.md          network verification report
  sprint_4_topology.yaml              exported CML topology
  sprint_4_dns_lookup.pcap            DNS capture
  screenshots/                        verification screenshots
sprint5/
  sprint_5_report.md                  impairment testing and architecture report
  sprint_5_degraded_network.pcap      Wireshark capture under link impairment
  screenshots/                        report screenshots
```