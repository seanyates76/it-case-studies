# Gaming GPU Performance Investigation & Hardware Upgrade

**Status:** Replacement installed; post-upgrade benchmarks pending · **Focus:** PC hardware, GPU diagnostics, thermal observations, frame-time stability

## Summary

A gaming PC used for high-refresh competitive play exhibited intermittent frame drops rather than simply a low maximum frame rate. I investigated GPU utilization and operating temperatures, evaluated upgrade options, and installed a replacement graphics card. The next step is to quantify whether the intervention improved sustained performance and frame-time consistency.

## Environment and symptoms

- Target: consistent performance on a 240 Hz display, including low-settings competitive gaming workloads.
- Observed during prior testing: GPU utilization near saturation and temperature reaching approximately 82°C.
- Reported symptom: intermittent frame drops during gameplay.
- Exact installed and removed component models should be confirmed against the hardware inventory before publication as specifications.

## Investigation

GPU saturation was consistent with a graphics-side performance constraint during observed workloads. Elevated temperature was an additional diagnostic variable, but 82°C alone does not establish thermal throttling. CPU constraints, clock behavior and frame pacing remain relevant alternative explanations. Multi-GPU options were considered and ruled out on motherboard compatibility grounds; a single-card replacement was selected.

## Intervention

Installed the replacement GPU on November 30, 2026. Hardware compatibility and replacement planning preceded the installation. Post-install driver state and controlled gameplay measurements remain to be documented.

## Validation plan

Compare the same game, scene or replay, settings, resolution and FPS cap where practical. Capture average FPS, 1% lows, frame-time spikes, GPU utilization, GPU core/hotspot temperatures, clock speeds, power and CPU per-core load. Record test duration and driver version. If no comparable pre-upgrade log exists, label new measurements as a post-upgrade baseline rather than claiming a quantified improvement.

| Metric | Prior observation | Post-upgrade |
|---|---|---|
| GPU utilization | Near saturation | Pending |
| GPU core temperature | Up to approximately 82°C | Pending |
| Frame stability | Reported intermittent drops | Pending |
| Average FPS / 1% lows | Comparable numeric log not available in current notes | Pending |

## Next steps

Confirm component models, verify drivers, collect gameplay measurements and report whether frame drops have improved. Do not attribute the original drops to thermal throttling without corroborating clock or limit-reason evidence.
