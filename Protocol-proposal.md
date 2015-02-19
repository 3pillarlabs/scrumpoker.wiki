Early draft, since 1) we decided against a REST API as not being a good fit for our problem and 2) I didn't have much time to write a more elaborate spec.

Two variants:

# 1) Purely socket.io based, no more http requests and responses

This one has my vote.

Clients send simple commands to the server - the full set is surprisingly small, for the initial, minimal version:
* create/connect to session
  - implementation-wise, both are a socketio `join()` with a room name
  - room will be created if it doesn't exist, so it doesn't make sense to differentiate between them
* show/reset votes
  - hide votes makes no sense because clients can disregard it
  - OTOH, the server might need to manipulate the payload for show votes, instead of just sending out the command as it has received it - clients don't have all votes - but this is I think the only exception, for all other commands just broadcasting what the originating client has sent in should be enough
* set session name
* set vote
* set story title

Upon create session, the server allocates a room for the session - a room is a socketio concept, messages can be sent to specific rooms, and then the server knows to broadcast them to only other clients connected to the same room. This allows very simple broadcasting of commands - see below.

The server checks if the user sending in the command is authorized to issue it (for now it's authorize everything for everybody), then broadcasts the command to all other clients connected to the same session.

[A brief and simple socketio tutorial](http://socket.io/get-started/chat/) is available on socketio's site, containing both the minimalist server and client part, 

Server-side implementation would in principle consist of four functions:
* `io.on(<room name>)`
  - create the room if it doesn't exist, and join the client to that room
  - generate a command message server-side - add user to session
  - broadcast command to room
* `io.on(<any other message>)`
  - call authorization function
  - if authorization passes, broadcast to entire room
* authorization function
  - just return true for now, but have it there for future development
* a function to apply the message to the server-side session state
  - keeping the session state on the server is only needed so that when a user joins a room he can get the current state easily (an alternative would be to send it all messages broadcasted so far and have the client rebuild the session state only client-side - that's ugly and inefficient)

Client-side implementation would be even simpler:
* a function to join, which sends a room name
* a function to apply messages on the session state - which can be shared with the server-side implementation
* a function to send update messages to the server

Socketio handles all exceptions - you can have an error handler attached to the socket, which will be called if a send fails. Typical behavior in this case is to drop the connection and re-establish it - you'll get the freshest version of the session in the first message the server will send you.

# 2) EventSource-based - IMO more complex and not a good fit conceptually

A [tutorial for event source](http://www.html5rocks.com/en/tutorials/eventsource/basics/#toc-introduction-differences) compares event source with web sockets (the tech socketio uses) states that it is a good fit when data doesn't need to be sent from the client - clearly not our case.

Essentially, the same, but instead of clients sending their messages over the same socket used to receive updates, the mechanism would be different for each. Even the messages being sent would be the same. The difference is in mechanism. With socketio you use one single socket for everything. With EventSource you have more functions.

Server-side:
* a handler for GET the session in its most up to date state
  * put the connecting client into a map of buckets - the equivalent of rooms for socketio
  * if the session doesn't exist, return an appropriate status code
* a handler for POSTs to update the session 
  * update the session as you would with socketio - additional commands are:
    * create session
    * add user
  * send back an empty response (explanation will follow below)
* a handler to be triggered by the POST handler
  * to send update events via event source to all clients
  * data payload for event must also be empty (explanation will follow below)

On the client
* a function doing a HTTP GET for initial state of the session via XHR
  * response is used to update the UI
  * request contains only session ID
* a second function HTTP POST for sending update messages (commands) from the client to the server
  * response is empty/irrelevant/discarded - only status code matters, to see if your command succeeded or not
* a function listening to event source events, and updating the UI with the data payload from the event

The reason for POST responses being empty and each event needing to trigger a GET, instead of carrying the updated session, is simple: an event will follow anyway, and will carry the data.

An event source has no broadcast capabilities and no notion of rooms. We'd need to rebuild these ourselves, if we go with event source.

There's an issue with both proposals - we don't have time ordering guarantees - what I was talking about with the previous, RESTful proposal about the version. Therefore, neither guarantees that updates will be applied in the same order they are sent from clients. However, given that clients will no longer send resource updates, but only (sort of) commands, the probability that two commands sent at the same time to conflict is extremely low.