There is a very quick proof of concept for multiple people being in a shared space. It is currently located on the `multiplayer` branch.

## Requirements

- Two different VR kits
- Two different physical spaces
- Two different PCs connected to the same network (or together).

## Running

Load the `NZ Nature Scene_Multiplayer` scene in Unity. Choose one computer and click 'LAN Host':

![Host button](images/multiplayer/host.png)

Run the Command Prompt and run the `ipconfig` command to get the IPv4 address which is likely in the form of `192.168.x.x` (as this will be the local address).

Load the same scene on the second computer. Enter in the IP address instead of the `localhost` and click `LAN Connect`:

![Client connect button](images/multi/client.png)

This should now be connected and you'll be able to see and hear each other (microphone data is sent across too).

## How it's set up

At the moment it is using [Mirror](https://github.com/vis2k/Mirror) to do the networking. It is a community replacement for Unity's abandoned UNET Networking System.

The scene is mostly the same as the normal one just objects that need to be synced between the machines now have a `NetworkIdentity` component and a `NetworkTransform` component.

Objects that are to be grabbed need the `NetworkedInteractGrab` component.

The custom scripts are located in `Assets/Scripts/Multiplayer`.

There are also some prefabs located in `Assets/MultiplayerPrefabs`.

### Grabbing

Grabbing is slightly different to normal - it needs a `VRTK_FixedJointGrabAttach` component instead of the normal `VRTK_ChildOfControllerGrabAttach`.

This is because the networking doesn't work with the object changing parent - it sends over the local positions not global, and the controller objects themselves aren't sent.  The fixed joint moves it without changing the parent but it does behave a bit different (collisions into other objects, etc).

The network library doesn't sync rigid bodies so for now what happens is when an item is grabbed, that player has authority over the item and sends the position/rotation to the other.
This does mean that physics interactions may not be exactly in sync between the different computers.
