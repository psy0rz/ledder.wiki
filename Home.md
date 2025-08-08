Welcome to the ledder wiki!

**wiki is a work in progress**

## Displays

### Realtime vs streaming

Realtime displays:
 * Start sending data/displaying stuff as soon as you start ledder
 * Server determines the timing.
 * Meant for local displays on the same network that are listening for a connection.
 * All displays run in sync

Streaming displays:
 * Data is sent when a client requests it. 
 * Timing is done by the client. (server renders/sends data as fast as the client reads it)
 * Meant for online displays that connect to a central server.
 * Can store animations and replay them in a loop.

For now the only streaming type is the ledstream http display. 

### Tutorials

 * [[Raspberry PI with WS2812 display]]
