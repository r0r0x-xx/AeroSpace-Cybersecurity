# 10. What is legal

Read this before you buy anything.

This is not legal advice, it is not exhaustive, and rules differ by country.
What it gives you is the shape of the problem and the questions to take to your
own national regulator, who is the only authority that matters for you.

## The one distinction that matters

**Receiving is not transmitting.**

Pointing an antenna at the sky and listening is, in most countries, legal. The
energy arrives at your property whether you want it or not, and a receiver is
passive: it emits nothing and nobody can tell it is there.

**Transmitting is a different category of act.** Spectrum is allocated by
national regulators under an international framework, and using it without
authorisation is an offence nearly everywhere. In many countries interfering
with a licensed service, and with satellite communications in particular,
carries criminal penalties rather than a fine. In the United States, for
example, unlicensed operation and wilful interference are offences under the
Communications Act, and interfering with the operation of a satellite is a
separate federal crime.

The practical consequence for anybody learning: **everything in this guide that
involves transmitting is something to understand and not to do.** There is no
research exemption that survives contact with a regulator, and unlike most of
computer security, the victim is not the only one who notices. Interference is
traceable by design, because finding interference is a core job of the agencies
that manage spectrum.

## Receiving has limits too

Legal to receive does not always mean legal to decode, keep or republish.
Several countries draw a line between hearing a signal and acting on the
contents of a communication that was not addressed to you. Interception and
telecommunications privacy laws are where this lives, and they predate anyone
owning a software defined radio.

In practice, three things are broadly safe and are what everyone learning
actually does:

- Signals that are **deliberately public**: navigation broadcasts, weather
  satellite imagery, amateur radio, aircraft and ship transponders.
- Signals **you are authorised to receive**, including your own equipment.
- **Recorded captures** published by other people for study.

## Computer misuse

The radio is only half of it. Ground systems are computers, and accessing a
computer system without authorisation is an offence under its own body of law
in effectively every country. A ground station on the internet is not a
practice target because it is reachable.

**The rule that keeps you out of trouble: own it, or have written permission.**
Verbal permission from somebody who may not have the authority to give it has
ruined careers in ordinary security work, and the consequences here are larger.

## Export control

Technical data about spacecraft and related hardware can fall under export
control regimes, the United States ITAR and EAR being the ones most often
encountered. This affects what can be shared across borders and with whom,
regardless of whether it is secret.

For a learner the practical rule is simple and it is the rule this guide
follows: **work only from public sources.** Published standards, open source
projects, academic papers and vendor documentation are public, and staying
inside them keeps the question from arising.

## If you want to transmit legally

There is a route, and it is a good one: **get an amateur radio licence**. It is
a modest exam in most countries, it gives you legal access to amateur spectrum,
and the amateur satellite service is a real part of this field with real
satellites to work. It also puts you in contact with people who have been doing
this since before it had a security angle.

The other legal route is a **conducted and attenuated setup**: equipment wired
together with cable and attenuators so that nothing radiates into shared
spectrum. That is how transmit-side experiments are done responsibly, and it
requires equipment you own on both ends.

## If you find a real vulnerability

You will, eventually, and what you do next matters more than the finding.

**Do not test it on somebody else's system.** A proof of concept against a real
spacecraft or a real ground station is not research, whatever the intent.

**Report it to the vendor or the operator**, and give them time. Open source
projects usually have a security policy in the repository; commercial vendors
usually have a disclosure address; national CERTs will route a report when you
cannot find an owner.

**Expect the timeline to be long.** Space systems are patched slowly, because
the thing being fixed may be unreachable for months or may never be reachable
again. A ninety day deadline that is reasonable for a web application is
sometimes not reasonable here, and that is worth discussing with the vendor
rather than deciding alone.

Both of the vulnerabilities in [chapter 9](09-case-studies.md) that came from
this author went through coordinated disclosure, and both were fixed before
anything was published. That is the standard to hold yourself to.

## The short version

- Receive freely. Transmit only with a licence, or into a cable.
- Own the system, or have permission in writing.
- Work from public sources.
- Report what you find, and wait.

---

Previous: [Case studies](09-case-studies.md) · Next: [Getting started](11-getting-started.md)
