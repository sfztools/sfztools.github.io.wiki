The table is created from a YAML [data file], cross referenced with the [sfzformat data file].

In order to add new opcodes to it, they should be inserted in one of two sections:
- `categories` if a new sfizz extension
- `opcodes` if documented in the sfzformat database

The new opcode status will need to be specified by adding a key-value pair:
- `support: "new"` if complete in `develop` branch (🆕)
- `support: "wip"` if unfinished work (🚧)

[data file]:           https://github.com/sfztools/sfztools.github.io/blob/master/_data/sfizz/support.yml
[sfzformat data file]: https://github.com/sfztools/sfztools.github.io/blob/master/_data/sfz/syntax.yml