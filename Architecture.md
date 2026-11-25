# Architecture

Section III of the paper. One tick is 125 ms (`FDT_TICK_NS`).

```mermaid
flowchart LR
    subgraph BOAT["Vessel i"]
        AP["Ardupilot / NAVIO2"]
        BB["Boat broker + regulator"]
        AP -- "fleet/&lt;v&gt;/raw/&lt;sensor&gt;" --> BB
    end
    subgraph GROUND["Ground station"]
        GB["Ground broker"]
        RX["fdt_rx_t → Iᵢᵗ"]
        TW["Twin i: δ, π"]
        S["Coordinator S"]
        DB[("fdt_db_t")]
        GB --> RX --> TW
        TW -- "Bᵢᵗ" --> S
        S -- "cᵗ, gᵢᵗ" --> TW
        TW --> DB
    end
    BB -- "fleet/+/lsdt/#" --> GB
    GB -- "fleet/+/goal, fleet/+/act" --> BB
    BB -- "Aᵢᵗ, RC override" --> AP
```

## One tick

1. The autopilot publishes every sample on `fleet/<v>/raw/<sensor>`.
2. `fdt_relay_t`, an MQTT client of the boat broker, runs one regulated
   stage per vessel. It holds the newest sample of each sensor and, at the
   tick edge, publishes one message per sensor on `fleet/<v>/lsdt/<sensor>`.
3. The bridge carries `fleet/+/lsdt/#` to the ground. Raw samples stay on
   the boat.
4. `fdt_rx_t` rebuilds `Iᵗ` from the sensor messages and counts partial,
   double and stale updates.
5. The twin runs δ (or δᵉ over its window) and π.
6. The coordinator `S` reads the `Bᵗ` store, computes `cᵗ` and distributes
   `gᵗ` in the same step.
7. `Aᵗ` goes back down the bridge as an RC channel override.

## Components

| Paper | Implementation |
|---|---|
| MQTT clients and brokers | `fdt_transport_t` |
| brokers in bridge mode | [`config/mosquitto/`](https://github.com/lsa-pucrs/fleet-dt/blob/master/config/mosquitto) |
| bandwidth regulators | `fdt_reg_t`, `fdt_regpub_t`, `fdt_relay_t` |
| LSDT / HSDT | MQTT small packets / `fdt_rtsp_t`, off MQTT |
| DTE with parallel simulations | `fdt_dte_t`, `fdt_dte_start_parallel` |
| database of Fig. 4 | `fdt_db_t` |

The complete table: [`docs/paper-to-code.md`](https://github.com/lsa-pucrs/fleet-dt/blob/master/docs/paper-to-code.md#section-iii-the-architecture).
