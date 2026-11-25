# Getting Started

## Requirements

`gcc`, `make` and glibc. The pacer calls POSIX.1-2008 `clock_nanosleep`
with `TIMER_ABSTIME`, which Apple libc does not provide, so Linux is the
supported host.

## Build and test

```bash
git clone https://github.com/lsa-pucrs/fleet-dt.git
cd fleet-dt
make
```

`make` builds the library, runs every test, builds the examples, runs the
benchmark campaign and regenerates the report. Each target on its own:

| Target | What it does |
|---|---|
| `make lib` | `libfleetdt.a`, with `-std=c18 -Werror -pedantic-errors` |
| `make test` | one suite per module; each published figure is asserted |
| `make examples` | `examples/daemon` and `examples/two_paths` |
| `make bench` | the measurement campaign; writes `results/` |
| `make report` | the claim map check and `docs/RESULTS.md` |
| `make syntax` | type-checks the SDK adapters against stub headers |

## Run an example

```bash
./examples/daemon
```

Two boats step at 125 ms for 40 frames under a coordinator that computes
`cᵗ` and distributes `gᵗ`. Expect `overruns=0` and `feasible=1`.
[`examples/README.md`](https://github.com/lsa-pucrs/fleet-dt/blob/master/examples/README.md) explains both programs.

## Optional toolchains

| Target | Needs |
|---|---|
| `make mqtt-test` | a `mosquitto` broker on `PATH` |
| `make webots` | `WEBOTS_HOME` pointing at WeBots R2025a |

Both skip with a notice when the toolchain is absent. See [[Simulation]] and
[[MQTT and Ardupilot]].
