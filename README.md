# Aerospace Cybersecurity

An open introduction to the security of space systems: satellites, the radio
link, and the ground stations that fly them.

I started this in 2023 as a pile of notes from teaching myself this field. It
is still that, only organised. Everything here is built on public sources and
open standards, so you can check every claim and reuse any of it.

**This is a starting point, not a reference manual.** Each chapter assumes only
what came before it. If you already know what a TLE is and why SDLS exists, you
are past this guide and the reading list at the end is the useful part.

---

## Read it in this order

**Part one. How a space system works.** You cannot attack or defend what you
cannot draw.

1. [Space systems](docs/01-space-systems.md) · orbits, kinds of satellite, what each one is for
2. [The spacecraft](docs/02-spacecraft.md) · bus, payload, onboard software
3. [The link](docs/03-link.md) · frequency bands, modulation, CCSDS, how a command is framed
4. [The ground segment](docs/04-ground-segment.md) · antennas, mission control, operations

**Part two. The rules of the field.**

5. [Standards and frameworks](docs/05-standards.md) · who publishes what, what is free to read, where to start

**Part three. Security.**

6. [Threat model](docs/06-threat-model.md) · the four segments and what is exposed in each
7. [Attacks](docs/07-attacks.md) · the attack families, segment by segment
8. [Defence](docs/08-defence.md) · what detects and what stops each one

**Part four. The real world.**

9. [Case studies](docs/09-case-studies.md) · incidents and vulnerabilities that actually happened
10. [What is legal](docs/10-legal.md) · the line between learning and a criminal offence
11. [Getting started](docs/11-getting-started.md) · your first month, and what it costs
12. [Resources](docs/12-resources.md) · the reading list, annotated

---

## Before you start

**Receiving is not transmitting.** Almost everything a beginner needs to do is
receiving, and receiving is legal in most places. Transmitting on licensed
spectrum is not, and in many countries it carries a criminal penalty rather
than a fine. Chapter 10 is short, and it is the one to read before you buy
anything.

**You do not need a satellite.** You need a receiver that costs about thirty
dollars, open software, and patience. Chapter 11 says exactly what.

**Nothing here is a tutorial for attacking a system you do not own.** The
attack chapter explains how these failures work so that you can find them in
your own systems and recognise them in somebody else's telemetry. Every attack
in chapter 7 has its counterpart in chapter 8. That second half is the one
that gets you hired.

## Contributing

Corrections and additions are welcome, especially from people who work in the
field and can tell me where this is wrong. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

[CC BY 4.0](LICENSE). Use it, translate it, teach from it, build on it. Keep
the attribution.
