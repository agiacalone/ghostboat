---
title: Teaching notes
---

# Teaching notes

*The source is published with 1.0. Until then, play-testers receive it with each build, and the excerpts in these notes are the code itself, copied exactly.*

Ghost Boat's source ships with every release, so a student can read the code that runs the game. The teaching notes are worked examples from that source. Each note takes one part of the game, names the idea behind it in physics, mathematics or computing, and walks through the code that carries the idea out.

The notes:

- [Operating systems in the game](operating-systems.md): a map of the game's systems to the operating-systems ideas each one shows, from the power board's scheduling to the datalink's lack of a global clock. Computing: operating systems.
- [The `CONN>` order parser](parser.md): how a typed order such as `come to 045` becomes a value the game can carry out. It covers the parser's design, ambiguity, errors and tests, then a grammar in BNF, a finite automaton for its words and two parse trees, and ends with exercises. Computing: compilers.

## How to read a note

Read a note with the code open beside it. Each excerpt names its file and line numbers, and the excerpt is copied exactly from that file. Open the file at those lines and read the code around them too. The comments in the code often say why a line is there.

The line numbers are those of the source the note was written against. If your copy is newer, search for the quoted lines instead. A play-test bundle carries these notes in `teaching/`; the source they cite is the `.zip` published beside each release.

Each note ends with exercises against the real code. Change the code, run the tests with `cargo test`, and play the game to see the change. The tests show what the code promises; if one fails after your change, it tells you which promise you broke.
