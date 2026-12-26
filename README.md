# RemoteFL guest page

Prototype. This page shows an FL Studio session shared by its host, with its sound, in a browser. It needs the link sent by the host.

- The picture, the sound and the control go directly between the two computers, over WebRTC.
- To find each other, they exchange two messages through public Nostr relays. The messages are encrypted with a key held in the part of the link after the `#`, which browsers never send to a server.
- The relays see the IP addresses of the two computers, not the messages.

Licence: AGPL-3.0. `secp256k1.js` is [@noble/secp256k1](https://github.com/paulmillr/noble-secp256k1) 3.3.0, under the MIT licence.
