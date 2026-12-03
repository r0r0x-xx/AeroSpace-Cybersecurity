# 1. Space systems

A space system is never just a satellite. It is four things that only work
together: a spacecraft, a radio link, a ground station, and the people and
software that operate it. Attack or break any one of them and the mission
stops. That is why this guide is organised the way it is.

This chapter covers the first thing you need in order to read the rest: where
satellites are, and what they are for.

## Orbits

An orbit is a falling trajectory that keeps missing the Earth. Four numbers
describe it, and between them they decide almost everything about a mission:

- **Altitude.** How high. Decides how much of the Earth the satellite can see
  and how long it stays in view.
- **Inclination.** The angle between the orbital plane and the equator. Zero
  degrees sits over the equator, ninety degrees passes over the poles.
- **Eccentricity.** How far the orbit is from a circle.
- **Period.** How long one lap takes, which follows from the altitude.

### Low Earth orbit

Roughly 160 to 2,000 km. A lap takes about ninety minutes, so the satellite is
over your head for five to fifteen minutes and then gone. To talk to it
continuously you either need a network of ground stations, a constellation of
satellites, or you accept that you can only speak to it a few times a day.

The International Space Station orbits at about 400 km. Most Earth observation
satellites, most CubeSats and the Starlink constellation are here.

**Sun-synchronous orbit** is a special case: near-polar, usually 600 to 800 km,
arranged so the satellite crosses the equator at the same local solar time on
every pass. Imaging missions use it because the shadows look the same in every
photograph, which makes images comparable over months.

### Medium Earth orbit

Between about 2,000 and 35,786 km. This is where navigation lives. GPS sits at
roughly 20,200 km with a twelve-hour period; Galileo is a little higher. A
satellite here sees a large slice of the Earth and moves slowly enough that a
receiver can track several at once, which is exactly what a navigation fix
needs.

### Geostationary orbit

Exactly 35,786 km above the equator. At that altitude one lap takes the same
time as one rotation of the Earth, so the satellite appears to hang still in
the sky. You point a dish at it once and never move it again, which is why
television, weather and most fixed satellite communication use it.

The cost is distance. A signal takes about 120 milliseconds to reach that
altitude, so a round trip through a geostationary satellite adds roughly a
quarter of a second before anything else happens. Three of them, spaced evenly,
cover nearly the whole planet except the poles.

### Highly elliptical orbit

A long, stretched orbit that spends most of its time far away over one
hemisphere and swings quickly past the other. The classic example is the
Molniya orbit, used to serve high latitudes that geostationary satellites
barely reach, because from the far north a satellite over the equator sits
almost on the horizon.

## Finding a satellite

Orbits are published as a **two-line element set**, or TLE: two lines of text
that encode the orbital parameters at a moment in time. Feed a TLE and your
location into prediction software and it tells you when the satellite will rise,
where to point, and how the frequency will shift as it passes.

TLEs for most objects are public. CelesTrak and Space-Track publish them, and
tools like Gpredict and SatNOGS consume them directly. This matters for
security work: **the position of almost every satellite is public information**,
and so is the schedule of when it is over a given place.

## Kinds of satellite

By mass, roughly:

- **CubeSat.** Built from 10 cm cubes called units. A 1U CubeSat is a 10 cm
  cube of about 1.3 kg; 3U and 6U are common. The standard came out of
  California Polytechnic State University and Stanford, and it turned
  spacecraft from one-off engineering into something a university lab can
  build. Most of the open hardware and software you will meet comes from here.
- **Small satellites.** From tens to a few hundred kilograms.
- **Large satellites.** Several tonnes, mostly geostationary communications and
  government missions, built over years and operated for fifteen.

By what they do:

- **Communications.** Relay radio between points on the ground, or to moving
  terminals on ships, aircraft and vehicles.
- **Earth observation.** Optical, infrared and radar imaging.
- **Navigation.** GPS, Galileo, GLONASS and BeiDou. These broadcast; your phone
  only listens.
- **Weather.** Imaging and sounding, usually geostationary or sun-synchronous.
- **Science and technology demonstration.** Everything else, including most
  university missions.

## Why this matters for security

Three things follow from this chapter, and the rest of the guide leans on them:

**The orbit decides the exposure window.** A low orbit satellite is reachable
from a given spot on Earth for a few minutes at a time, several times a day.
That is a constraint for the operator and equally a constraint for an attacker.

**Position is public.** Pointing is not a secret, and it never was.

**The hard part is never the spacecraft.** It is the ground, the link, and the
people, which is where chapters 4, 6 and 7 spend their time.

---

Next: [The spacecraft](02-spacecraft.md)
