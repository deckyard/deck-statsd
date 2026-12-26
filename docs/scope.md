# Scope

- **Fire-and-forget only.** A lost or unheard UDP datagram is silent - there is no delivery confirmation and no error when the agent is
  down. Use it for metrics, not for data you must not lose.
- **One datagram per verb (except `Batch`).** The single-metric verbs each send
  their own datagram; use a `Batch` to coalesce several metrics into one packet.
- **Checked input.** A metric name or prefix is letters, digits, `_`, `-` and
  `.`-separated segments, none empty; a value holds no control character, `:`
  or `|`. `clientWith` checks the address and resolves a host name once. A bad
  name, value, tag, rate, address or prefix is a `statsd` error, so no caller
  data can forge a metric. A host name that does not resolve is `net`'s
  `net.NetError` (kind `"net"`, `op` `"lookup"`), passed on as it is.

## See also

- [net.md](https://jennifer-lang.dev/libraries/net.html) - the UDP surface (`listenUDP` / `sendTo`) the
  client is built on.
- [modules/index.md](https://jennifer-lang.dev/modules/index.html) - the module catalog and import rules.
