# Client

```jennifer
export def struct Client {
    socket as net.UDPSocket,   # the sending socket
    address as string,         # the agent "host:port"
    prefix as string           # a metric-name namespace ("" for none)
};
```

A `Client` bundles the sending socket, the agent address, and an optional
metric-name **prefix**. Value-copies share the underlying socket (the usual
handle carve-out to value semantics), so copying a `Client` is safe and cheap.
The prefix is joined to every metric name with a `.` separator, so prefix `web`
and metric `hits` send `web.hits`; an empty prefix sends the bare name.

| Call | Returns | |
| ---- | ------- | - |
| `statsd.client(host)` | `Client` | connect to `host:8125` (the default port), no prefix |
| `statsd.clientWith(address, prefix)` | `Client` | connect to a full `host:port` with a metric-name prefix |
| `statsd.close(c)` | | close the sending socket |
