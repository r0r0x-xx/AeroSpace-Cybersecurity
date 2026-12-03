# 4. The ground segment

Everything on Earth: the antenna, the radio equipment behind it, the software
that turns frames into numbers an operator can read, and the people who decide
what to send next.

If you take one thing from this guide, take this one. **The ground segment is
where nearly all of the risk is.** It is the part built from ordinary
computers, ordinary networks and ordinary suppliers, it can be reached from
anywhere, and unlike the spacecraft it can be patched, which also means it can
be attacked by anybody who has ever attacked a normal enterprise.

## From antenna to screen

**The antenna and the front end.** A dish or a yagi, a feed, and a low noise
amplifier mounted as close to the feed as possible because the first amplifier
sets how good the whole receiver can be. For anything that is not
geostationary, a rotator points the antenna and software drives it from the
orbital elements described in chapter 1.

**The modem.** Demodulates the carrier, recovers the bit stream, undoes the
error correcting code, finds the frame boundaries.

**Frame handling.** Checks the frame, reads the spacecraft and virtual channel
identifiers, and splits the stream into its logical channels. If the link uses
SDLS, this is where authentication is verified.

**The mission control system.** The software operators actually sit in front
of. It takes packets apart using the mission database, turns raw counts into
engineering values, checks every parameter against its limits, raises alarms,
archives everything, and provides the console from which commands are built and
sent.

Open implementations worth knowing, because you can install all three and see
how a real system is shaped:

- **Yamcs**, an open source mission control system used on real missions.
- **OpenC3 COSMOS**, open source command and control for embedded and space
  systems.
- **NASA OpenMCT**, a visualisation framework for telemetry.

**Flight dynamics.** Works out where the spacecraft is and will be, plans
manoeuvres, and produces the pointing data everything else uses.

**Scheduling.** Decides which pass is used for what. A low orbit mission may
get six usable passes a day, totalling under an hour, and everything has to fit
inside them.

## Ground station networks

Most operators do not own antennas everywhere. They buy passes from a network,
which brings a supply chain into the middle of the command path. Agency
networks such as ESA's ESTRACK and NASA's Near Space and Deep Space Networks,
commercial providers, and cloud ground station services all work this way.

On the open side, **SatNOGS** is a worldwide network of volunteer-built
receive-only ground stations that publishes its observations. It is the single
best way to see real satellite signals without owning anything, and chapter 11
leans on it.

## Operations

Three habits define how a mission is actually flown, and all three are security
controls whether or not anyone calls them that:

**Procedures.** Operators do not improvise. A pass follows a written sequence,
and a command going up usually comes from a validated procedure rather than
being typed by hand.

**Two people.** Critical commands are reviewed by a second operator before
they are sent. This is the oldest control in the business and it is why many
attacks aim at automated paths rather than at the console.

**Anomaly handling.** When telemetry goes out of limits there is a defined
response, usually conservative, usually ending in safe mode. An attacker who
understands this can use it: trigger the anomaly, and the operator will take
the spacecraft out of service for you.

## The part nobody puts on the diagram

Behind the mission control software there is a normal corporate environment.
Windows workstations, a directory service, a VPN for remote operators, a
ticketing system, laptops belonging to suppliers, a build server for the flight
software, and a file share with the mission database on it.

That is the real attack surface, and it is why chapter 7 spends more words on
the ground than on the radio. An attacker who reaches the mission control
system does not need to defeat SDLS, forge a frame or buy a transmitter: they
send commands the way the operator does, from the place the spacecraft already
trusts.

## Why this matters for security

**The ground segment is reachable from the internet, and the spacecraft is
not.** That asymmetry decides where effort goes.

**Supply chain is part of the command path.** A ground station network, a
mission control vendor, a flight software dependency and a subcontractor's
laptop are all upstream of the spacecraft.

**It is ordinary IT with unusual consequences.** Most of what you already know
about defending a network applies here. What changes is that the asset cannot
be rebooted by hand, cannot be reimaged, and in some cases cannot be reached
for another eleven hours.

---

Previous: [The link](03-link.md) · Next: [Standards and frameworks](05-standards.md)
