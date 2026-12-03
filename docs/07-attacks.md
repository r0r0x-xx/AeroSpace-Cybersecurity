# 7. Attacks

This chapter explains how the known attack families work and why. It does not
give procedures, parameters or tooling for use against a system you do not own,
and chapter 10 explains why that line matters more in this field than in most.

Every family below has its counterpart in [chapter 8](08-defence.md). Read them
as pairs. An attack you cannot detect is a gap in your monitoring, not a fact
of nature.

---

## User segment

### Terminal compromise

Satellite terminals are embedded computers sold in volume: modems, set-top
boxes, VSAT units, handsets. They run firmware that is rarely updated, they are
physically in the attacker's possession, and one model is deployed identically
tens of thousands of times.

**Why it works.** Physical access defeats most assumptions. Debug interfaces
are often still populated, firmware can usually be read off the flash, and
secrets shared across a whole product line mean one extracted key is every
unit's key.

**What it achieves.** Free service, at the small end. At the large end, a fleet
of identical devices on the operator's own network, which is what makes a
single terminal flaw a strategic problem rather than a fraud problem.

Defence: [8.1](08-defence.md#81-terminal-compromise)

### Fleet-wide pushes

The update channel that reaches every terminal is also the most efficient way
to reach every terminal. An attacker who gets into the management platform does
not need an exploit for each device.

**What it achieves.** Simultaneous, permanent damage to an entire user base.
This is not hypothetical; see [chapter 9](09-case-studies.md).

Defence: [8.2](08-defence.md#82-fleet-wide-pushes)

---

## Link segment

### Interception

Radio is broadcast. A downlink that reaches the intended ground station also
reaches everything else in the beam, which on a wide beam is a large part of a
continent.

**Why it works.** Many links carry no encryption at all, because encryption
costs power, processor and complexity, and for decades the assumption was that
nobody had a receiver.

**What it achieves.** Mission data, operational patterns, and the structure of
the protocol itself, which is what an attacker needs before anything more
ambitious.

Defence: [8.3](08-defence.md#83-interception)

### Jamming

Overwhelming a receiver with energy so it cannot recover the signal it wants.
Crude, effective, and easy to detect precisely because it is crude.

**Why it works.** A receiver far from its transmitter is listening to an
extremely weak signal. An interferer that is much closer does not need much
power to be louder.

**What it achieves.** Denial of service, for as long as it continues and no
longer. It damages nothing and it is highly visible, both in the victim's
telemetry and to the regulator whose spectrum it is.

**This is the technique to understand and never perform.** Transmitting
interference is a criminal offence in most countries, it is traceable by
design, and there is no research justification that survives contact with a
regulator. See [chapter 10](10-legal.md).

Defence: [8.4](08-defence.md#84-jamming)

### Spoofing

Transmitting something that looks legitimate, so the receiver believes it.

The clearest case is **GNSS spoofing**. Navigation satellites broadcast a
publicly documented signal, civilian receivers trust whatever they hear, and a
stronger false signal at the receiver wins. The receiver then reports a
position or a time that is wrong, and everything downstream believes it,
including systems that use GNSS only as a clock.

**What it achieves.** Not disruption but deception, which is worse, because
nothing looks broken.

Defence: [8.5](08-defence.md#85-spoofing)

### Replay

Record a legitimate transmission and send it again later. No cryptography is
broken, because none is attacked: the message was valid and it still is.

**Why it works.** A protocol that authenticates a message but does not bind it
to a moment in time cannot tell the difference between the original and a copy.

**What it achieves.** Whatever the recorded command did, at a time of the
attacker's choosing.

Defence: [8.6](08-defence.md#86-replay)

### Command injection on an unauthenticated link

If a spacecraft accepts any correctly framed telecommand with the right
identifiers, then the ability to transmit is the ability to fly it.

**Why it works.** Authentication on the space data link is a relatively recent
standard and it is optional. Missions designed before it, built cheaply, or
assembled from parts where it was never switched on, are flying without it.

**What it achieves.** Control of the spacecraft, within whatever the command
dictionary allows, which on many missions includes things that end a mission.

Defence: [8.7](08-defence.md#87-command-injection)

---

## Ground segment

### Ordinary intrusion

Phishing, an exposed service, a stolen credential, an unpatched appliance, a
supplier's remote access. Nothing about this is specific to space.

**Why it matters more here.** The mission control system is the spacecraft's
trusted sender. An attacker who reaches it does not need to defeat the link
protection, because they are now inside the boundary that protection defines.

Defence: [8.8](08-defence.md#88-ordinary-intrusion)

### Supply chain

The flight software has dependencies. The mission control system is a product
from a vendor. The ground station may belong to a network operator. The mission
database comes from an integrator. Each is upstream of the command path.

**What it achieves.** Access that is invisible to the operator because it
arrived through a trusted channel, sometimes before launch.

Defence: [8.9](08-defence.md#89-supply-chain)

### Attacks on the software that parses

Mission control software parses untrusted input all day: telemetry frames,
packets, files. Parsers written in memory-unsafe languages, with length fields
taken from the data they are describing, are a classic source of memory safety
bugs.

**What it achieves.** Code execution or information disclosure on the operator
console, from nothing more than a malformed frame. [Chapter 9](09-case-studies.md)
has a published example.

Defence: [8.10](08-defence.md#810-parser-bugs)

---

## Space segment

### Bus and firmware attacks

Once an attacker can issue commands, the internal buses described in
[chapter 2](02-spacecraft.md) become reachable. I2C, SPI and CAN have no
authentication, because the threat model assumed nobody uncleared would ever be
inside.

**What it achieves.** Subsystem level control, and in the worst case persistent
modification of firmware, which survives a reboot and cannot be inspected from
the ground.

Defence: [8.11](08-defence.md#811-bus-and-firmware)

### Resource exhaustion

A spacecraft has a power budget, a thermal budget, a memory budget and a finite
number of writes to its storage. Commanding it to do legitimate things at the
wrong rate can end a mission without a single illegal instruction.

**What it achieves.** Permanent damage that looks like a fault.

Defence: [8.12](08-defence.md#812-resource-exhaustion)

### Forcing safe mode

The spacecraft's own protective reflex, used against it. Trigger an anomaly and
the spacecraft protects itself by shutting down everything that is not
essential. That is the denial of service the attacker came for.

Defence: [8.13](08-defence.md#813-forced-safe-mode)

---

Previous: [Threat model](06-threat-model.md) · Next: [Defence](08-defence.md)
