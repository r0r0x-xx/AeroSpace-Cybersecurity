# 12. Resources

Every entry says what it is and why it is here. An entry without that line is
noise to the reader who needs it most: the one who does not yet know which of
these matters.

Marked **[start here]** where something is a good first door.

---

## Standards and primary sources

- **[CCSDS Publications](https://public.ccsds.org/Publications/)** · The
  standards that define how spacecraft communicate. Free, no registration.
  **[start here]**
- **CCSDS 350.1-G, Security Threats Against Space Missions** · A Green Book
  threat catalogue written by space agencies. The single best free orientation
  document in this field. Find it under Publications above. **[start here]**
- **CCSDS 355.0-B, Space Data Link Security** · The standard that authenticates
  and encrypts the command link. Read it after 232.0-B so the framing makes
  sense.
- **[ECSS](https://ecss.nl/)** · European space engineering, product assurance
  and management standards. Free with registration. Background rather than
  reading, unless you work on a European mission.
- **[NIST IR 8270](https://csrc.nist.gov/pubs/ir/8270/final)** · Introduction
  to cybersecurity for commercial satellite operations. Written for newcomers.
- **[NIST IR 8401](https://csrc.nist.gov/pubs/ir/8401/final)** · The
  Cybersecurity Framework applied to satellite command and control. The most
  directly useful of the NIST set. **[start here]**
- **[NIST IR 8323](https://csrc.nist.gov/pubs/ir/8323/r1/final)** · Positioning,
  navigation and timing. What to do about GNSS being spoofable.
- **[NIST SP 800-82](https://csrc.nist.gov/pubs/sp/800/82/r3/final)** ·
  Operational technology security. Not space specific and entirely applicable
  to a ground segment.
- **[ITU](https://www.itu.int/)** · Spectrum allocation and orbital
  coordination. You will not read it end to end; know that it is why
  frequencies are a matter of public record.

## Threat frameworks

- **[SPARTA](https://sparta.aerospace.org/)** · Space Attack Research and
  Tactic Analysis, from The Aerospace Corporation. Tactics and techniques
  specific to spacecraft, in the shape of ATT&CK, with countermeasures beside
  them. Learn to cite it. **[start here]**
- **[MITRE ATT&CK for ICS](https://attack.mitre.org/matrices/ics/)** · A ground
  segment is closer to an industrial control system than to a web application,
  and this matrix maps well onto it.
- **[ESA Space Shield](https://spaceshield.esa.int/)** · The European Space
  Agency's threat framework for space missions.

## Open source flight and ground software

Install these. Reading about a mission control system is not the same as
sending a packet into one.

- **[NASA core Flight System](https://github.com/nasa/cFS)** · Real flight
  software, open source. The message bus, the apps, the services.
- **[Yamcs](https://yamcs.org/)** · Open source mission control, used on real
  missions. Runs on a laptop. **[start here]**
- **[OpenC3 COSMOS](https://github.com/OpenC3/cosmos)** · Open source command
  and control for embedded and space systems. Also the subject of a case study
  in [chapter 9](09-case-studies.md).
- **[NASA OpenMCT](https://github.com/nasa/openmct)** · Telemetry
  visualisation framework.
- **[NOS3](https://github.com/nasa/nos3)** · NASA Operational Simulator for
  Small Satellites. A simulated spacecraft you can run.
- **[CryptoLib](https://github.com/nasa/CryptoLib)** · An open implementation
  of SDLS. The best way to read how link authentication actually works, and
  the subject of the other case study.
- **[libcsp](https://github.com/libcsp/libcsp)** · CubeSat Space Protocol, the
  small network stack many CubeSats use internally.
- **[OpenSatKit](https://github.com/OpenSatKit/OpenSatKit)** · A bundle of cFS
  with ground tools, useful for seeing the pieces together.

## Radio software

- **[GNU Radio](https://www.gnuradio.org/)** · Build a signal processing chain
  block by block. The deep end, and worth reaching eventually.
- **[gr-satellites](https://github.com/daniestevez/gr-satellites)** · Decoders
  for a very large number of real satellites, by Daniel Estévez, whose blog is
  also worth following.
- **[SatDump](https://github.com/SatDump/SatDump)** · Decodes weather and other
  common downlinks with far less setup. **[start here]**
- **[SDR++](https://github.com/AlexandreRouma/SDRPlusPlus)** · A clean,
  cross-platform receiver front end.
- **[Gpredict](http://gpredict.oz9aec.net/)** · Pass prediction and antenna
  tracking from orbital elements.
- **[SatNOGS](https://satnogs.org/)** · A worldwide network of volunteer
  receive-only ground stations that publishes its observations. See real
  signals today, with no hardware. **[start here]**
- **[RTL-SDR blog](https://www.rtl-sdr.com/)** · The practical reference for
  the thirty dollar receiver and most of what can be done with it.

## Orbital data

- **[CelesTrak](https://celestrak.org/)** · Orbital elements for most tracked
  objects, plus some of the clearest explanations of orbital mechanics on the
  internet.
- **[Space-Track](https://www.space-track.org/)** · The official catalogue.
  Free account required.
- **[N2YO](https://www.n2yo.com/)** · Quick tracking in a browser, useful for
  a sanity check.

## Communities and events

- **[Aerospace Village](https://www.aerospacevillage.org/)** · The community
  that runs aviation and space security content at the large conferences.
  Their [YouTube channel](https://www.youtube.com/@AerospaceVillage) is an
  archive of talks. **[start here]**
- **[Hack-A-Sat](https://hackasat.com/)** · The competition described in
  [chapter 9](09-case-studies.md).
- **[Hack-A-Sat library](https://github.com/deptofdefense/hack-a-sat-library)**
  · Reference material and past challenge content. Legal practice.
- **[HackSpaceCon](https://www.hackspacecon.com/)** · Conference with a space
  security track.
- **[Space ISAC](https://s-isac.org/)** · Information sharing and analysis
  centre for the space sector. Where operators compare notes.
- **[DC506](https://dc506.org/)** · A DEF CON group with aerospace interest.

## Incidents and advisories

- **CVE-2026-79954** · SDLS security association selection in NASA CryptoLib.
  Discussed in [chapter 9](09-case-studies.md). Look it up on the
  [NVD](https://nvd.nist.gov/) and follow through to the project advisory.
- **CVE-2026-92167**, advisory **GHSA-g7jg-9chv-jq9j** · Telemetry parsing
  memory disclosure in OpenC3 COSMOS, fixed in 7.4.0. The advisory is in the
  [project's security tab](https://github.com/OpenC3/cosmos/security/advisories).
- **AcidRain and the KA-SAT incident** · Search for SentinelOne's published
  analysis of the wiper, and the public attribution statements from May 2022.
  The best documented attack on satellite infrastructure to date.

## Other collections

Credit where it is due. These overlap with this guide and each is better than
it at something.

- **[awesome-space](https://github.com/orbitalindex/awesome-space)** · The
  broad space software list. Not security focused, and far wider.
- **[awesome-space-security](https://github.com/Peco602/awesome-space-security)**
  · A security focused list, heavier on links and lighter on explanation.
- **[spacesecurity.info](https://www.spacesecurity.info/)** · News and
  resources on space security.
- **[NASA CubeSat 101](https://www.nasa.gov/)** · A free primer on building and
  flying a CubeSat. Not a security document, and the best short explanation of
  how a small mission actually comes together.

---

Something missing, or something here now wrong? See
[CONTRIBUTING.md](../CONTRIBUTING.md).

Previous: [Getting started](11-getting-started.md) · Back to the [index](../README.md)
