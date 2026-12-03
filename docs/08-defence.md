# 8. Defence

One section for each attack family in [chapter 7](07-attacks.md), in the same
order. Each one answers two questions: **what stops it**, and **what sees it**
when it is not stopped.

The second question is the one that gets skipped, and it is the one that
decides whether you find out. A space mission produces a constant stream of
housekeeping telemetry, which means you already have the sensor. What is
usually missing is somebody deciding in advance what a particular attack would
look like in it.

---

## User segment

### 8.1 Terminal compromise

**Stop it.** Secure boot with keys held in hardware, so modified firmware does
not run. Signed updates. No shared secrets across a product line: a key
extracted from one unit should be worth exactly one unit. Debug interfaces
disabled or locked in production builds.

**See it.** Terminals that report a firmware version the operator never
published. Devices appearing from network addresses that do not match their
assigned region. Authentication that succeeds from two places at once.

### 8.2 Fleet-wide pushes

**Stop it.** Treat the update platform as the crown jewel it is: separate
credentials, hardware-backed multi-factor, signing keys offline, and a
deployment that cannot reach the whole fleet in one action. Staged rollouts are
a security control as well as a reliability one.

**See it.** An update campaign nobody scheduled. Mass reboots. A sudden cliff
in the number of terminals checking in, which is what a destructive push looks
like from the operator's console.

---

## Link segment

### 8.3 Interception

**Stop it.** Encrypt the payload. For the command and telemetry link,
[SDLS](05-standards.md) provides it. Where encryption is impossible, assume
interception and keep anything sensitive off the link.

**See it.** You generally cannot. A passive receiver emits nothing. Plan for it
rather than hunt for it.

### 8.4 Jamming

**Stop it.** You cannot stop energy arriving. You can make it expensive:
directional antennas with good side lobe rejection, frequency agility, spread
spectrum, and a second ground station somewhere else.

**See it.** This is the easy one. A rising noise floor with no change in the
signal, a signal-to-noise ratio that falls while the spacecraft reports normal
transmit power, errors concentrated in one geographic footprint. Record the
spectrum continuously at the ground station and this is visible immediately.

### 8.5 Spoofing

**Stop it.** Where a protected signal exists, use it: modern GNSS offers
authenticated civilian services. Beyond that, do not trust one source: compare
GNSS against an inertial unit, a disciplined clock, or a second constellation.

**See it.** Position jumps that are physically impossible. Time that steps
rather than drifts. Received power that is unusually high or unusually
constant. Every satellite in view arriving from the same direction, which is
what a single spoofing transmitter looks like to an antenna array.

### 8.6 Replay

**Stop it.** Bind every message to a moment: a sequence counter the receiver
enforces, an anti-replay window, a timestamp. SDLS provides this, and COP-1
provides ordering on the telecommand link.

**See it.** A frame arriving with a counter the spacecraft has already passed.
A command that is byte-identical to one sent last week. Counter resets that
nobody ordered.

### 8.7 Command injection

**Stop it.** Authenticate the telecommand link. This is what SDLS is for, and
it is the single highest-value control in this entire guide. Then make sure
the configuration matches the intent: an authenticated channel sitting beside
an unauthenticated one on the same spacecraft gives an attacker a door, and
the operator a false sense of security.

**See it.** Commands the ground never sent, which the mission control archive
can prove. Authentication failures, which should be counted and alarmed rather
than silently discarded. A command received during a window with no scheduled
pass.

### 8.8 Ordinary intrusion

**Stop it.** The ordinary controls, because the attacker is using ordinary
techniques: multi-factor authentication, network segmentation between the
corporate network and the mission control system, least privilege, patching,
and a hard boundary around supplier access. A ground segment is closer to an
industrial control system than to an office, and [NIST SP 800-82](05-standards.md)
is written for exactly that.

**See it.** Normal detection and response, applied to a network most teams
never instrument. Console logins outside pass windows. Procedures executed by
an account that has never executed one.

### 8.9 Supply chain

**Stop it.** Know what is in your flight software and your ground software.
Pin and verify dependencies. Require signed builds. Put contractual security
requirements on the ground station network and the mission control vendor, and
verify them rather than filing them.

**See it.** Build artefacts that do not reproduce. A dependency that changed
maintainer. Remote access from a supplier at a time no work was scheduled.

### 8.10 Parser bugs

**Stop it.** Treat every byte arriving from the link as hostile, because the
link is public. Validate length fields against the actual buffer rather than
against themselves. Prefer memory-safe languages for new parsers; where that is
not possible, fuzz the parser and run it under sanitisers in continuous
integration. Isolate the parsing process from the rest of the system.

**See it.** Crashes and restarts of telemetry processing, which teams often
write off as flaky software. A frame that is accepted but produces values no
sensor could produce.

---

## Space segment

### 8.11 Bus and firmware

**Stop it.** Secure boot on the onboard computer. Signed software uploads.
Separate the payload from the bus so a compromised instrument cannot command
the spacecraft. Keep the command dictionary minimal: a command that does not
exist cannot be abused.

**See it.** Checksums of onboard software, reported in housekeeping telemetry
and compared on the ground. Subsystem state changes with no matching command in
the archive.

### 8.12 Resource exhaustion

**Stop it.** Onboard limits that the spacecraft enforces itself, independent of
what the ground asks for: duty cycle caps, thermal cutouts, battery depth of
discharge protection. The spacecraft should refuse an order that would damage
it.

**See it.** Trends rather than events. Battery depth of discharge creeping
deeper week by week, temperatures climbing, write counts rising faster than the
mission plan predicts. This is why telemetry archives exist.

### 8.13 Forced safe mode

**Stop it.** You should not want to. Safe mode is doing its job, and disabling
it to resist an attacker is how a mission ends for real.

**See it.** The pattern, not the event. Safe mode entries clustering, or
repeatedly following the same trigger, or happening during passes from one
particular geographic footprint. One entry is an anomaly; three in a pattern is
an attack.

---

## If you only do three things

**Authenticate the telecommand link.** Everything else is cheaper than this and
worth less.

**Record the spectrum and the telemetry, and keep them.** Nearly every
detection above is a comparison against what normal looked like last month. You
cannot make that comparison retroactively.

**Write down what each attack would look like in your telemetry, before it
happens.** That document is worth more than any tool, and it is free.

---

Previous: [Attacks](07-attacks.md) · Next: [Case studies](09-case-studies.md)
