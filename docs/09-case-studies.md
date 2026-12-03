# 9. Case studies

Six things that actually happened. Each one is here because it teaches
something the theory chapters cannot, and each one links back to the attack and
defence it illustrates.

---

## KA-SAT, February 2022

On the morning of 24 February 2022, tens of thousands of satellite broadband
modems across Europe stopped working. The service was Viasat's KA-SAT network.
The attackers did not touch the satellite: they reached the network used to
manage the modems and pushed a destructive update that wiped the flash of
every unit it reached. Researchers at SentinelOne analysed the wiper and named
it AcidRain. The European Union, the United Kingdom and the United States
publicly attributed the attack to Russia in May 2022.

A side effect made the scale visible. Remote monitoring of several thousand
wind turbines in Germany ran over the same service and went down with it.

**What it teaches.** The most consequential attack on satellite infrastructure
in recent memory was an ordinary intrusion into a management network, followed
by a software update. No radio, no orbital mechanics, no spacecraft. If you
are prioritising defensive work, this is the case to argue from.

Attack: [7, fleet-wide pushes](07-attacks.md#fleet-wide-pushes) ·
Defence: [8.2](08-defence.md#82-fleet-wide-pushes)

---

## Hack-A-Sat and Moonlighter, 2020 to 2023

A security competition run by the United States Air Force and Space Force,
built around realistic spacecraft challenges. In 2023 the final round used
**Moonlighter**, a CubeSat launched that June specifically as a testbed, and
the finalists worked against a real satellite in orbit.

**What it teaches.** The field now has legal practice environments, and the
challenge sets and reference material are published afterwards. For somebody
learning, this is the closest thing to a training range that exists in public.
It is also evidence that the problem is taken seriously enough to fund.

See [chapter 12](12-resources.md) for where the material lives.

---

## Starlink user terminal, 2022

Lennert Wouters, a researcher at COSIC, KU Leuven, demonstrated a voltage fault
injection attack against the Starlink user terminal. A custom board costing
around twenty-five dollars, attached to the terminal's circuitry, glitched the
system-on-chip at the right moment to get past signature verification and run
unsigned code.

**What it teaches.** Three things at once. A fleet of identical consumer
terminals is a fleet of identical targets. Physical access defeats
verification that runs on the device being attacked. And the response matters:
the operator ran a bug bounty programme and the work was published
responsibly, which is what this field should look like.

Attack: [7, terminal compromise](07-attacks.md#terminal-compromise) ·
Defence: [8.1](08-defence.md#81-terminal-compromise)

---

## GNSS interference affecting civil aviation

Since 2023, aviation safety bodies have reported sustained jamming and spoofing
of satellite navigation around several conflict regions, affecting commercial
aircraft well outside the areas concerned. Crews have reported receivers
showing positions hundreds of kilometres from the aircraft's actual location.

**What it teaches.** Spoofing is deception rather than denial, and that is what
makes it dangerous: nothing reports a fault. It also shows the blast radius of
a shared utility. Aviation is the visible victim, and the same signal is a
clock for power grids, financial systems and telecommunications networks.

Attack: [7, spoofing](07-attacks.md#spoofing) ·
Defence: [8.5](08-defence.md#85-spoofing)

---

## CVE-2026-79954, NASA CryptoLib

CryptoLib is an open source implementation of **SDLS**, the CCSDS standard that
authenticates and encrypts the space data link. In other words, it is the
component whose entire job is to stop the attack in
[7, command injection](07-attacks.md#command-injection-on-an-unauthenticated-link).

The flaw is in how security associations are selected. A security association
holds the keys and counters for a channel. On transmit, the implementation
picks the association from the virtual channel it is sending on. On receive, it
picks the association from an identifier carried in the incoming frame, which
is to say from a value the sender controls, and the two choices are never
checked against each other. The configuration shipped with the library also
left an operational association in the clear.

The result is that a frame can be accepted under a weaker association than the
one the channel was supposed to be using, on a link the operator believes is
authenticated.

**What it teaches.** This is the concrete version of the warning in
[chapter 3](03-link.md): **a misconfigured or mis-implemented security
association can be worse than no security at all**, because it removes the
suspicion that would otherwise keep an operator careful. It is also a good
example of a bug that no fuzzer finds, because nothing crashes. The only
authority that says the behaviour is wrong is the standard.

Disclosed by the author of this guide. The advisory and the vendor fix are
linked from [chapter 12](12-resources.md).

Defence: [8.7](08-defence.md#87-command-injection)

---

## CVE-2026-92167, OpenC3 COSMOS

COSMOS is an open source command and control system, the kind of software
described in [chapter 4](04-ground-segment.md): it sits on the operator's
console and turns telemetry frames into values on a screen.

The flaw is a 32-bit integer overflow in the calculation of a byte range while
parsing telemetry. The upper bound of the range wraps around past the
validation check, and the lower bound ends up far outside the buffer. The
effect is that memory from the mission control process is read and displayed
as if it were a telemetry value.

Fixed in version 7.4.0. Tracked as GHSA-g7jg-9chv-jq9j.

**What it teaches.** The ground segment parses hostile input, because the link
is public and anyone can transmit a malformed frame at an antenna. A parser bug
on the operator console is reachable from the one place a space system cannot
firewall. It is also the ordinary kind of memory safety bug that security
people already know how to find, applied to a domain where few of them are
looking.

Disclosed by the author of this guide.

Attack: [7, parser bugs](07-attacks.md#attacks-on-the-software-that-parses) ·
Defence: [8.10](08-defence.md#810-parser-bugs)

---

## The pattern

Read the six together and the same shape appears.

**None of them required a satellite.** The one that did the most damage was a
software update. Two were bugs in open source ground software that anybody can
download. One was a circuit board attached to a consumer terminal.

**The expensive attacks are the ones that need a transmitter**, and they are
also the ones that get noticed. The cheap ones are software, and they are the
ones that worked.

**Open source is where the public learning happens.** CryptoLib and COSMOS have
public advisories and public fixes because they are open. The same classes of
bug in proprietary mission systems are found privately, or not at all.

---

Previous: [Defence](08-defence.md) · Next: [What is legal](10-legal.md)
