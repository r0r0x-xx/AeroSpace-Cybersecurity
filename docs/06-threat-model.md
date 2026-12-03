# 6. Threat model

Before any attack technique, draw the system. A threat model is nothing more
complicated than four questions, asked in order:

1. What are we building?
2. What can go wrong?
3. What are we doing about it?
4. Did we do a good enough job?

This chapter answers the first question for a space mission, and sets up the
second. Chapters 7 and 8 are the third.

## The four segments

Every space mission splits the same way, and almost every useful conversation
in this field starts by naming which segment you are talking about.

```
  USER                 LINK                SPACE
  terminals   <---->   radio    <---->   spacecraft
                         ^
                         |
                      GROUND
                   stations, mission
                   control, operations
```

**The user segment.** The terminals and receivers that consume the service: a
satellite television receiver, a VSAT terminal on a ship, a GPS chip in a
phone, a handset. Huge numbers of devices, physically in the hands of anybody
who wants one, often cheap, often badly maintained, usually outside the
operator's control.

**The link segment.** The radio path itself, in both directions. Public by
nature. Anybody with a receiver can listen, and the physics does not care who
is transmitting.

**The ground segment.** Antennas, modems, mission control, flight dynamics,
scheduling, the operators, and the ordinary corporate network all of it sits
in. Connected to the internet. Patchable, and therefore attackable the way
everything else is.

**The space segment.** The spacecraft. Reachable only through the link, power
and processor constrained, usually impossible to repair, and built years before
it flies.

## What each segment exposes

| Segment | Reachable by | What an attacker gets | Hardest part for them |
|---|---|---|---|
| User | Anyone who buys a terminal | Firmware, keys, the service itself, a foothold on a large fleet | Scale is the attacker's friend here, so there is no hard part |
| Link | Anyone with a receiver, or a transmitter | Interception, disruption, injection of traffic | Transmitting takes equipment, geometry, and is a criminal offence |
| Ground | The internet, a supplier, a contractor, a USB port | Commands sent as the legitimate operator, mission data, the mission database | Getting in. Once in, there is no further barrier to the spacecraft |
| Space | Only through the link, or through the supply chain before launch | Full control of the asset | Everything |

The table explains the whole field. **Attacks concentrate where effort is
cheapest and consequences are highest, and that is the ground segment.** The
radio attacks get the attention because they are visually impressive. The
incidents that have actually mattered have mostly been ordinary intrusions.

## What an attacker wants

Five objectives cover nearly everything, and they rank from easy to hard:

**Listen.** Read data that was not meant for them. Passive, undetectable,
legal to attempt in many places if the signal reaches their antenna.

**Deny.** Stop the service. Jamming is the obvious route and the crude one.
Pushing a spacecraft into safe mode, exhausting its power, or taking down a
ground station achieves the same thing and is harder to attribute.

**Deceive.** Make a receiver believe something false. GNSS spoofing is the
famous case: the receiver reports a position it is not at, and everything
downstream of it inherits the lie.

**Command.** Issue instructions the spacecraft accepts. Through a forged link
if the link is unauthenticated, or from inside the ground segment if it is.

**Persist.** Stay. Modify the flight software, the mission database, or the
operator's tooling so the access survives the obvious response.

## Who the attacker is

Worth being honest about this, because it changes what is realistic.

**States** have the money, the antennas, the geometry and the patience. Most
documented incidents against real space infrastructure sit here.

**Criminals** go where there is money, which means the user segment and the
operator's corporate network, not the spacecraft.

**Researchers and hobbyists** work on terminals they bought, signals they can
receive, and open source implementations. This is the group most readers of
this guide will join, and nearly all of its legitimate work happens on the
ground.

**Insiders and suppliers** need no exploit at all. They are already trusted by
the system.

## Where to start when you model a real mission

Ask these five questions in this order and you will have something useful
within an hour:

1. **Which segments are in scope?** Most engagements are the ground segment
   only. Say so explicitly.
2. **Is the command link authenticated?** If not, that is the finding, and
   everything else is detail.
3. **Who can reach the mission control system?** Count the suppliers.
4. **What does the operator see?** If an attack would leave no trace in
   telemetry or logs, detection is the gap, not prevention.
5. **What happens when it goes wrong?** Safe mode, recovery procedures, and
   whether anyone has ever rehearsed them.

---

Previous: [Standards and frameworks](05-standards.md) · Next: [Attacks](07-attacks.md)
