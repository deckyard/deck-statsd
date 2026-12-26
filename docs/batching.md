# Batching

`Batch` packs several metrics into as few UDP datagrams as possible (the StatsD
multi-metric packet, lines separated by `\n`): `flush` fills each datagram up to
1432 bytes, the size that crosses Ethernet without fragmentation, and splits
between lines. It is a value-semantic builder:
each `add*` verb returns a fresh `Batch` with the line appended, and `flush`
sends the whole packet through a client. The prefix is captured from the client
at `batch` time.

```jennifer
def b as statsd.Batch init statsd.batch($c);
$b = statsd.addCount($b, "hits", 3);    # web.hits:3|c
$b = statsd.addGauge($b, "queue", 7);   # web.queue:7|g
$b = statsd.addIncrement($b, "errors"); # web.errors:1|c
statsd.flush($c, $b);                   # one datagram, three lines
```

| Call | Returns | |
| ---- | ------- | - |
| `statsd.batch(c)` | `Batch` | start an empty accumulator, capturing the client prefix |
| `statsd.addCount(b, name, value)` | `Batch` | append `name:value\|c` |
| `statsd.addIncrement(b, name)` | `Batch` | append `name:1\|c` |
| `statsd.addDecrement(b, name)` | `Batch` | append `name:-1\|c` |
| `statsd.addGauge(b, name, value)` | `Batch` | append `name:value\|g` |
| `statsd.addTiming(b, name, ms)` | `Batch` | append `name:ms\|ms` |
| `statsd.addSet(b, name, value)` | `Batch` | append `name:value\|s` |
| `statsd.flush(c, b)` | | send all lines, in datagrams of at most 1432 bytes (an empty batch sends nothing) |

Each line is individually validated as it is added, so a batched packet can no
more forge an extra metric than a single-metric send. Each `add*` copies the
batch it is given (Jennifer passes values, not references), so building one
costs time growing with the square of its length: flush every few hundred
metrics rather than collecting thousands.
