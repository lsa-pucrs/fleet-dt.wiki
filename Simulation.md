# Simulation

`adapters/webots/` is a WeBots project: the world of Section III with its
fluid node, the TILAPIA hulls, and the controller that runs δ at the
simulation tick.

```bash
export WEBOTS_HOME=/usr/local/webots
make webots
webots adapters/webots/worlds/jundia_fleet.wbt
```

## Fleet scale

`make webots-worlds` generates worlds with 5 to 60 hulls from
`jundia_fleet.wbt`. `bench_webots_cpu` sweeps 0 to 60 boats as slide 14 of
the ICECS 2026 talk does: one core, rendering off, the injector's CPU
subtracted. The report is `results/webots_cpu.txt`; the README carries the
latest run beside the slide figures.

## Checked without the SDK

`tests/test_world.c` checks the world against the controller with or
without WeBots: the DEF names resolve, the meshes exist, one node is the
coordinator, and the 125 ms frame divides into whole physics steps.

Details: [`adapters/webots/README.md`](https://github.com/lsa-pucrs/fleet-dt/blob/master/adapters/webots/README.md).
