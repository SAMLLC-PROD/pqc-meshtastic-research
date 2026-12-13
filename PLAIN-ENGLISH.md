# In plain English: quantum-proof message signing for Meshtastic, without clogging the mesh

**The problem.** Right now, anyone who knows your channel's key can send a message that looks like it came from you.
On the default LongFast channel that's literally everyone. Meshtastic encrypts messages, but it doesn't really prove
who sent them.

The usual fix is a digital signature, but the signatures that will survive future quantum computers are huge (about
4.6 KB). That's around 21 Meshtastic packets and roughly 44 seconds of airtime *per message*. Do that on every message
and the mesh is dead.

**The trick: "I'll tell you the password in a minute."** Instead of signing every message, each node does this:

1. **Once a day** it makes a long list of one-time passwords, one for every 10 seconds of the day, and sends out one
   big quantum-proof signature that locks in that list. Think of it as publishing a sealed fingerprint of all the
   passwords without revealing any of them. That one signature is split into small pieces, so it gets through even if
   some packets are lost.
2. **Every message** gets a small stamp (33 bytes) made with *this* 10-second slot's password. Nobody else knows that
   password yet, so nobody can fake the stamp.
3. **About a minute later** the node reveals that slot's password. Everyone checks it matches the sealed fingerprint
   from this morning, then checks the stamps on the messages they got. Real ones pass; fakes fail.

**What you get:** every message is provably from who it says, quantum-safe, for about 33 bytes extra plus one big
signature a day. The catch: you find out a message was genuine about a minute or two after it arrives (faster on the
faster radio presets).

**The one thing that matters: clocks.** The trick only works if your node knows a message arrived *before* the password
was revealed. If someone could turn your node's clock back, they could replay old passwords. So nodes only let their
clock move forward, and only trust time from an authenticated source or GPS.

**Bonus: a "barely alive" command mode.** A tiny command language that fits in normal text messages ("battery?",
"ack", ...) that any stock Meshtastic app can send. When the link is really bad, a super-compressed version sends the
same commands as tiny repeated codes that survive heavy packet loss.

**Status:** research plus a working computer simulation. No firmware yet and nothing tested on real radios. Bench
hardware is picked out. Looking for people who like range testing, firmware, or poking holes in the idea.

For the technical version see [THEORY-OF-OPERATIONS.md](THEORY-OF-OPERATIONS.md).
