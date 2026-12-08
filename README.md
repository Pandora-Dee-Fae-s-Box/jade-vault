# jade-vault (fork)

Fork of [lucky-edgelord/jade-vault](https://github.com/lucky-edgelord/jade-vault), maintained by Pandora Dee Fae for #OneMoment / Pandora-Dee-Fae-s-Box integrations.

## Why this fork

This fork exists primarily to reuse and evolve the **Jade Vector bridge** (`jade-vector/`) as the Vector transport layer for the **Vector Monero Tipbot** and other Pandora-Dee-Fae-s-Box bots.

The bridge wraps Vector's official `vector-agent` (an MCP server on stdio) and serves it over HTTP with a bearer token, making it easy for any Node.js/TypeScript service to send and receive Vector messages without reimplementing the Vector protocol.

## What we use

- `jade-vector/jade_vector_bridge.py` — HTTP bridge for `vector-agent`.
- `jade-vector/patch_vector_agent.py` — patches `vector-agent` with extra tools (`send_message`, `react`, `send_typing`, `edit_message`, `delete_message`, `send_file_bytes`, `download_attachment`, `get_new_events`).

## Related

- [vector-xmr-tipbot](https://github.com/Pandora-Dee-Fae-s-Box/vector-xmr-tipbot) — Monero tipbot that consumes this bridge.
- Upstream: [lucky-edgelord/jade-vault](https://github.com/lucky-edgelord/jade-vault)

## License

Same as upstream. See `LICENSE`.
