# The `CONN>` order parser

The captain gives orders by typing them. Press `Enter` and the bottom line of the console becomes `CONN>`. Type `come to 045` and the boat turns. This note reads the code that turns that line of text into something the game can carry out. The code is in `crates/tui/src/conn.rs`. The manual lists the orders in section 3, under "The conn".

A **parser** is a program that reads text and works out its structure. A compiler's parser reads a program. This one reads a single order. It is small enough to read in an afternoon, and it shows most of the ideas of a compiler's front end in a plain form: words, rules, ambiguity, and errors.

## 1. Where the parser sits

### One function, one contract

The whole parser is one public function.

`crates/tui/src/conn.rs`, lines 1135 to 1136:

```rust
/// Parse one line from the conn.
pub fn parse(line: &str) -> Result<Order, String> {
```

The contract is in the type. A line of text goes in. Either an `Order` comes out, or a `String` that says why the line is not an order, in a sentence the captain can read.

`Order` is an `enum`: a type whose value is exactly one of a list of variants. It is declared at lines 27 to 382 and has about 160 variants, one per kind of order. Some carry values, such as `Heading(f64)` or `Steer(u32, Aspect)`.

The module's own comment says why the parser does nothing else.

`crates/tui/src/conn.rs`, lines 3 to 5:

```rust
//! This module only *parses*. It turns a line of text into an `Order`, or
//! explains why it can't. The app carries the order out. Keeping the two
//! apart means every command can be tested without a running game.
```

`parse` takes no game state as an argument. It cannot look at the boat, the contacts or the chart. That is why it can be tested with nothing but strings, as section 8 shows.

### The kernel and user space

The game is built in two crates. `crates/sim` is the simulation: it owns the true positions of every ship and the rules of physics. `crates/tui` is the front end: it draws the console and reads the keyboard. The project's design notes describe the simulation as a **kernel** and the front end as **user space**, in the operating-systems sense (see [Operating systems in the game](operating-systems.md)). A kernel owns the machine. User programs may not touch it directly. They ask it for things through **system calls**, a narrow, fixed set of entry points with typed arguments.

The parser lives in user space. `Order` is a front-end type: the `sim` crate never sees it. `App::execute` in `crates/tui/src/app.rs` parses the line once, then matches on the `Order` and calls `sim::World`, the simulation's interface. `Order::Heading(h)` becomes `self.world.order_heading(h)`, a call with one number (`crates/sim/src/world.rs`, line 3116). The string `"come to 045"` never reaches the simulation. This is the same division as a Unix shell and its kernel. The shell parses `ls -l /tmp`; the kernel receives a system call with an argument list, and never sees the command line as typed.

One step comes before `parse`. A line may hold several orders separated by `;`, and `App::execute` splits it and gives each part as if typed alone. A `log` line is the exception, so it keeps its semicolons.

## 2. What kind of parser it is

A **lexer** (or scanner) is the first stage of a compiler's front end. It cuts the input into **tokens**: the smallest meaningful pieces, each with a kind, such as *number*, *name* or *keyword*. A **grammar** is a set of rules that says which sequences of tokens are well formed. Each rule is called a **production**. The parser checks the tokens against the grammar and builds a result.

This parser is **hand-written**. It uses no parser generator and no parsing library; `crates/tui/Cargo.toml` lists none. It is **keyword-driven**: the first word of the line, the **verb**, decides which rule applies. Here is how it begins.

`crates/tui/src/conn.rs`, lines 1137 to 1147:

```rust
    let lower = line.trim().to_lowercase();
    // The wet navies' "all ahead slow": the "all" is optional.
    let lower = match lower.strip_prefix("all ") {
        Some(rest) if rest.trim_start().starts_with("ahead") => rest.trim_start().to_string(),
        _ => lower,
    };
    let mut words = lower.split_whitespace();
    let Some(verb) = words.next() else {
        return Err("No order given.".into());
    };
    let next = words.next();
```

There is **no separate lexer**. The line is trimmed, made lower case, and split on whitespace by `split_whitespace`. That call is the whole of the lexing.

The words it yields have no kind. Whether `s1` is a contact, whether `045` is a heading, whether `s` means starboard: the parser decides each of these later, in context, when a rule needs the word. Section 4 shows why that matters, and section 10 draws the decision as a small machine.

A few rules split a word further. `point 100,-50,20` splits on commas (line 1233), a ruler point `045/500` splits on `/` (line 915), and a time `02:00` splits on `:` (line 890). Each of these is a small lexer inside one rule.

After the split, the parser holds the verb, the word after it (`next`), and an iterator over the rest (`words`). The main body is one large `match` on the verb, from line 1190 to line 2128. Each arm handles one verb or a group of synonyms. Many arms carry a **guard**, an `if` condition after the pattern, that looks at the next word or two. Rust tries the arms of a `match` from top to bottom and takes the first that fits, so the order of the arms is part of the grammar.

Some phrases are parsed by helper functions: `put_off` (line 749), `station_on` (line 781), `call_me` (line 807), `launch` (line 840), `ruler_points` (line 929) and `fire_args` (line 2136). Each helper parses one part of an order, as each function of a **recursive-descent** parser parses one rule of the grammar. That is the shape of recursive descent, but nothing here recurses: no order contains another order, so the grammar has no recursive rules, and no helper calls itself.

