# Client Server Communication

## Client Server Handshake
A client should register to the server. This does nothing else as sending a handshake request to the server and the server will assign an id to the client to identify the connections. Additionally a Client Manager thread is spawned with the task to initialize the client data.

### Data
#### Sent by the Client
 - `CLIENT HELLO`
 - `CLIENT VERSION`

#### Sent by the Server
 - `SERVER HELLO`
 - `SERVER VERSION`
 - `CLIENT ID`

## Client Server Heartbeat
The client sends out periodically (e.g. every 3 seconds) a UDP package containing the client id and the hash of the game state object.
The connection broker compares the game state with the servers and replies to the client a `HEALTH OK` or an `HEALTH ERROR`.
In case of an `HEALTH ERROR` the server either triggers a `STATE UPDATE` with all updates to be applied to the game state. The updates are only cached for a short period of time. If the client state is no longer in the server cache the broker will just trigger a `STATE REPLACE` and send the whole state object to the client again.

### Data
#### Sent by the Client
 - Client ID
 - Game state hash

#### Sent by the Server
 - Health state
   - `HEALTH OK`
   - `HEALTH ERR`
 - State action
   - `STATE KEEP`
   - `STATE UPDATE`
   - `STATE REPLACE`
 - Data field (may be used by `STATE UPDATE` or `STATE REPLACE`)
   - stateUpdates Object
   - stateObject

