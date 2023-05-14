## Modding support API

H3MP should essentially be seen as a tool to instantiate and synchronize entities across a network of multiple H3VR clients.

There are two main processes that can be used to achieve by another mod:
1. Custom packets
2. TrackedObject system

These two processes are defined in more detail in their respective sections below.

### Custom packets

Packets are little chunks of data that are sent over the internet.
A packet can be given an ID to indicate to a receiving client what they should do with the data within.
H3MP uses hardcoded packet IDs to communicate certain things across its network.

You can find these IDs in the **Packet** class in the form of enums called ServerPackets (Sent by server) and ClientPackets (Sent by client).
The receiving end must have a predefined way of handling the packet's data, a PacketHandler.
Each ID corresponds to a PacketHandler on the receiving side's PacketHandler array in the **Server** and **Client** classes respectively.

As mentioned, these packet IDs are hardcoded, no more can be added to this system.
This is where the **custom packet** system comes in.

There are 2 types of custom packets:
1. Registered
2. Unregistered

The difference between these is that a registered one will have a predefined ID and corresponding handler, while an unregistered one will have an ID as a string and is much less efficient because the receiving client will have to find the handler every time it receives such a packet.

- Check if port forwarding is set to both TCP and UDP, not just TCP.