The parser is **predictive**: it decides which rule to follow by looking ahead, and it does not back up and try another rule after reading words. Most decisions need the verb and a word or two after it. The ruler and `put` are the exceptions. Before the ruler reads any point, it checks the rest of the line for the word `to` (line 930), which decides whether a name may run to several words (`ruler us to old wreck to s2`). `put` checks the rest of the line for `beam` (line 752), which makes `put s1 on the port beam` mean 90°.

In one sentence: a hand-written, keyword-driven, predictive parser over whitespace-separated words, with one `match` on the verb, guards for lookahead, and helper functions in the style of recursive descent. The verbs live in that `match`, in code, not in a table of data.

## 3. Many phrasings, one order

A **synonym** here is a second word or phrase that produces the same `Order`. The parser accepts the words a real crew might use, and maps them all to one value. The simulation sees only the value.

`come to 045` and `helm 045` both give `Order::Heading(45.0)`, through different arms. In each, the word `to` is optional (line 1245 for `come`). The test at line 2420 pins `helm to 090` and `helm 090` as equal.

### The telegraph words

An engine-order telegraph is the dial a bridge uses to order engine speed in steps. The `ahead` arm accepts the modern steps and the older names.

`crates/tui/src/conn.rs`, lines 1268 to 1284:

```rust
        "ahead" => match next {
            // The navy's steps: one third, two thirds, standard and full
            // by quarters, and flank, which is full with the drive pushed
            // past its rating. Slow and half are the older names.
            Some("flank") => Order::Throttle(crate::app::FLANK),
            Some("full") => Order::Throttle(1.0),
            Some("standard" | "std") => Order::Throttle(0.75),
            Some("half" | "two-thirds" | "2/3") => Order::Throttle(0.5),
            Some("slow" | "one-third" | "1/3") => Order::Throttle(0.25),
            Some("one") if matches!(words.next(), Some("third")) => Order::Throttle(0.25),
            Some("two") if matches!(words.next(), Some("thirds")) => Order::Throttle(0.5),
            _ => {
                return Err(
                    "Ahead one third, two thirds, standard, full or flank?".into(),
                );
            }
        },
```

Rust's `|` inside a pattern lists alternatives, so `"half" | "two-thirds" | "2/3"` are three spellings of one step. `one third` is two words, so it needs a guard that reads the next word. The `all` of "all ahead full" is removed before the `match`, by the code quoted in section 2, so `all ahead full` and `ahead full` are the same line by the time the verb is read. `reverse` takes the same twelve spellings for its drive setting, or a percentage from 0 to 100.

### `clear baffles starboard`

The baffles are the arc astern that a boat's own sensors cannot hear. Clearing them means turning to listen there. After `clear baffles` or `clear the baffles`, the side may be said six ways or four.

`crates/tui/src/conn.rs`, lines 1842 to 1843:

```rust
                Some("starboard" | "stbd" | "sb" | "s" | "right" | "rt") => Order::Turn(90.0),
                Some("port" | "p" | "left" | "lt") => Order::Turn(-90.0),
```

Plain `clear baffles` gives `Order::OffBow(180.0, None)`, exactly what `reverse` alone gives. The drill name and the plain order are one order to the simulation. Note that the single letter `s` means starboard here. The same letter starts a contact (`s1`) and a bearing off the bow (`s090`). That is the next topic.

## 4. Ambiguity, and how it is resolved

A grammar is **ambiguous** if one input can be read in two ways. In a compiler, the classic case is the "dangling else": in `if a then if b then x else y`, the `else` could belong to either `if`. Here most ambiguities are **lexical**: one word fits two kinds of token. The parser settles each one with a fixed rule, and the first rule that fits wins.

### `s1` or `s090`

The rose, the bearing display, writes a bearing off the bow as `s090` (90° to starboard) or `p045` (45° to port). Contacts are named `s1`, `s2`, and so on. So after `helm`, the word `s100` could be contact 100 or a bearing 100° to starboard. Two functions settle it. The first says what a contact looks like anywhere.

`crates/tui/src/conn.rs`, lines 1018 to 1025:

```rust
/// A contact's designation: `s` and its number in digits, `s1` or `s12`.
/// `None` for any other word.
fn contact_word(w: &str) -> Option<u32> {
    let digits = w.strip_prefix('s')?;
    (!digits.is_empty() && digits.bytes().all(|b| b.is_ascii_digit()))
        .then(|| digits.parse().ok())
        .flatten()
}
```

The second narrows it after `helm` and `come`, by counting digits.

`crates/tui/src/conn.rs`, lines 998 to 1005:

```rust
/// A contact named after `helm` or `come to`: `s1`, `s12`. Three digits
/// are a bearing off the bow as the rose writes it (`s090`), so a
/// contact numbered 100 to 999 takes `steer s100` (Arya's note: `helm s1`
/// turned the bow one degree to starboard).
fn helm_contact(word: &str) -> Option<u32> {
    let digits = word.strip_prefix('s')?;
    contact_word(word).filter(|_| digits.len() != 3)
}
```

After `helm` or `come`, a word is a contact if it is `s` followed by digits only, and the number of digits is **not three**. So:

