# Contributing to Emu198x

Thanks for taking a look. Emu198x builds cycle-accurate retro emulators in Rust;
help is welcome, especially from people who know a machine's hardware quirks
first-hand.

This file applies to every repo in the [emu198x](https://github.com/emu198x)
org. The main one is [`emu198x`](https://github.com/emu198x/emu198x).

## Read the rules first

The emulator has **binding architectural constraints** — the clock model, the
pin-level CPU/bus interface (no `Bus` trait, no callbacks), half-cycle signals,
and more. Read [`RULES.md`](https://github.com/emu198x/emu198x/blob/main/RULES.md)
before writing code. Suggestions that contradict it will be sent back to it.

## Build and check

```sh
cargo build
cargo test
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
```

All must pass. The workspace forbids `unsafe` and denies `dbg!`/`.unwrap()` in
committed code; keep library code panic-free and return errors instead.

## The accuracy bar

Accuracy is the whole point, so correctness regressions are the bugs that matter
most:

- Validate against the standard suites — Tom Harte SingleStepTests (6502 / Z80 /
  68000), ZEXDOC/ZEXALL, Klaus Dormann's 6502 functional tests, Wolfgang
  Lorenz, mooneye, and the others wired into CI. **Don't regress them.**
- A correctness fix should come with the test vector that pins the behaviour.
- Hardware facts come with provenance — cite the published source by name
  (title, publisher or author, year, and page or section).
- Record a hardware finding beside the code it describes:
  - **Unresolved** — an issue on the emulator's tracker, plus a line under
    Uncertainties in that chip's README linking to it.
  - **Settled** — the test that pins it, with the source named in its header.
    Where sources disagree, add a README line saying which one the crate
    follows.
  - **Too long for either** — a file in the chip repository's `notes/`
    folder, linked from its README.
  - **Changes how the emulator is built** — a decision record in the
    emulator's
    [`decisions/`](https://github.com/emu198x/emu198x/tree/main/decisions).

## The chip and peripheral repos

Most repos in the org hold one chip, CPU or peripheral as its own crate, such
as [`commodore-paula-8364`](https://github.com/emu198x/commodore-paula-8364).
They are published to crates.io and usable without the emulator, so a fix there
helps other projects too.

- Say which source shows the hardware behaviour: a datasheet or manual page, a
  figure number, or a test on real hardware. A reference emulator that agrees
  is a useful cross-check, not the source.
- Add a test that fails without your change.
- The emulator picks up each release of a chip crate within a day and runs its
  own tests against it, so you do not need to build the emulator yourself.

## Commits and PRs

- Use **conventional-commit** prefixes (`feat:`, `fix:`, `chore:`…) on the PR
  title and on every commit: we rebase-merge, so each commit lands on `main`.
  release-plz reads them to bump the version and write the CHANGELOG.
- Clear subjects describing the effect; explain the *why* in the body.
- One concern per PR; fill in the PR checklist.
- Commit with an email address GitHub knows for your account, so the commits
  link to you. Your GitHub `noreply` address works if you keep yours private.
- CI on your first pull request waits for a maintainer to approve the run.
  That is GitHub's default for new contributors, not a judgement on the change.
- If you used an AI assistant, say so in the PR. It is welcome; we want to know
  what was checked by a person.

Release notes thank outside contributors by name, with a link to the pull
request.

## Reporting issues

Use the issue templates — a **bug report** (please name the system and include
the ROM/disk/tape or test vector, plus expected vs actual behaviour) or a
**feature request**.

Every Emu198x repository shares one issue tracker, in
[`emu198x`](https://github.com/emu198x/emu198x/issues). The chip and
peripheral repositories have issues switched off, so report a problem with one
of those crates there too and name the crate in the form.
