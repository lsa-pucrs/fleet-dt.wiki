# The Model

Section IV of the paper, equations (1) to (6).

| Eq | Content | Implementation |
|---|---|---|
| (1) | the matrices `Bᵢᵗ`, `Iᵢᵗ`, `Aᵢᵗ` | `fdt_state_t`, `fdt_input_t`, `fdt_actuation_t` |
| (2) | `Bᵢᵗ = δ(Bᵢᵗ⁻¹, Iᵢᵗ⁻¹, gᵢᵗ⁻¹)`, `Aᵢᵗ = π(Bᵢᵗ, gᵢᵗ)` | `fdt_twin_step` with `n == 1` |
| (3) | δᵉ over the `n` most recent states | `fdt_twin_step`, `fdt_window_at` |
| (4) | the fleet `Fᵗ` and its context `cᵗ` | `fdt_fleet_t` |
| (5) | the fleet transition Δ | `fdt_fleet_step` |
| (6) | Δᵉ over [Fᵗ⁻¹; Fᵗ⁻ⁿ] | `fdt_fleet_step`, `fdt_coord_set_ctx_window` |

## Fixed by assertion

Three figures of Section IV are static assertions, not measurements:

- `sizeof(fdt_state_t) == 48`
- `fdt_queue_bytes(d) == 48 * d`
- 23040 bytes per minute at 8 Hz

## Estimation

`fdt_predict` estimates x̂ₖ₊d = f(xₖ, …, xₖ₋ₙ₊₁) from the window, a
least-squares polynomial per field of `Bᵗ`. `fdt_kf_t` is the operator's
Kalman filter of Section V-A.

Every symbol, with its file: [`docs/paper-to-code.md`](https://github.com/lsa-pucrs/fleet-dt/blob/master/docs/paper-to-code.md).