- `s1`, `s12`, and also `s05` and `s0`, are contacts. `helm s05` steers for contact S5, not 5° to starboard.
- `s090`, `s005` and `s100` are bearings off the bow.
- `s1000` is a contact again: four digits are not three. The test at line 2486 pins this.

This is a lexical decision because it depends only on the characters of one word. The comment's own history explains it: once, `helm s1` turned the bow one degree, which a captain did not expect.

The rule is checked before the main `match` (lines 1169 to 1183). It copies the iterator with `words.clone()`, so it can look at the next words without using them up. This is **lookahead** in its plainest form.

A contact numbered 100 to 999 cannot be named after `helm`. It takes `steer s100`, because `steer` never reads bearings off the bow. The bearing form takes `s` or `p`, but only `s` names a contact, so `helm p05` is 5° to port. The two letters are not symmetric.

Only words that fail `helm_contact` reach `off_bow`.

`crates/tui/src/conn.rs`, line 728:

```rust
fn off_bow(word: Option<&str>) -> Option<Result<f64, String>> {
```

The return type has three meanings, and each matters. `None` means "this word is not a bearing off the bow; try another reading". `Some(Err(..))` means "it is one, but it is wrong", such as `s181` or `s1x`. `Some(Ok(..))` is a bearing. The first lets the parser fall through to another rule. The second stops it, because a word that is plainly meant as a bearing off the bow should be refused, not reread as something else.

### A bare system name, and arm order

Before the main `match`, a bare system name asks for its setting (lines 1151 to 1155). So `helm` alone is a status report, and `helm 045` is a heading. The jammer is the exception: `jammer` alone launches a jammer drone, so only `jammer status` reports.

Time compression is typed as `x10` or `x3k`: an `x` and a number.

`crates/tui/src/conn.rs`, lines 1445 to 1447:

```rust
        v if v
            .strip_prefix('x')
            .is_some_and(|n| n.starts_with(|c: char| c.is_ascii_digit())) =>
```

`xpdr` (the transponder) and `xo` (the executive officer) also start with `x`. They are safe twice over: their arms come earlier in the `match`, and this guard takes only an `x` followed by a digit. Any other word that starts with `x`, such as `xyzzy`, is an unknown order.

### The second word decides

On the patrol chart, `drop in` leaves the chart for the tactical console. In a fight, `drop s1` takes a silent contact off the table. A guard on the first arm looks at the second word (line 1364); every other `drop` takes a contact. `intercept r1` and `intercept s1` are told apart the same way, by the first letter of the second word.

`gauss s1` fires at S1's solution, and `gauss s1 area` fires a burst into S1's area. There the third word decides, and only `area` or nothing may follow the contact (line 1978). Any other third word is refused, so a slip such as `gauss s1 aera` cannot quietly become the aimed burst.

### Tube or bearing: `fire 2 s1`, `fire 3 270`, `fire 045 +10`

After `fire`, a number may be a tube or a bearing.

`crates/tui/src/conn.rs`, lines 2144 to 2147:

```rust
    if let (Some(a), Some(b)) = (words.first(), words.get(1))
        && is_num(a)
        && (is_contact(b) || (is_num(b) && !signed(b)))
        && count == 1
```

Two leading items, the first a number, make the first a tube. The sign tells an elevation from a bearing: `fire 045 +10` is bearing 045, up 10°, while `fire 3 270` is tube 3, bearing 270.

The rule has a sharp edge. `fire 045 090` is read as tube 45, bearing 090. The parser cannot know how many tubes the boat has, so it accepts the order. Fire control in the simulation can, and refuses it: "No tube 45." The test `a_fire_order_refuses_a_tube_the_boat_does_not_have` (`crates/sim/src/world/fire_control_tests.rs`, line 277) pins that.

### Contact, number or name: `steer s1`, `steer 045` and `steer europa`

`steer`, `away` and `beam` take a contact, or a charted body or pencil note by name.

`crates/tui/src/conn.rs`, lines 1320 to 1327:

```rust
                // "steer 045": a number alone is never a contact.
                Some(w) if num(Some(w), "").is_ok() => {
                    let s = bare_contact(w).unwrap_or_else(|| "s1".into());
                    return Err(format!("A heading is helm {w}; a contact is {word} {s}."));
                }
                // "steer europa", "away old wreck": a body or a note.
                Some(w) if contact(next).is_err() => return Ok(place(w, words, aspect, word)),
                _ => Order::Steer(contact(next)?, aspect),
```

The rules run in order. A number is refused with a hint, because a captain who types `steer 045` almost certainly meant a heading: "A heading is helm 045; a contact is steer s45." A word that is not a contact is a name. Anything left is a contact.

`auto` is a different kind of case. `red` alone sets the boat's condition, but `auto` alone does not, because `auto` also belongs to `reactor`, `aux`, `air` and `radiators`. The test at line 2688 records the decision.

## 5. Errors: refuse, do not guess

Every path that is not an order returns `Err` with a sentence. Rust's `?` operator passes an error from a helper straight out of `parse`, so `num(next, "Right")?` either gives a number or ends the parse with the helper's message. An unknown verb reaches the last arm, which answers `Unknown order "dive". Try help.`

The parser refuses in many places where it could guess:

