# 3. The link

Everything between the ground and the spacecraft travels as radio. This chapter
covers what a signal is made of, and how a command is wrapped before it is
transmitted.

## Frequency bands

Bands are named by letter. The names come from radar work in the 1940s and have
stuck.

| Band | Roughly | Typically used for |
|---|---|---|
| VHF / UHF | 30 MHz to 1 GHz | Amateur satellites, CubeSat TT&C, around 145 and 435 MHz |
| L | 1 to 2 GHz | Navigation, mobile terminals |
| S | 2 to 4 GHz | TT&C on many missions, crewed spaceflight |
| C | 4 to 8 GHz | Fixed satellite services, resistant to rain |
| X | 8 to 12 GHz | Earth observation downlink, government |
| Ku | 12 to 18 GHz | Television, VSAT terminals |
| Ka | 26 to 40 GHz | High throughput services, newer consumer terminals |

Two rules of thumb. **Lower frequency means a wider beam, more forgiving
pointing, and less data.** Higher frequency carries more data but needs a
tighter beam and suffers more from rain.

**Uplink and downlink are different frequencies.** A satellite that listens on
one band and talks on another cannot deafen itself, and a ground station can
transmit and receive at the same time.

## What a signal is made of

**Modulation** is how bits become a wave. The common families in space work are
phase shift keying, where the phase of the carrier changes to encode bits, and
frequency shift keying, where the frequency does. BPSK carries one bit per
symbol, QPSK two. You will also meet GMSK, chosen because it is easy on
amplifiers.

**Forward error correction** adds redundancy so the receiver can repair damage
rather than ask for a retransmission. A round trip to a satellite is far too
slow to re-request anything, so the link is built to absorb errors instead.
Convolutional codes, Reed-Solomon, turbo codes and LDPC all appear. CCSDS
specifies combinations of them.

**Doppler shift.** A satellite in low orbit is moving at about 7.5 km per
second relative to you, so the frequency you receive drifts across the pass,
high on approach and low on departure. Every receiver has to track it. For a
435 MHz CubeSat the shift is around ten kilohertz, which is far more than the
signal is wide.

**Link budget.** The sum of everything that adds or removes signal strength
between transmitter and receiver: transmit power, antenna gains, the enormous
loss over the distance, atmospheric effects, and the noise of the receiver. The
answer tells you whether the link closes at a given data rate. It is the first
calculation in any mission design and the first one an attacker does too.

## How a command is wrapped

This is where CCSDS comes in. The **Consultative Committee for Space Data
Systems** is the body where the world's space agencies agree on how spacecraft
talk. Its standards are public and free to download, which makes them the best
reading material in this field.

Working from the inside out, a telecommand is wrapped roughly like this:

**The application data.** The command itself: an identifier and its parameters,
as agreed in the mission's command dictionary.

**Space Packet.** The standard container, CCSDS 133.0-B. It carries an
**APID**, an application process identifier, which says which onboard process
the packet is for, plus a sequence count and a length. If you have worked with
network protocols, think of the APID as the port number.

**The data link frame.** CCSDS 232.0-B for telecommands going up, 132.0-B for
telemetry coming down, and 732.0-B for the AOS variant used by higher rate
missions. The frame adds the **spacecraft identifier**, a **virtual channel
identifier** that lets several logical streams share one physical link, and an
error control field.

**The physical layer.** Coding and modulation, and then the carrier.

On the command side there is one more piece worth knowing by name. **COP-1**,
the Communications Operation Procedure, is the mechanism that gives
telecommands reliable, in-order delivery over a one-way-ish link. It is why a
command sequence either arrives in order or is rejected, rather than arriving
half applied.

## Security on the link

For a long time there was none. A valid telecommand was a correctly framed
telecommand on the right frequency with the right spacecraft identifier, and
anyone who could produce one could fly the spacecraft. The protection was that
producing one required equipment, knowledge and a transmitter.

The standard answer today is **Space Data Link Security**, CCSDS 355.0-B,
usually called **SDLS**. It sits inside the data link layer and adds
authentication, optionally encryption, and replay protection, using a shared
**security association** that holds the keys, the algorithm and the counters
for a given channel.

Three things to keep in mind, because all three come back later in this guide:

**SDLS is optional.** Plenty of missions fly without it, including missions
flying today.

**It protects the link, not the ground.** An attacker who is inside the mission
control system is sending authenticated commands, because by then they are the
legitimate sender.

**A misconfigured security association can be worse than none**, because
everyone believes the link is protected. Chapter 9 has a documented example.

---

Previous: [The spacecraft](02-spacecraft.md) · Next: [The ground segment](04-ground-segment.md)
