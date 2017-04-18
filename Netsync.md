## Overview

DS Cinder has the built-in ability to synchronize the graphics on multiple instances of the same app. You can have n-number of instances on the same machine as well as over a local network. Use this ability for:

* Large scale interactives with tons of screens
* Different size displays connected to the same machine (a projector and a high-density touch screen)
* Mirror the output of one display on another

## Netsync Basics

Comprised of two primary pieces, DS Cinder Netsync uses a **Server** and a **Client.** These two pieces are the same compiled executable running in separate folders that communicate over multicast UDP. A majority of built-in sprite types are setup already for synchronizing over the network. If you're building a relatively simple app that only uses images, base sprites, and text, you won't need to do any special network coding. You'll need to add a little bit of overhead if you have any custom requirements or drawing. We'll get to that in a minute. Anyways, onto the instance types:

### Server

The Server is the "brains" of the operation. This is where all your app's logic runs, where any input happens, any data is loaded, and layouts set. On startup, the server builds all of your sprites in a tree, and when a client connects it will send the entire hierarchy of Sprites to all clients. After that, on each frame the changes to each Sprite are sent to all clients. The system for determining which properties have changed uses **markAsDirty();** While you can run your app as a pure server that doesn't render any actual content, it's not generally recommended, see clientserver below.

### Client

A Client is an instance of the app that primarily just renders content. It can gather mouse clicks and send it back to the server, but TUIO callback is not currently supported. There is a small amount of data sent back to the Server to acknowledge receipt of each frame and send any info back, such as video complete or video status. For the most part, the Clients are dummies.

### ClientServer

A ClientServer is a hybrid of the two above: It's the brains of the operation and it renders content. In most setups, you'll have a single clientserver and one or more clients. If you're using videos and need them to be in sync, you'll need to have a clientserver, as pure servers may not handle the video correctly, since they're not rendered. The only drawback to having a clientserver is that it'll draw about a frame before any clients, due to transmit time. In most use cases, that difference isn't noticeable. 
