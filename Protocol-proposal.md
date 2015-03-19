# Assumed data structure on the server
* A map of rooms
  * key is room name
  * value is a structure as follows
     * name of room
         * topic being voted upon (we can use this for history, it should be connected to Jira story names later on)
         * state of votes: hidden or visible
         *  map of information attached to each socket
             * key is socket itself
             * value is a structure as follows:
                 * user name associated with socket
                 * vote value

# Assumed data structure on the client
* Room name
* topic name
* a map of users
    * key is user name
    * value is vote - can be a number, null or "hidden"

# Design intentions
* Keep everything asynchronous
    * clients will never do something like UI updates when the user does something
    * instead, clients will only do UI updates upon messages from the server
        * this ensures that all clients will do the same updates

Potential network errors or the like are disregarded – because the protocol is designed to correct errors on the fly - see below.

All in all, things will go like this:
* a client sends a command-like message to the server
* server 
    * updates data structure
    * sends an update message to all clients, or just to the client that sent the message, as needed
        * the only case when only the client that sent the message needs an update is “join”
        * when votes are hidden, updates when voting should still be sent out - votes being null/unset should be sent as null, votes being set should be sent as "hidden", so client knows which vote to render with a checkmark and which one not
    * client, when receiving an update message
        * updates the UI according to the message's content
            * doesn't update UI in advance, when the user performs an action, only when it receives an update from the server

# Command messages from clients
* Join
* Vote
* Update session
* Show votes
* Reset votes
* Hide votes
* Close room

All message will have a similar structure

    {
        “type”: “join” || “vote” || “update” || “show” || “reset” || “hide” || "close"
        <data specific to each command>
    }

# Updates from the server

    {
        “type”: “update”,
        “room”: <room name>,
        “topic”: <topic>,
        “votes”:
        [
            {
                “name”: <user name>,
                “vote”: <a number> || “hidden”
            },
            ...
        ]
    }

The “votes” part in an update message can be missing – if the update is sent in response to an update from a client which just updated the room name or the topic.

There is also a situation which the server needs to handle like a message, although it won't be one: when a socket disconnects. When this happens, the server needs to remove the socket from the data structure, and send out an update to all remaining sockets.

The only message that's handled completely different is "close". When a "close" is received, all sockets in the room are forcefully disconnected and the room is removed from the map of rooms.

socket.io guarantees in-order delivery (because it runs on top of TCP), and signals broken connections by disconnects. So we don't need to deal with ordering and network failures in the application.

It makes no sense to send out more than 3 update messages for a room per second – 300ms is about the latency of UI updating beneath which the user no longer notices improvements. Therefore, by sending update messages from the server which contain a lot of info, not just forwarding commands from one client to all others in the room, we achieve two positive effects:
* We can throttle update messages when many updates are performed in a very short period of time (like 20 people voting at once – we can send out just one update message)
* We don't have to deal with message ordering
    * For example, if two users send an update to change the session topic message at the same time, it's not defined which one will arrive last, and overwrite the other – but the user whose change gets overwritten quickly notices it, and can take action
* We don't have to deal with previously connected clients for which the connection failed reconnecting and requiring only a partial update
    * whenever a client connects, it is treated as a fresh join, even if the client was previously connected