# Contributing

Corrections are the most useful thing you can send. This guide is written by
one person who learned the field from the outside, so if you work in it and
something here is wrong, say so and it gets fixed.

## What belongs here

- **Corrections.** A wrong figure, an outdated standard number, a link that
  died. Open an issue or a pull request; both are fine.
- **Primary sources.** A standard, a paper, an advisory, an incident report.
  Primary sources are worth more than blog posts that summarise them.
- **Clarity.** If a paragraph assumes something it never explained, that is a
  bug. Say which paragraph.
- **Translations.** The licence allows them. Open an issue first so two people
  do not translate the same chapter.

## What does not belong here

- **Anything that is not public.** No internal documents, no leaked material,
  no export-controlled technical data.
- **Working exploits or attack tooling.** This guide explains how classes of
  failure work. It does not ship anything that points at a real system.
- **Operational detail about a third party's systems.** Frequencies, schedules,
  credentials or configuration belonging to somebody else's spacecraft, ground
  station or network, whether or not it is easy to find.
- **Commercial material.** No course content, no paid labs, no product pages.
  This stays usable by anyone without buying anything.
- **Link dumps.** Every entry in the reading list says what it is and why it is
  there. An entry without that line is noise to the reader who needs it most.

## House style

- Write for somebody who has never seen this before. Expand every acronym the
  first time it appears in a chapter.
- An example before a definition.
- Name the real protocol, the real tool, the real standard number. Vague
  wording is what makes a guide useless.
- No "crucial", "vital", "robust", "cutting-edge" or "ever-evolving". If a
  sentence survives with the adjective removed, remove it.
- Keep a chapter under about a thousand words. If it will not fit, it is two
  chapters.

## Reporting a vulnerability

If something in this repository is wrong in a way that could get a reader into
trouble, such as a technique described without its legal context, raise it as a
normal issue. If you have found a real vulnerability in somebody's spacecraft
or ground system, this repository is not where it goes: report it to the vendor
or operator, and read chapter 10 first.
