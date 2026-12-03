# 5. Standards and frameworks

This is the chapter the rest of the internet does not write, and it is the one
that saves you the most time. Space is a standards-heavy field, most of the
important documents are free, and knowing which three to open first is worth
more than another hundred blog posts.

Two different kinds of document live here, and confusing them is a common
beginner mistake:

- **Standards** say how a system should be built. CCSDS, ECSS, ITU.
- **Frameworks** say what can go wrong and what to do about it. SPARTA,
  ATT&CK, NIST.

You need both. Start with one standard and one framework.

## CCSDS

The **Consultative Committee for Space Data Systems** is where the world's
space agencies agree on how spacecraft communicate. If two organisations in
different countries need to fly the same mission, this is the common language.

**Everything is free at ccsds.org/Publications.** No registration, no fee. The
documents are colour coded:

- **Blue Books** are the standards themselves.
- **Magenta Books** are recommended practices.
- **Green Books** are informational reports, and they are written to be read
  rather than implemented. Start here.

The ones worth knowing by number:

| Document | What it is |
|---|---|
| 133.0-B | **Space Packet Protocol.** The container that carries application data, with the APID that says which onboard process it is for |
| 132.0-B | **TM Space Data Link Protocol.** Telemetry framing, coming down |
| 232.0-B | **TC Space Data Link Protocol.** Telecommand framing, going up |
| 732.0-B | **AOS Space Data Link Protocol.** The higher rate variant |
| 355.0-B | **Space Data Link Security.** Authentication, encryption and replay protection on the link. Usually called SDLS |
| 350.0-G | **Security architecture for space data systems.** A Green Book, readable |
| 350.1-G | **Security threats against space missions.** The best free starting point in this entire list |

**Read 350.1-G first.** It is an agency-written threat catalogue for space
missions, it is free, and it will reframe how you read everything else.

## ECSS

The **European Cooperation for Space Standardization** covers engineering,
product assurance and management for European missions. Where CCSDS says how
systems talk, ECSS says how they are built, verified and documented. Free with
registration at ecss.nl.

For a beginner this is background rather than reading material, but you should
know it exists, because if you ever work with a European mission its vocabulary
and its deliverables come from here.

## ITU

The **International Telecommunication Union** allocates spectrum and
coordinates orbital slots. Nothing transmits legally without going through a
national regulator that answers to this framework.

You will not read the Radio Regulations cover to cover. What matters is the
consequence: **the frequency a satellite uses is a matter of public
international record**, and so is who operates it. That is useful to a
defender and equally useful to an attacker.

## NIST

The United States National Institute of Standards and Technology publishes the
most approachable security documents in this field, and they are free.

| Document | What it is |
|---|---|
| IR 8270 | **Introduction to cybersecurity for commercial satellite operations.** Written for people who are new to this |
| IR 8401 | **Satellite ground segment.** Applies the Cybersecurity Framework to satellite command and control. The most directly useful of the three |
| IR 8323 | **Foundational PNT profile.** Positioning, navigation and timing, which is to say what to do about GNSS being spoofable |
| SP 800-82 | Guide to operational technology security. Not space specific, entirely applicable to a ground segment |

**Space Policy Directive 5** is also worth ten minutes: a short United States
policy document setting out cybersecurity principles for space systems. It is
not binding on you, and it is a clear statement of what a government expects a
space operator to do.

## Threat frameworks

**SPARTA**, from The Aerospace Corporation, is the one to learn. Space Attack
Research and Tactic Analysis is a matrix of tactics and techniques specific to
spacecraft, built in the same shape as MITRE ATT&CK, with countermeasures
alongside the techniques. When you describe a finding, giving it a SPARTA
identifier tells another practitioner exactly what you mean. It lives at
sparta.aerospace.org.

**MITRE ATT&CK** is the general catalogue of adversary behaviour, and **ATT&CK
for ICS** covers industrial control systems. A ground segment is closer to an
industrial control system than to a web application, so the ICS matrix maps
well.

**ESA Space Shield** is the European Space Agency's framework for space
mission threats, at spaceshield.esa.int.

## How to use them without drowning

A practical order for your first month:

1. **CCSDS 350.1-G.** What goes wrong on a space mission.
2. **NIST IR 8401.** What to do about the ground segment, which is where most
   of it goes wrong.
3. **SPARTA.** Browse the matrix. Pick three techniques and follow them to
   their countermeasures.
4. **CCSDS 232.0-B and 355.0-B**, together, when you want to understand how a
   command is actually framed and protected.

Everything else can wait until a specific question sends you to it. That is how
standards are meant to be used: as reference, when you have a question, not as
a reading list.

---

Previous: [The ground segment](04-ground-segment.md) · Next: [Threat model](06-threat-model.md)
