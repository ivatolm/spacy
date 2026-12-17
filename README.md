# spacy

I built spacy in 2022 to run Python plugins across a network of Rust nodes. A command-line client can submit a Python script, send events to the running plugin, and read its replies. Plugins can also read and update shared key-value state.

The project explores how to add application logic to a running system without rebuilding the Rust node. Each plugin runs in a separate Python process and communicates with the node over TCP.

> **Experimental software.** The node executes Python source received from clients without sandboxing it. Use only trusted code in an isolated test environment. The server also attempts to discover peers on the network.

## How an event travels through the system

1. The client reads a script from `plugins/` and sends its source and a plugin name to the node.
2. The plugin manager starts a Python process and waits for it to connect back to the node.
3. The client sends an event addressed to the plugin by name. The plugin manager routes it to the corresponding process.
4. The plugin can reply to the client or request an operation on shared state through the Python API.

The system uses two communication mechanisms. Rust threads exchange events through MPSC channels. Across TCP connections, the same events are encoded as length-delimited Protocol Buffers messages so the receiver can distinguish consecutive messages in a byte stream.

## Source guide

| Component | Responsibility |
| --- | --- |
| [Event loop](spacy/src/main.rs) | Routes events between the server, node logic, and plugin manager. |
| [Server](spacy/src/server.rs) | Manages TCP connections to clients and peers using `select`. |
| [Node](spacy/src/node.rs) | Tracks shared state, pending transactions, and approvals from peers. |
| [Plugin manager](spacy/src/plugin_man.rs) | Starts and stops Python processes and tracks their connections. |
| [Python API](spacy_plugin/src/lib.rs) | Exposes Rust functionality to Python plugins through PyO3. |
| [Client](spacy_client/src/main.rs) | Provides the interactive command prompt. |
| [Event codec](common/src/event.rs) | Encodes and decodes messages defined in the [Protobuf schema](common/src/protobuf/event.proto). |

## Client commands

| Command | Action |
| --- | --- |
| `new_plugin` | Load a file from the client's local `plugins/` directory and assign it a name. |
| `list` | Request the list of registered plugins. |
| `new_event` | Send an integer event kind and a payload to a named plugin. |
| `remove_plugin` | Remove a plugin by name. |

For example, if a plugin named `demo` expects two fields for event kind `1001`, the interactive input looks like this:

```text
: new_event
Plugin name: demo
Event kind: 1001
Event data: hello%world
```

The client splits the payload at each `%` and sends two byte arrays, one containing `hello` and the other `world`. The plugin defines what the fields mean.

## Build notes

The Cargo workspace contains four crates. Building the Rust components requires a Rust toolchain with Cargo and the Protocol Buffers compiler (`protoc`). The plugin API also requires Python 3 and its development headers.

```sh
cargo build -p spacy -p spacy_client
cargo build -p spacy_plugin
```

The second command builds a native extension. It does not install it into Python. The Python interpreter used by the plugin manager must be able to import `spacy_plugin`.

Several dependencies use wildcard versions. Compatibility with current Rust and PyO3 releases has not been verified.

## Known limitations

- Plugin startup waits for a connection without a timeout. A script that exits before connecting can block the plugin manager.
- The client uses the first IPv4 address returned by the interface helper and a fixed TCP port (`32000`).
- The shared state lives in memory. The prototype makes no durability guarantees.
