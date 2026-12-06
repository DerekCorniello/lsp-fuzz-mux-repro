# stream_interfaces

Use generic `Readable`, `Writable`, and `Seek` capability bounds with concrete
in-memory `Reader` and `Writer` handles. The program reads a fixed number of bytes, writes to a buffer in memory, and
changes its position in that buffer. It runs offline with the same output each time.

```bash
mux run main.mux
```
