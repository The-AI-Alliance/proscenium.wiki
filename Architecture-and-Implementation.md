## Design

```text
      +------------------------------------------------------------------------------+
      |                             Domain-Specific Demos                            |
      +------------------------------------------------------------------------------+
      |                              Patterns / Scripts                              |
      +------------------------------------------------------------------------------+
      |                        Async IO & Actors (Aspirationally)                    |
      +------------+--+------------+--+--------------+--+-------+--+-------+--+------+
VERBS |   Invoke   |  |  Complete  |  |   Remember   |  | Chunk |  | Parse |  | Load |
      +------------+  +------------+  +--------------+  +-------+  +-------+  +------+
      | APIs,      |  |  Inference |  | DB, RAM, ... |  | ...   |  | ...   |  | ...  |
      | Libraries, |  |  Providers |  +--------------+  +-------+  +-------+  +------+
      | ...        |  +------------+
      +------------+  |    LLMs    |
                      +------------+
```

## Implementations

Verbs/Subsystem are currently implemented by:

- Complete (Inference)
  - [AI Suite](https://github.com/andrewyng/aisuite)
- Invoke (Functions)
  - [Gofannon](https://github.com/The-AI-Alliance/gofannon)
- Remember
  - RAM: local module [`proscenium.remember`](./proscenium/verbs/remember.py)

There is also an example of using [Thespian](https://thespianpy.com/) actors.
