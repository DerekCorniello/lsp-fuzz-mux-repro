# csv_to_json

Read a CSV file and emit each row as a JSON object.

The example uses `std.fs`, `std.data.csv`, and `std.data.json`. Reading,
parsing, and serializing each
return a `result`, and `use` keeps the happy path flat while propagating errors
to the enclosing function. Local `is_err`/`error`/`value` inspection handles
the one place where the program needs to choose its own message.

The program creates the CSV it reads and deletes it before exiting.

```bash
mux run main.mux
```
