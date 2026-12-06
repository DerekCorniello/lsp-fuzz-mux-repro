# enums_and_match

Store data in an enum variant and read it with a match.

A Mux enum is a tagged union: each variant can hold its own typed fields.
`match` destructures them, and the compiler checks exhaustiveness - add a
variant and every match that forgot it stops building, which is the point.

Two instances of the same variant compare equal when their payloads match.
The program uses enums as set members and map keys.

```bash
mux run main.mux
```