- `helm s1 +10` is refused (lines 1178 to 1179). The `+10` would be an elevation after a heading, but means nothing after a contact.
- `fire s1 speed 2 burn 30` is refused, because a speed sets the burn (lines 2213 to 2215).
- `thr 140` and `reverse 150` are refused: each is 0 to 100 percent, and both ranges are checked here, in the parser.

### Every word is used, or the order is refused

An order must use every word typed. `ping now`, `right 20 more` and `exec attack now` are all refused, and the answer names the first word the order did not use: `"now" is not part of that order.` A check at the very end of `parse` does this.

`crates/tui/src/conn.rs`, lines 668 to 680:

```rust
/// The words of an order end here: an order is refused, not guessed at,
/// when a word is left over that it did not use.
fn whole<'a>(order: Order, mut rest: impl Iterator<Item = &'a str>) -> Result<Order, String> {
    match rest.next() {
        None => Ok(order),
        Some(w) => Err(unused(w)),
    }
}

/// The complaint for a word an order does not use.
fn unused(word: &str) -> String {
    format!("{word:?} is not part of that order.")
}
```

The last line of `parse` is `whole(order, words)`. Each arm reads the words it needs from `words`, and whatever is left is refused. Orders of one word, such as `ping`, never read `next` at all. For them a list, `TAKES_NOTHING` (line 1103), is checked before the `match`.

Some orders end in the captain's own words, and those keep every word:

- `note`, `log` and `save` take the rest of the line as typed, and `name s3 the fat one` takes it as the contact's name.
- `classify`, `warp to`, `theme`, `help` and `repair` join every remaining word, so `repair life support` names one system.
- `helm`, `steer`, `away` and `beam` take a name of several words (`away the old wreck`), and so do `pencil`, `ruler` and `leg` between their `to`s.

These arms read the whole rest of the line, so nothing is left for `whole` to refuse. Orders that take a name of one word, such as `setup save mine`, `sheet attack` or `zone alpha 500`, refuse a word after it.

### Names are checked later

`helm io` parses to `Order::Place("io", ..)` whatever the chart holds, because the parser cannot see the chart. Whether anything is called `io` is checked later, by the app, which answers "Nothing charted or noted as "io", Captain." if nothing is.

A compiler works the same way. Its parser checks the form of a program. A later stage, **semantic analysis**, checks meaning, such as whether a name has been declared. It needs a **symbol table**, a record of the names in scope. Here the symbol table is the chart's bodies and the pencil notes, searched by `place_named` (`crates/tui/src/app/glass.rs`, line 118).

The split is deliberate. What the line alone can settle, the parser settles: the form of each word, ranges such as 0 to 100 percent, and words left over. What needs the game's state, the app or the simulation settles: names, tubes, fuel, and whether the boat can do it now.

### Why refuse

An order moves a boat. A wrong guess might turn the bow toward a hunter, light the drive when the captain wanted quiet, or fire a torpedo from the wrong tube. Each costs something that cannot be undone. A refusal costs one retyped line, and `↑` brings the line back to correct. When the cost of a wrong action is high and the cost of asking again is low, refusing is the right design.

## 6. Case, numbers and times

### Case-insensitivity

Line 1137 lower-cases the whole line, so `HELM 045`, `Helm 045` and `helm 045` are one order. Every literal in the `match` is lower case, and so is every character the helpers test, such as the `s` of a contact.

Some orders must keep the captain's own capitals: a note, a log line, a save name, and a contact's name. They slice the original `line` instead, as `line.trim()[4..]` does for `note` (line 1523). The slice counts bytes. It is safe because the only characters that lower-case to the letters of these verbs are those letters and their capitals, one byte each.

### `num`

Most numbers pass through one helper, which uses another.

`crates/tui/src/conn.rs`, lines 654 to 666:

```rust
/// A finite number, as Rust reads one. `inf`, `infinity` and `nan` are
/// refused, and so is a number too large for an `f64`, such as `1e400`,
/// which Rust reads as infinity.
fn finite(w: &str) -> Option<f64> {
    w.parse::<f64>().ok().filter(|x| x.is_finite())
}

/// A number, or a readable complaint. A trailing `%` or `°` is dropped.
fn num(word: Option<&str>, what: &str) -> Result<f64, String> {
    let w = word.ok_or_else(|| format!("{what} needs a number."))?;
    finite(w.trim_end_matches('%').trim_end_matches('°'))
        .ok_or_else(|| format!("{w:?} is not a number."))
}
```

Its edge cases:

- A missing word gives "`what` needs a number", so the message names the order: `right` alone gives "Right needs a number."
- Trailing `%` and `°` signs are removed, so `thr 40%` and `come 90°` work.
- The rest goes to Rust's `f64` parser. It accepts a sign (`+045`, `-45`) and an exponent (`1e2` is 100).
- Rust's parser also accepts the words `inf`, `infinity` and `nan`, in any case, and reads a number too large for an `f64`, such as `1e400`, as infinity. `finite` refuses all of these, so `right nan` and `speed inf` are refused. A heading of "not a number" would otherwise reach the simulation.
- The error quotes the word as typed: `helm 4x5` gives `"4x5" is not a number.`

The orders that read numbers their own way use `finite` too: `fire`, `track`, `seeker`, the power of the jammer and of ECCM, and a carrier's time.

