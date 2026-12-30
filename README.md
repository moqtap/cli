# moqtap CLI

Debug Media over QUIC (MoQ) from the terminal. The moqtap CLI sits between your
app and a relay and shows you every message, or connects to a relay itself to
see what it offers.

This repository holds the downloads and the example scenario files. The CLI's
source code is not public.

## Install

See [Get the moqtap CLI](https://moqtap.com/getting-started/cli/) for macOS,
Linux and Windows. The binaries are on the
[Releases](https://github.com/moqtap/cli/releases) page, with a `SHA256SUMS` file
to check them against.

## What you can do with it

Put a browser tab on a bad network. With the
[WebTransport Inspector](https://moqtap.com/products/browser-extension)
extension installed, start the CLI and pick Offline, 3G or 4G in the panel's
Impairment menu:

```sh
moqtap intercept --bridge
```

Watch the traffic between your app and a relay, and record it:

```sh
moqtap intercept -u quic://relay.example.com:4443 -o session.moqtrace
```

Then connect your app to `127.0.0.1:4443` instead of the relay. The CLI prints
the address when it starts.

Ask a relay which MoQ draft it speaks:

```sh
moqtap peek quic://relay.example.com:4443
```

It supports MoQ Transport drafts 07 to 23.

All of the above is free and needs no account. Running
[network scenario files](examples/scenarios) needs a
[paid plan](https://moqtap.com/pricing/#cli).

## Help

- [Command reference](https://moqtap.com/reference/cli/)
- [Impairing a browser tab](https://moqtap.com/guides/impairing-a-browser-tab/)
- [Report a problem](https://github.com/moqtap/cli/issues)

## Licence

The CLI is proprietary: see [LICENSE](LICENSE). The example scenarios are under
[MIT-0](examples/scenarios/LICENSE), so you can copy and change them without
keeping a notice.
