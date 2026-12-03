# 11. Getting started

A month of work, in order, with what it costs. Nothing here needs permission
from anybody and nothing here transmits.

## Week one. Read, spend nothing

Three documents, in this order. All free, all linked from
[chapter 12](12-resources.md).

1. **CCSDS 350.1-G**, security threats against space missions. An agency
   written threat catalogue, and the best orientation document in the field.
2. **NIST IR 8401**, satellite ground segment. Where the risk actually is and
   what to do about it.
3. **SPARTA.** Do not read it, browse it. Pick three techniques that sound
   interesting and follow each one to its countermeasures.

By the end of the week you should be able to say which segment a given problem
belongs to and roughly who would care about it. That is further than most
people get.

## Week two. Listen, for free

You do not need hardware to see real satellite signals. **SatNOGS** is a
network of volunteer ground stations that publishes its observations: waterfall
plots, audio, decoded frames. Browse recent observations, find a satellite,
look at what its downlink looks like.

While you are there, pull a TLE from **CelesTrak** and run a pass prediction in
**Gpredict** for your own location. You now know when things are overhead,
which is the same information an operator schedules with.

**Cost: nothing.**

## Week three. Receive, for about forty dollars

Buy an **RTL-SDR**. It is a USB receiver originally built for television that
turned into the entry point for the entire field. Thirty to forty dollars with
an antenna kit, and that is the whole shopping list.

A first target that works almost everywhere: the **NOAA weather satellites**
around 137 MHz. They broadcast in the clear, they pass over everyone, the
antenna can be two pieces of wire, and the result is a picture of your own
weather taken from orbit twenty minutes earlier. **SatDump** will decode it.

Software, all open source and all free:

- **SDR++**, **SDRangel** or **GQRX** to see the spectrum and tune.
- **SatDump** to decode weather and other common downlinks.
- **gr-satellites** for amateur satellite telemetry.
- **GNU Radio** when you want to build the chain yourself rather than use a
  decoder somebody wrote.

The point of this week is not the picture. It is that **you stop thinking about
radio as an abstraction**. Doppler shift stops being a paragraph and becomes
the reason your signal drifted off the screen.

## Week four. Run the ground segment

This is the part most people skip, and it is where the jobs are.

Install an open source mission control system on your own machine and send
telemetry to it. **Yamcs** and **OpenC3 COSMOS** are both open source, both
used on real work, and both will run on a laptop. Define a packet, send it,
watch it arrive, set a limit and watch the alarm fire.

Then look at flight software. **NASA's core Flight System** is open source.
You do not need to run a spacecraft to read how a command gets from a message
bus to a function.

By the end of this you have touched both ends of the command path described in
[chapter 3](03-link.md), using nothing that costs money and nothing belonging
to anybody else.

## What comes after

**Practice material.** The Hack-A-Sat challenge sets and reference library are
published. They are hard, they are legal, and the write-ups by other people are
half the value.

**A licence.** If you want to transmit, the amateur radio route in
[chapter 10](10-legal.md) is the one that works.

**Pick a segment and go deep.** The field is wide and nobody covers all of it.
Ground segment security is the largest employer and the least glamorous.
Firmware and hardware is the hardest and the most transferable. Radio is the
most fun and the most legally constrained.

## What it costs, in total

| Path | Cost | What you get |
|---|---|---|
| Reading and SatNOGS | nothing | The vocabulary, the frameworks, real signals to look at |
| RTL-SDR and an antenna | about $40 | Your own receiver, decoded weather imagery, amateur telemetry |
| Ground software on your laptop | nothing | Both ends of the command path |
| A better SDR later | $150 to $400 | Wider bandwidth, higher frequencies. Only buy this when a specific project needs it |

**Do not buy a transmitter.** Chapter 10 explains why, and until you have a
licence there is nothing legal to do with one.

---

Previous: [What is legal](10-legal.md) · Next: [Resources](12-resources.md)
