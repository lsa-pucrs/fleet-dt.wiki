# Benchmarks

`make bench` runs the campaign; `make report` assembles
[`docs/RESULTS.md`](https://github.com/lsa-pucrs/fleet-dt/blob/master/docs/RESULTS.md). Each benchmark writes a text
report, a CSV series and an SVG chart with the paper's figure as a dashed
rule.

| Benchmark | Measures |
|---|---|
| `bench_regulator` | the bandwidth regulator |
| `bench_bandwidth` | one boat, raw and regulated, beside slide 13, and the link budget of Section V-A |
| `bench_scale` | CPU per DTI as the fleet grows |
| `bench_latency`, `bench_jitter` | delivery time and its deviation |
| `bench_webots_cpu` | the WeBots sweep of slide 14 |

## Reading a line

A benchmark times the machine that runs it, and Section V timed a different
one. Each comparison prints the value measured here, the published figure,
and a tag:

- `[matches paper]`: the measurement lands on the published figure.
- `[matches slides]`: it lands on a figure of the ICECS 2026 talk, named by slide.
- `[this host]`: the value belongs to the machine that ran it.
- `[external system]`: the quantity belongs to a system this repository connects to.
