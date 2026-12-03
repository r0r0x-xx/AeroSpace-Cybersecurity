# 2. The spacecraft

A satellite is two things bolted together: the **bus**, which keeps it alive
and pointing the right way, and the **payload**, the reason it was launched. A camera, a radio transponder, a science instrument. The bus is
nearly the same from one mission to the next; the payload is what the customer
paid for.

For security work the bus is the interesting half, because that is what accepts
commands.

## What is in the bus

**Electrical power.** Solar arrays, batteries, and a distribution unit that
switches power to everything else. Power is the hardest constraint on a small
satellite: a 3U CubeSat might have a few watts on average, which is why
onboard computers are slow on purpose.

**Attitude determination and control.** Knowing which way the spacecraft is
pointing and changing it. Sensors first, sun sensors, magnetometers, star
trackers, gyroscopes. Then actuators: reaction wheels that spin to push the
body the other way, magnetorquers that push against the Earth's magnetic field,
and on larger spacecraft, thrusters.

**Telemetry, tracking and command**, usually written **TT&C**. The radio. It
receives telecommands from the ground and sends telemetry back. Chapter 3 is
about what travels over it.

**Command and data handling.** The onboard computer. It decodes commands,
executes them or schedules them for later, collects telemetry from every
subsystem, and stores payload data until there is a ground station in view.

**Thermal control.** Heaters, radiators, coatings, insulation. In orbit there
is no air, so heat only leaves by radiation.

**Propulsion**, when there is any. Many CubeSats have none and simply drift
until the atmosphere brings them down.

## The other kind of bus

The word is overloaded, and the second meaning matters more for security. The
subsystems inside a spacecraft talk to each other over ordinary embedded data
buses, the same ones you find in any electronics project:

- **I2C** and **SPI**, short-range, simple, with no authentication of any kind.
  Very common inside CubeSats.
- **CAN**, borrowed from the automotive world. Tolerant of electrical noise,
  broadcast by design, and with no notion of who sent a frame. Space-specific
  profiles exist on top of it.
- **SpaceWire** and **MIL-STD-1553** on larger and military spacecraft.
- **RS-422** and plain serial links all over the place.

None of these were designed with an adversary inside the spacecraft in mind,
and they did not need to be: historically, getting inside the spacecraft meant
getting through the radio link first. That assumption is the one that
interests an attacker, and chapter 7 comes back to it.

## Onboard software

Flight software is conservative, and for good reasons. It runs on a processor
chosen for radiation tolerance rather than speed, it cannot be debugged in
place, and a crash at the wrong moment can end the mission. So it is written to
fail into a known state rather than to keep going.

What you will meet:

- **A real-time operating system**, or none at all. RTEMS, FreeRTOS and VxWorks
  are common. Some small missions run bare metal.
- **A flight software framework.** NASA's **core Flight System**, usually
  written cFS, is open source and widely used. It gives you a message bus, apps
  that publish and subscribe, and a standard set of services. If you want to
  read real flight software, this is where to start.
- **A command and telemetry dictionary.** A table that maps a numeric command
  identifier to a function and its arguments, and a telemetry identifier to a
  field in a packet. The ground and the spacecraft must agree on it exactly.
- **A watchdog.** A timer that reboots the spacecraft if the software stops
  petting it. Radiation flips bits in memory, and a reboot is the normal
  recovery.
- **Safe mode.** A reduced state the spacecraft falls into when something is
  wrong: point at the sun, keep the batteries charged, listen to the radio,
  do nothing else. Forcing a spacecraft into safe mode is a denial of service
  that leaves no damage behind, which makes it a favourite objective.

## Commands and telemetry

Two flows, in opposite directions.

**Telecommands** go up. A command is a short structured message: an identifier,
some parameters, usually a checksum. The spacecraft may execute it immediately
or store it for a time when it is out of contact, which is how most low orbit
missions work. A stored command sequence is sometimes called a timeline.

**Telemetry** comes down. Two kinds: **housekeeping**, meaning the health of
the spacecraft, temperatures, voltages, wheel speeds, error counters, sent
constantly; and **payload data**, meaning images or science, sent when
bandwidth allows.

Housekeeping telemetry is the thing operators actually watch, and it is also
the thing that shows an attack. Chapter 8 is largely about reading it.

## Why this matters for security

**The command path is the crown jewel.** Everything else is reachable from it.

**Authentication was not originally part of the design.** For decades a
telecommand was a correctly formatted frame on the right frequency, and
correctly formatted was the whole of the security. Chapter 3 explains what
replaced that and chapter 9 shows what happens when the replacement is
misconfigured.

**Constraints are permanent.** Power, processor and memory budgets mean a
spacecraft cannot simply run more cryptography, more logging or an agent. Any
defence you propose has to fit in what is already there.

---

Previous: [Space systems](01-space-systems.md) · Next: [The link](03-link.md)
