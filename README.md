vte
===

[![Crates.io Version](https://img.shields.io/crates/v/vte-with-sixel.svg)](https://crates.io/crates/vte-with-sixel/)

**NOTE:** These changes are [rejected][1] by upstream, so this is a personal
fork for maintaining a sixel interface. Assume no guarantees as this might
become an abandonware.

**NOTE:** This library has no relation to GNU's [vte-with-sixel][2]. It's just
an unfortunate name coincidence I realized after I published this crate.

[1]: https://github.com/alacritty/vte/pull/183
[2]: https://packages.guix.gnu.org/packages/vte-with-sixel/0.73.92/

Parser for implementing virtual terminal emulators in Rust.

The parser is implemented according to [Paul Williams' ANSI parser state
machine]. The state machine doesn't assign meaning to the parsed data and is
thus not itself sufficient for writing a terminal emulator. Instead, it is
expected that an implementation of the `Perform` trait which does something
useful with the parsed data. The `Parser` handles the book keeping, and the
`Perform` gets to simply handle actions.

See the [docs] for more info.

[Paul Williams' ANSI parser state machine]: https://vt100.net/emu/dec_ansi_parser
[docs]: https://docs.rs/crate/vte/
