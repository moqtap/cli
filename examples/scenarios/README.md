# Example scenarios

A scenario file describes a bad network, so you can give your player the same
trouble every time. Start from one of these, then check it and run it:

```sh
moqtap scenario check lte-link.json
moqtap intercept -u quic://relay.example.com:4443 --scenario lte-link.json
```

`scenario check` is free. Running a file needs the
[plan](https://moqtap.com/pricing/#cli) shown beside it.

| File | What it does | Plan |
|------|--------------|------|
| `lte-link.json` | Behaves like an LTE connection. The smallest possible scenario. | Pro |
| `recover-mid-run.json` | Starts on a lossy network and switches to a clean one after 30 seconds. | Pro |
| `relay-leg-only.json` | Gives only the connection to the relay a slower starting estimate and tighter data limits. | Pro |
| `drop-first-object-of-every-group.json` | Drops the first object of every group, which is usually the keyframe. | Business |
| `bandwidth-ceiling.json` | Slows media to 3 Mbit/s. Anything held for two seconds is sent anyway. | Business |
| `every-top-level-key.json` | Uses every section of the format, for reference. | Business |

`rate_bps` and `burst_bytes` under `shaping` are in bytes, so 3 Mbit/s is
written as `375000`.

The [scenario file reference](https://moqtap.com/reference/scenario-files/)
explains every field.

These files are under [MIT-0](LICENSE): copy and change them freely.