### Contacts

`contact` takes `s` and digits, nothing else. A number is refused, with the contact it might have meant: `hail 3` and `hail +3` both give `... is not a contact. A contact takes its s: s3.` After `steer`, `away` and `beam`, a number gets the heading hint of section 4 instead. `ss1` and `s+3` are refused, and so is a contact number above 4,294,967,295, the largest `u32`.

### Times

`hours` reads a clock time for `call me at`: two or three parts, with an optional `t+` in front. Its last lines do the checking.

`crates/tui/src/conn.rs`, lines 898 to 903:

```rust
    if m >= 60 || s >= 60 {
        return Err(bad());
    }
    h.checked_mul(3_600)
        .and_then(|t| t.checked_add(m * 60 + s))
        .ok_or_else(bad)
```

Minutes and seconds must be under 60, so `call me at 02:75` is refused. `checked_mul` and `checked_add` return `None` instead of a wrong answer when a result is too large for a `u64`, so an hour count above about 5.1 × 10¹⁵ is refused. Unchecked, it would wrap round to a small number in a release build and stop the program in a debug build.

`span` reads a length of time for `step` and `lop`: a whole number with `s`, `m` or `h`, or a bare number of minutes, above zero. It checks its multiplication the same way, and `step 1.5m` is refused because the number must be whole. `time_factor` reads a time compression: one `x` at most, a `k` suffix for thousands, and only a value on the allowed list, so `x3` is refused with the list of rates.

## 7. `help` and `help_for`

`help fire` lists only the orders that start with `fire`, and then the manual's rows for them. The lookup is in `help_for`, at lines 558 to 603. It runs in up to three passes, and stops at the first that finds anything.

1. Each line of `HELP` is split on ` | ` into forms. A form matches if it starts with the topic's words, compared whole. So `help clear baffles` finds `clear baffles starboard`, and `help fire` does not find `confirm fire`.
2. A form matches if it starts with the topic's words, the last of them cut short (`starts_with_cut_words`, line 544). So `help fir` finds the `fire` orders, and nothing else.
3. A form matches if it **contains** the topic as text. This is how `help baffles` finds the `clear baffles` orders.

Then `help_for` reads the manual itself, `crate::manual::SOURCE`, which is `docs/manual.md` compiled into the program. It takes each table row that starts with `` | ` ``, pulls out the code spans of the first cell, and keeps the rows whose orders match. That part of the answer is read from the manual, so it cannot drift from it. If nothing matches, it returns an empty list.

## 8. The tests that pin the grammar

The tests at the end of `conn.rs` (from line 2317) are the grammar's specification in executable form. Each one says what a line must parse to, or that it must be refused. One to read:

`crates/tui/src/conn.rs`, lines 2477 to 2491:

```rust
    fn helm_s1_is_a_contact_and_helm_s090_is_off_the_bow() {
        for (line, n) in [
            ("helm s1", 1),
            ("HELM S12", 12),
            ("come to s3", 3),
            ("hdg s2", 2),
        ] {
            assert_eq!(parse(line), Ok(Order::Steer(n, Aspect::Toward)), "{line}");
        }
        assert_eq!(parse("helm s1000"), Ok(Order::Steer(1000, Aspect::Toward)));
        assert_eq!(parse("helm s005"), Ok(Order::OffBow(5.0, None)));
        assert_eq!(parse("helm s090"), Ok(Order::OffBow(90.0, None)));
        assert_eq!(parse("helm p1"), Ok(Order::OffBow(-1.0, None)));
        assert!(parse("helm s1 +10").is_err());
    }
```

This test covers the digit rule from both sides: one, two and four digits are contacts, three are a bearing, and `p1` is a bearing because only `s` names contacts. Another, `complaints_are_readable` (line 2986), pins the error messages word for word, so a change to a message is a deliberate change.

Others worth reading:

- `orders_relative_to_a_target` (line 2508): the `put` phrases in the navy's words, such as `put s1 on the starboard bow 30`.
- `numbers_are_finite` (line 3259): the number readers' edges.
- `a_word_an_order_does_not_use_is_refused` (line 3333): leftover words are refused, and free text keeps every word.

A second set of tests, in `crates/tui/src/manual.rs`, ties the parser to the documents. `every_order_in_the_manual_parses` (line 1511) takes every example order from the first column of the manual's order tables and checks that `parse` accepts it. `every_order_help_lists_parses` (line 1546) does the same for the `HELP` table. These tests check that a form is accepted, not what it becomes, but they mean the manual's order tables cannot list an order the conn refuses.

Run the parser's tests with `cargo test -p tui conn`.

## 9. A grammar in BNF

A compiler course writes the grammar down before writing the parser. **BNF** (Backus–Naur form) is the usual notation. A production has a name on the left, `::=`, and on the right what the name may stand for. Below, words in double quotes are literal words. `|` separates alternatives. Square brackets mark an optional part and parentheses group alternatives; those are the extensions known as EBNF.

The grammar below covers one subset: **the drive and turn orders** `ahead`, `thr` and `throttle`, `stop`, `cut` and `all stop`, `right`, `rt`, `left` and `lt`, `reverse`, `clear baffles`, and `come`. It describes exactly the lines `parse` accepts with one of these verbs. It does not describe what each line means.

The grammar reads **words**: what remains after the steps of section 2. The `[ "all" ]` in `<ahead>` stands for the removal of `all` there, which needs a space character after `all`; with a tab, `parse` refuses the line.

```
<line>     ::= <ahead> | <throttle> | <stop> | <turn>
             | <reverse> | <baffles> | <come>

