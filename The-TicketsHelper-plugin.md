The TicketsHelper plugin is a small plugin that lets the BungeeTickets plugin communicate with the Spigot/Paper servers in the network. 

## What it does
* Send the location of players to the main plugin, in order to create the location of tickets.
* Teleport a player to the location of a ticket.
* Set up a listener that teleports a player to the location of a ticket once the player joins the server. This is used if the player wants to teleport to a ticket while not being on the same server as the ticket.

## How it works
The plugin uses the Bungee plugin messaging system for sending data between servers. 
1. The Bungee plugin sends a request in the form of a plugin message. 
2. The helper plugin listens for messages, and interprets what to do based on the subchannel provided in the message. 
3. The helper plugin sends the requested data back to the Bungee plugin in another plugin message. 

Convoluted in practice, but it works (probably).