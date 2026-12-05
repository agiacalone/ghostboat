---
title: About
---

# About

*Out of uniform: who builds Ghost Boat, and the key he signs his work with.*

## Anthony Giacalone

I'm Anthony Giacalone. I've played sub-sims since *Gato* on my uncle's IBM PC XT, around 1987: *Silent Service* on the Apple II, *Silent Service II* on DOS for years, and *Silent Hunter 4* with Fall of the Rising Sun, to name a few. By day I lecture in computer science at Cal State Long Beach, where I teach operating systems and computer security. I'm also a ham radio operator, N6SH.

Ghost Boat is the game I always wanted to play: the submarine war moved into space, hard science fiction with one exception, the warp drive. You find the enemy by bearings alone, work out range, course and speed by target motion analysis, and fire on a GOOD solution. It runs in a terminal on Linux, macOS and Windows, and I'm its only developer. It is built the way a professional team builds software, with requirements, design documents, reviews and tests, and those documents are part of what it teaches.

Its companion is [Dog Watch](https://dog-watch.net), the card games the boat's crew play in the dog watches.

Write to me at [command@ghost-boat.net](mailto:command@ghost-boat.net). To volunteer as a play-tester, write to [recruitment@ghost-boat.net](mailto:recruitment@ghost-boat.net).

## The signing key

I sign my work with this OpenPGP key: the commits and release tags in the game's repositories, and the commits to this website, which GitHub shows as Verified. The oldest commits of Ghost Boat carry an earlier personal key of mine.

| Key | [anthony-giacalone-ghost-boat.asc](assets/keys/anthony-giacalone-ghost-boat.asc) |
| User ID | Anthony Giacalone (Ghost Boat) &lt;anthony@ghost-boat.net&gt; |
| Fingerprint | `48E7 0D30 E266 1E39 417F ED78  8077 14CC 06F7 408D` |
| Type | Ed25519, for signing only: it cannot encrypt, so write to me in ordinary mail |
| Valid until | 8 November 2028 |

Compare the fingerprint you import with the one above, character by character, before you trust it. This website's source is public, so you can check its signatures yourself:

```sh
curl -sO https://ghost-boat.com/assets/keys/anthony-giacalone-ghost-boat.asc
gpg --import anthony-giacalone-ghost-boat.asc
gpg --fingerprint anthony@ghost-boat.net
git clone https://github.com/agiacalone/ghostboat
git -C ghostboat log --show-signature -1
```

A commit I signed shows `Good signature from "Anthony Giacalone (Ghost Boat)"`. The play-test builds are not signed yet.