<ahead>    ::= [ "all" ] "ahead" <step>
<step>     ::= "flank" | "full" | "standard" | "std"
             | "half" | "two-thirds" | "2/3" | "two" "thirds"
             | "slow" | "one-third" | "1/3" | "one" "third"

<throttle> ::= ( "thr" | "throttle" ) <number>
<stop>     ::= "stop" | "cut" | "all" "stop"
<turn>     ::= ( "right" | "rt" | "left" | "lt" ) <number>

<reverse>  ::= "reverse" [ <step> | <number> ]

<baffles>  ::= "clear" [ "the" ] "baffles" [ <side> ]
<side>     ::= "starboard" | "stbd" | "sb" | "s" | "right" | "rt"
             | "port" | "p" | "left" | "lt"

<come>     ::= "come" [ "to" ] <target>
<target>   ::= <contact-word> | "cse" | "course"
             | <off-bow-word> | <number>
```

Nothing may follow the end of a production. `ahead full now` and `clear baffles port now` are refused by the `whole` check of section 5, and `come s1 now` by the contact rule of section 4. `reverse` and `ahead` take the same twelve `<step>` spellings, and `reverse` adds a number.

Four words are **token classes**, defined by the characters of one word, not by grammar rules. A lexer specification would define them, in this order of priority:

| Class | A word is in it when | Code |
|---|---|---|
| `<contact-word>` | `s` and then ASCII digits only, of any count but three, with a value that fits a `u32` | `helm_contact`, line 1002 |
| `<off-bow-word>` | not a `<contact-word>`; `s` or `p`, then text that starts with an ASCII digit, is a `<number>`, and is at most 180 | `off_bow`, line 728 |
| `<number>` | after removing trailing `%` signs, then trailing `°` signs, Rust's `f64` parser accepts it and the value is finite | `num`, line 662 |
| `<word>` | any word | `split_whitespace`, line 1143 |

Two checks fall outside BNF, because they test a value, not a form. A `<number>` after `thr`, `throttle` or `reverse` must lie from 0 to 100 inclusive. An `<off-bow-word>` over 180 is refused rather than reread. A grammar with checks like these is often written as an **attribute grammar**, which attaches values and conditions to productions.

`<come>` is the only rule where the class of a word changes the result. `come to s1`, `come to s090` and `come to 045` have the same shape and three meanings. The priority order of the classes, not the grammar, decides.

## 10. The word classes as a finite automaton

Deciding which class a word is in is a separate job from splitting the line, and a small one. The classes are **regular languages**: sets of strings that a regular expression can describe. Any regular language can be recognised by a **deterministic finite automaton** (DFA).

A DFA is a set of **states**, one of them the start, and a **transition** for every state and every input character, saying which state comes next. It reads a word one character at a time, never looks back, and ends in one state. Each state is marked with the class of a word that ends in it; a state with a class is called **accepting**.

The DFA below classifies one word into the four classes of section 9, as `come` and `come to` decide them. Case-folding happens first: line 1137 lowers the whole line, so the DFA never sees `S` or `P`.

It reads six classes of character: `s`, `p`, a digit `D`, a point `.`, a sign `±` (`+` or `-`), and `other` (anything else). Its number part is simplified: it leaves out an exponent (`1e2`, `s1e2`) and a trailing `%` or `°` (`045°`, `s090°`), which the code accepts.

```mermaid
stateDiagram-v2
  direction LR
  state "q0 start" as q0
  state "S0 word" as S0
  state "S1 contact" as S1
  state "S2 contact" as S2
  state "S3 off-bow" as S3
  state "S4 contact" as S4
  state "P0 word" as P0
  state "P1 off-bow" as P1
  state "B off-bow" as B
  state "N number" as N
  state "F number" as F
  state "G word" as G
  state "Dt word" as Dt
  [*] --> q0
  q0 --> S0 : s
  q0 --> P0 : p
  q0 --> N : D
  q0 --> Dt : .
  q0 --> G : ±
  S0 --> S1 : D
  S1 --> S2 : D
  S2 --> S3 : D
  S3 --> S4 : D
  S4 --> S4 : D
  S1 --> B : .
  S2 --> B : .
  S3 --> B : .
  S4 --> B : .
  P0 --> P1 : D
  P1 --> P1 : D
  P1 --> B : .
  B --> B : D
  N --> N : D
  N --> F : .
  F --> F : D
  G --> N : D
  G --> Dt : .
  Dt --> F : D
