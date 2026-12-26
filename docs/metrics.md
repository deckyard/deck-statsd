# Metrics

| Call | Wire line | Type |
| ---- | --------- | ---- |
| `statsd.count(c, name, value)` | `name:value\|c` | counter delta (`value` may be negative) |
| `statsd.increment(c, name)` | `name:1\|c` | counter +1 |
| `statsd.decrement(c, name)` | `name:-1\|c` | counter -1 |
| `statsd.gauge(c, name, value)` | `name:value\|g` | absolute gauge; a negative one is `name:0\|g` then `name:value\|g`, in one datagram |
| `statsd.timing(c, name, ms)` | `name:ms\|ms` | timer, milliseconds |
| `statsd.set(c, name, value)` | `name:value\|s` | unique-member set (agent counts distinct values) |

All six are fire-and-forget: they format one line, send one datagram, and
return. `count` / `increment` / `decrement` adjust a counter; `gauge` sets an
absolute value; `timing` records a duration the agent aggregates into
percentiles, and a negative one is a `statsd` error; `set` records a distinct member (e.g. a user id) the agent counts
uniquely. The base verbs take integer counter / gauge values and string `set`
members; the extensions below add sample rates, tags, float values, and
batching.

## Sample rates

A `|@rate` suffix tells the agent this metric was emitted from only a fraction
of the events, so it scales the received value back up by `1/rate`. Emit it from
a `*Rate` verb; a `rate` of `1.0` (or any value `>= 1`) samples everything and
sends no suffix. The client does **not** sample: call the verb for the sampled
events only (one in ten for `0.1`), or the agent counts ten times too many. A
rate of 0 or less is a `statsd` error.

| Call | Wire line |
| ---- | --------- |
| `statsd.countRate(c, name, value, rate)` | `name:value\|c\|@rate` |
| `statsd.timingRate(c, name, ms, rate)` | `name:ms\|ms\|@rate` |

```jennifer
statsd.countRate($c, "hits", 1, 0.1);       # web.hits:1|c|@0.1
statsd.timingRate($c, "response", 42, 0.5); # web.response:42|ms|@0.5
```

The rate is formatted compactly (`0.1`, not `0.100000`), without an exponent.

## Tags (DogStatsD)

The Datadog `|#key:value,key2:value2` extension attaches dimensions to a metric.
Pass a `map of string to string` (rendered in insertion order) to a `*Tagged`
verb; the tag suffix comes last on the line, after any sample rate.

| Call | Wire line |
| ---- | --------- |
| `statsd.countTagged(c, name, value, tags)` | `name:value\|c\|#k:v,...` |
| `statsd.incrementTagged(c, name, tags)` | `name:1\|c\|#k:v,...` |
| `statsd.decrementTagged(c, name, tags)` | `name:-1\|c\|#k:v,...` |
| `statsd.gaugeTagged(c, name, value, tags)` | `name:value\|g\|#k:v,...` |
| `statsd.timingTagged(c, name, ms, tags)` | `name:ms\|ms\|#k:v,...` |
| `statsd.setTagged(c, name, value, tags)` | `name:value\|s\|#k:v,...` |

```jennifer
def tags as map of string to string init {"env": "prod", "host": "h1"};
statsd.countTagged($c, "hits", 1, $tags);  # web.hits:1|c|#env:prod,host:h1
```

Tag keys and values are control-character validated on the wire line just like
the metric name, so a tag carrying a newline, `|`, or `,` (which would forge an
extra metric or tag) is a `statsd` error. An empty key is an error;
an empty value sends the bare key (`|#canary`), which DogStatsD™ reads as a tag
without a value.

## Float values

StatsD also accepts fractional counter / gauge values (e.g. a load average).

| Call | Wire line |
| ---- | --------- |
| `statsd.countFloat(c, name, value)` | `name:value\|c` |
| `statsd.gaugeFloat(c, name, value)` | `name:value\|g` |

```jennifer
statsd.gaugeFloat($c, "load", 3.5);        # web.load:3.5|g
```

The float is formatted compactly (no trailing padding).
