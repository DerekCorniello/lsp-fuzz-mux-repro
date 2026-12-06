# sql_memory

The program opens SQLite in memory. It binds parameters when writing rows
and decodes query results into typed values. It passes errors to the caller
with `use`. You can run it offline and compare the output across runs.

```bash
mux run main.mux
```