```

The diagram leaves out one state to stay readable: every character with no arrow drawn goes to `W`, "any other word", which accepts and stays in `W` on every character. The table gives every transition. `q0` alone is not accepting, and it never ends a word, because a word has at least one character.

| State | `s` | `p` | `D` | `.` | `±` | other | Accepts as |
|---|---|---|---|---|---|---|---|
| q0 | S0 | P0 | N | Dt | G | W | (not accepting) |
| S0 | W | W | S1 | W | W | W | word |
| S1 | W | W | S2 | B | W | W | contact |
| S2 | W | W | S3 | B | W | W | contact |
| S3 | W | W | S4 | B | W | W | off-bow |
| S4 | W | W | S4 | B | W | W | contact |
| P0 | W | W | P1 | W | W | W | word |
| P1 | W | W | P1 | B | W | W | off-bow |
| B | W | W | B | W | W | W | off-bow |
| N | W | W | N | F | W | W | number |
| F | W | W | F | W | W | W | number |
| G | W | W | N | Dt | W | W | word |
| Dt | W | W | F | W | W | W | word |
| W | W | W | W | W | W | W | word |

The machine has 14 states, and it is minimal: no two states have the same class and lead to the same classes on every input. For example, `S1` and `S4` are both contacts on a digit, but two more digits take `S1` to `S3`, a bearing, and keep `S4` in `S4`, a contact. The test `the_word_classes_match_the_dfa` (line 3543) keeps this table and the code in step: it checks the two against each other on every word of up to five characters over `s`, `p`, `0`, `1`, `.`, `+`, `-`, `x` and `a`.

**The `s1` and `s100` rule is the accepting states.** The path `q0`, `S0`, `S1`, `S2`, `S3`, `S4` counts the digits after `s`. One or two digits stop in a contact state, three stop in `S3`, the one bearing state on that path, and four or more stop in `S4`, a contact again. That is all `helm_contact`'s `digits.len() != 3` says. After `p` there is no count: `P1` is a bearing whatever the number of digits. A point after the digits (`s1.5`) leaves the contact states for `B`, because `helm_contact` takes digits only, and `off_bow` then reads `1.5` as a number.

The code has a fifth outcome that the table does not show: a word that looks like a bearing off the bow but is malformed. `s1.2.3`, `p1+2` and `s1-` end in `W` here. In the code, `off_bow` claims any word of `s` or `p` and a digit, and refuses it with `Some(Err)`. After `come` both refuse the word. After `helm` the difference matters: a `W` word that starts with a letter is a place name, but `helm s1x` is refused. For every other word made only of `s`, `p`, digits, `.`, `+` and `-`, the table gives the class the code gives, apart from the value checks below.

What a DFA cannot capture here is the **value** of a word. The code makes three checks after the class is known:

- a `<contact-word>` must fit a `u32`, so `s99999999999` is refused, not a contact;
- an `<off-bow-word>` must be at most 180, so `s181` and `p1000` are refused;
- a `<number>` must be finite, so a string of 400 digits, which Rust reads as infinity, is refused.

The first two limits are regular in principle, since a bound on a number can be spelt out digit by digit, but the machine would need many more states. The code reads the value instead, which is shorter and clearer. Two more decisions depend on more than one word, so they are grammar, not lexing: `helm s1 +10` is refused only because a word follows the contact, and `drop in` and `drop s1` are told apart by the second word.

## 11. Parse trees, and the tree the parser never builds

A **parse tree**, or **concrete syntax tree**, shows how a grammar derives one input. Each inner node is a production's name, and the leaves, read left to right, are the input's words. Here are the trees for two orders from the BNF subset.

`all ahead two thirds`, which the code turns into `Order::Throttle(0.5)`:

```
<line>
└── <ahead>
    ├── "all"
    ├── "ahead"
    └── <step>
        ├── "two"
        └── "thirds"
```

`clear the baffles starboard`, which the code turns into `Order::Turn(90.0)`:

```
<line>
└── <baffles>
    ├── "clear"
    ├── "the"
    ├── "baffles"
    └── <side>
        └── "starboard"
