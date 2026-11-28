# Operating systems in the game

Ghost Boat is an operating system with a hull around it. Each row below pairs a system in the game with the operating-systems idea it shows.

Three terms first. **TMA** (target motion analysis) is working out where a contact is and how it moves from bearings alone. **FIFO** (first in, first out) is a queue served in the order its jobs arrived. **IPC** (inter-process communication) is how separate programs pass data to each other.

| Game system | Operating-systems idea |
|---|---|
| The power board: a finite power budget, a priority order that decides who starves first, and templates (Standard Running, Rig for Quiet, Battle Stations) | Scheduling and resource allocation; priorities and starvation; scheduling policies |
| Night orders: `call me on torpedo`, what drops time to x1 and what pauses; torpedoes, hits and the end can't be lowered | Interrupts and interrupt priorities; maskable and non-maskable interrupts; preemption |
| The conn: every order goes through the crew, acknowledged, queued and done after a reaction time | The shell and system calls; latency; the kernel does it, not the user |
| Damage control: one job at a time in an order the captain sets; parties stood down for quiet while faults grow | Job queues and scheduling; deferring work has a cost; starvation |
| Broken gauges: a gauge reads dead, stuck or wrong, and the captain cross-checks it with the crew or another gauge | Faulty devices and drivers; failure detection; redundancy |
| Light-speed delay and the datalink: every reading is stale, ships share samples late, nobody has a global present | Distributed systems; message passing and IPC; no global clock |
| The solution (TMA): an estimate built from noisy bearings, graded POOR, FAIR, GOOD | State estimation under uncertainty; consistency of a view built from partial information |
| Saves, autosaves and the iron save; records written through a temporary file | Persistence; atomic writes (`write_atomic`, in `crates/tui/src/saves.rs`); crash consistency |
| A torpedo room's crew loading one tube at a time (`room_free_at`, in `crates/sim/src/world.rs`), the wheel on the tube in work and `wait` on the rest | A single worker serving a FIFO queue; visible queue state |
| The conn's parser (`conn.rs`): `parse(line) -> Result<Order, String>` turns a typed order into a typed value (the `Order` enum) or a plain reason it can't. It splits on whitespace, matches the verb, takes short forms and the navies' wording (`hdg`, `all ahead two thirds`, `helm to 045`), and never touches the game, so every order is tested alone. See [the parser note](parser.md). | The shell's command line: tokenising and parsing; a command as data before it runs; separating parsing from execution; errors as values; why a pure function is easy to test |

Possible uses: a lecture example per row, a lab that reads one system's code (`power.rs`, `night.rs`, `damage.rs`, all in `crates/sim/src`), or a discussion of why the game makes each trade-off the way it does.

**The long view.** Ghost Boat is an operating system and a simulation at heart, and it is meant for the long haul, past 1.0. Rust was chosen partly because it makes good operating-systems code, so the game's systems double as teaching material for systems programming.
