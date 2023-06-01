# IMPORTANT INFORMATION

- H3MP is incompatible with any game mode that isn't TNH or sandbox (For now) unless explicitly supported by the corresponding mod.
- H3MP is incompatible with any custom script unless explicitly supported by the corresponding mod.
- Only report a bug if you know it isn't caused by another mod.
- Report bugs directly to VIPkiller17#4326 on discord and always send **_full_** output logs.
- If you get "PatchVerify" errors on start up it means either your game or H3MP is the wrong version.
- Port forward or hosting solution must support both TCP and UDP

# Modding support API

**H3MP should essentially be seen as a tool to synchronize data across a network of multiple H3VR clients.**

I suggest watching the H3MP overview videos for in-depth<br/>explanation of how the mod and customization work, specifically part 3: [H3MP In-depth Tech. Overview](https://www.youtube.com/playlist?list=PLihalOcCiwZCuiXGBfpHY48palyNLl9ef)

A summary of the customization process presented in the videos:

In code, refer to things labelled: `/// CUSTOMIZATION`

There are two main processes that can be used to add mod compatibility by another mod:
1. Custom packets
2. TrackedObject system

These two processes are defined in more detail in their respective sections below.

## Custom packets

Packets are little chunks of data that are sent over the internet.<br>
A packet can be given an ID to indicate to a receiving client what they should do with the data within.<br>
H3MP uses hardcoded packet IDs to communicate certain things across its network.<br>

You can find these IDs in the **Packet** class in the form of enums called ServerPackets (Sent by server) and ClientPackets (Sent by client).<br>
The receiving end must have a predefined way of handling the packet's data, a PacketHandler.<br>
Each ID corresponds to a PacketHandler on the receiving side's PacketHandler array in the **Server** and **Client** classes respectively.<br>

As mentioned, these packet IDs are hardcoded, no more can be added to this system.<br>
But to synchronize data specific to your mod across a network you would be required to send your own types of packets.<br>
This is where the **custom packet** system comes in.<br>

There are 2 types of custom packets:
1. Registered
2. Unregistered

The difference between these is that a registered one will have a predefined ID and corresponding handler, while an unregistered one will have an ID as a string and is much less efficient because the receiving client will have to find the handler every time it receives such a packet.

### Registered

So let's explain this with an example:

You have a mod which implements a breakable wall.<br>
Obviously, when the wall breaks, you want everyone else in the same scene who have this wall to have it break on their side as well.<br>
To do this, you want to sent a packet with an ID that specifies the data within describes the breaking of a wall.<br>
If you send a packet with a certain ID of your choice but the rest of the network doesn't know that this ID means a breaking wall, they won't know what to do with it.<br>
So, you must register this type of packet first.<br>
Obviously the packet ID but be the same on all clients, everyone must agree that this specific ID means that specific action.<br>
For this reason we want the server to make the decision as to which ID will be assigned to this specific action.<br>
So if we are the client, we must ask the server to register a new packet ID for us.<br>
If we are the server, we can just register it right away.<br>

If you are a client, you can request a registration by calling:

`ClientSend.RegisterCustomPacketType(string ID)`

Here, you'll want to provide some string identifier that will correspond to the new packet ID.<br>
This identifier will only be used to identify the registration across clients, never used during the communication of this type of packet.<br>

Once the registration is requested, you will want to subscribe to the 

`Mod.CustomPacketHandlerReceived` 

event with a handler with params **(string ID, int index)**
In this handler you'll want to check if the string ID is the one you sent with registration, just to make sure that is the one you actually care about.
If it is the requested one, you'll then want to store the index somewhere.
This index is the packet ID, an integer, which corresponds to the index of the handler for this type of packet in the **Mod.customPacketHandlers** array.
H3MP will automatically increase the size of the array if the index doesn't fit.
Once you receive this index, you are responsible for putting your own handler in the array at that index.
A custom packet handler must be take in argument **(int clientID, Packet packet)**.
Here the clientID corresponds to the client the packet comes from (Always 0 if you are client since you always receive from the server) and packet is the packet itself.

In case you are the server, since the server is the one to decide the index of a packet ID, you can simply call **_Server.RegisterCustomPacketType(string handlerID, int clientID = 0)_** and leave clientID to 0.
This will return the index directly and will also raise the Mod.CustomPacketHandlerReceived event.
You are still responsible for adding your own handler at that index in the **Mod.customPacketHandlers** array.

Whenever you want to send this packet: 
You must instantiate a new Packet with the constructor Packet(int ID), the ID being the index in the array, the packet ID.
You will then need to actually send it using some of the static sender methods available in ClientSend and ServerSend classes.
These sender methods are called SendTCPData and SendUDPData in ClientSend, and SendTCPData (Overridden), SendUDPData, SendTCPDataToAll (Overridden), SendUDPDataToAll (Overridden), SendUDPDataToClients, and SendTCPDataToClients in ServerSend.
The ones in ClientSend will simply send the packet to the server through TCP or UDP respectively (Learning about TCP and UDP are left as an exercise for the reader).
The ones in ServerSend will let you send the packet through TCP or UDP, and all the different versions are there to let you choose exactly to which clients to send it.
_**Important: When sending a custom packet, you MUST specify that this is a custom packet through the corresponding parameter of the sender method.**_
_**Every sender method has a bool custom parameter you must set to true.**_


### Unregistered

_**Note that this type of custom packet is available for use, but should never really be used. You should always register your packets.**_

By unregistered I mean that such a packet does not have an index with a predetermined handler.
This means that every time you receive such a packet you need to identify it somehow to know what the data should be used for.
This makes it particularly slow, hence why it shouldn't be used.

If you still want to use it:<br>
An unregistered custom packet is one that is instantiated with packet ID -1.<br>
To use for identification upon receiving this packet, a string identifier should be written at the first piece of data in the packet.<br>
After this string you can write whatever data you want.<br>
To send this packet you can use the same sender methods described in the registered packet section above.<br>
Once the packet is received, _**Mod.GenericCustomPacketReceived**_ event will be raised, to which should be subscribed any mod that expects to receive unregistered custom packets.<br>
The handler for this event should have parameters (int clientID, string ID, Packet packet), where the string ID is the string read from the packet that should be used to identify it.<br>

## TrackedObject system