```

An **abstract syntax tree** (AST) keeps only what the meaning needs. Words that only shape the sentence, such as `all` and `the`, are dropped. The words that carry meaning become the node itself: the verb chooses its kind, and the rest gives its values. `ahead` and `two thirds` become `Throttle(0.5)`; `clear baffles` and `starboard` become `Turn(90.0)`. The `Order` enum is the AST type of this language, and each of its values is a tree of one node.

The parser never builds the concrete tree. Each arm reads its words and constructs the `Order` at once. This is **syntax-directed translation**: the work for each production happens as the production is recognised, with no tree in between. In the first example, the code never even sees `all`: the line was rewritten before the verb was read.

That is enough here for three reasons:

- The language has no nesting. No order contains another, so there is nothing for a tree to organise.
- Nothing reads the tree afterwards. A compiler keeps its tree for type checking, optimisation and code generation, but an order has one later step, carrying it out, and that step needs only the `Order`.
- Every error is reported where it is found, in a sentence, so there is no need to keep the tree to point at a place later.

## Exercises

1. **Add a synonym.** Make `clear baffles stb` turn to starboard. Change the starboard line of the `clear baffles` arm (line 1842), and add the word to the `assert_eq!` loop at lines 2824 to 2830. Then decide: should `put s1 stb 30` work too? That is a separate list, in `put_off` at line 759. Should the manual mention the new word?
2. **Add a phrasing.** `come right 20` and `come left 15` are refused today: `num("right")` fails. Make them give `Order::Turn(20.0)` and `Order::Turn(-15.0)`. Decide where the new check goes in the `come` arm, and make sure `come to s1`, `come to s090` and `come to 045` still pass their tests. Add the forms to `HELP` and to the manual's table; the tests in `manual.rs` will tell you if one does not parse.
3. **Pin an edge case.** `put_off` (line 749) drops the navy's filler words `on`, `the`, `bow`, `quarter`, `beam` and `dead` wherever they stand. So `put s1 starboard the 30` is accepted. Write a test that records this. Then decide whether the filler words should be accepted only in the navy's order (`on the starboard bow 30`), change the code if so, and see which tests change.
4. **Extend the grammar.** Write BNF for the `helm` orders: `helm 045`, `helm 045 +10`, `helm 045 mark 10`, `helm s090`, `helm s1`, `helm wpt2`, `helm io`, `helm quiet`, `helm cse`, and bare `helm`. Use the code from the bare-system check (line 1151) to the end of the `helm` arm (line 1227). You will need a new token class for waypoint words (`waypoint_number`, line 980) and a priority rule for names: a word that starts with a letter, is not taken by an earlier class, and is not a malformed bearing off the bow (section 10). Then add the new class to the DFA. Check every production against a test.
5. **Build an LL(1) parse table.** An **LL(1)** grammar can always choose its production from the next word alone. Rewrite the BNF of section 9 as plain BNF, without brackets, using ε for "nothing". Wherever two alternatives begin the same way, **left-factor** them: rewrite `A ::= x B | x C` as `A ::= x A'` and `A' ::= B | C`. Compute the **FIRST** set of each name and of each alternative (the words that can begin it), and the **FOLLOW** set of each name (the words that can come straight after it, with `$` for the end of the line). Then fill in the **LL(1) parse table**: one row per name, one column per word or token class, and in each cell the production to use. Check that no cell needs two productions. If none does, the grammar is LL(1), and a parser could be driven by the table alone, with a stack, instead of by hand-written code.

<details>
<summary>Answer key for exercise 5</summary>

As written, the grammar is not LL(1): the word `all` begins both `<ahead>` and `<stop>`. Left factoring moves `all` into a production of its own, `AfterAll` below. After that the next word always decides, because the four token classes cannot overlap: each word is put in the first class that takes it. The code meets the `all` conflict in its own way, by removing `all` before it reads the verb.

One left-factored form. A **terminal** is a symbol the grammar reads rather than defines: the literal words, in quotes, and the token classes `contact-word`, `off-bow-word` and `number`.

```
Line     ::= "all" AfterAll | "ahead" Step | "stop" | "cut"
           | Thr number | Turn number | "reverse" Rev
           | "clear" Clear | "come" Come
AfterAll ::= "ahead" Step | "stop"
Step     ::= "flank" | "full" | "standard" | "std" | "half"
           | "two-thirds" | "2/3" | "two" "thirds" | "slow"
           | "one-third" | "1/3" | "one" "third"
Thr      ::= "thr" | "throttle"
Turn     ::= "right" | "rt" | "left" | "lt"
Rev      ::= Step | number | ε
Clear    ::= "the" "baffles" OptSide | "baffles" OptSide
OptSide  ::= Side | ε
Side     ::= "starboard" | "stbd" | "sb" | "s" | "right" | "rt"
           | "port" | "p" | "left" | "lt"
Come     ::= "to" Target | Target
Target   ::= contact-word | "cse" | "course" | off-bow-word | number
```

FIRST of each alternative: an alternative that begins with a terminal has that terminal as its FIRST set. One that begins with a name has that name's FIRST set: `Thr number` has FIRST(Thr), `Turn number` has FIRST(Turn), Rev's `Step` has FIRST(Step), OptSide's `Side` has FIRST(Side), and Come's `Target` has FIRST(Target). An ε alternative has FIRST {ε}, and its row is filled from the name's FOLLOW set.

FIRST of each name:

| Name | FIRST |
|---|---|
| Line | `all`, `ahead`, `stop`, `cut`, `thr`, `throttle`, `right`, `rt`, `left`, `lt`, `reverse`, `clear`, `come` |
| AfterAll | `ahead`, `stop` |
| Step | `flank`, `full`, `standard`, `std`, `half`, `two-thirds`, `2/3`, `two`, `slow`, `one-third`, `1/3`, `one` |
| Thr | `thr`, `throttle` |
| Turn | `right`, `rt`, `left`, `lt` |
| Rev | FIRST(Step), `number`, ε |
| Clear | `the`, `baffles` |
| OptSide | FIRST(Side), ε |
| Side | `starboard`, `stbd`, `sb`, `s`, `right`, `rt`, `port`, `p`, `left`, `lt` |
| Come | `to`, `contact-word`, `cse`, `course`, `off-bow-word`, `number` |
| Target | `contact-word`, `cse`, `course`, `off-bow-word`, `number` |

FOLLOW sets: FOLLOW(Thr) and FOLLOW(Turn) are both `number`. Every other name can only end the line, so its FOLLOW set is `$`: Line, AfterAll, Step, Rev, Clear, OptSide, Side, Come and Target.

No cell of the table needs two productions. Each name's alternatives begin with different terminals, and the two names that can be ε, Rev and OptSide, have FOLLOW sets (`$`) that no alternative begins with. `right`, `left`, `s` and `p` appear in both Turn and Side, but in different rows, so they never meet in one cell.

</details>
