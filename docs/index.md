# @deckyard/statsd

StatsD™ metrics client.

Add it with `jvc add @deckyard/statsd` and import it with `import "@deckyard/statsd/" as statsd;`. Emit `metric:value|type` lines to a
StatsD / Datadog™ / Telegraf™ agent over UDP. This is the **push** counterpart to
a pull-based scrape: it is **fire-and-forget** (UDP, no reply, no error when no
agent is listening), so a metric costs one datagram and never blocks the
program. Needs the default `jennifer` binary (`net`).

```jennifer
import "@deckyard/statsd/" as statsd;

def c as statsd.Client init statsd.clientWith("127.0.0.1:8125", "web");
statsd.increment($c, "requests");        # web.requests:1|c
statsd.timing($c, "response", 42);       # web.response:42|ms
statsd.gauge($c, "queue.depth", 7);      # web.queue.depth:7|g
statsd.close($c);
```

Runnable: [`examples/push.j`](https://github.com/deckyard/deck-statsd/blob/main/examples/push.j).

## Guides

| Page | What it covers |
|---|---|
| [Client](client.md) | the sending socket, the agent address and a metric prefix |
| [Metrics](metrics.md) | the six metric types, sample rates, DogStatsD tags and float values |
| [Batching](batching.md) | several metrics in as few datagrams as possible |
| [Scope](scope.md) | what the deck covers and leaves out |

## Trademarks

Datadog™ is a trademark of Datadog, Inc. Telegraf™ is a trademark of
InfluxData Inc. DogStatsD™ and other product and company names may be
trademarks of their respective owners. They are used only to identify the
products this deck works with. This deck is an independent project, not
affiliated with, sponsored or endorsed by Datadog, Inc. or InfluxData Inc.
