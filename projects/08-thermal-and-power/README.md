# Project 08 — Thermal Maintenance and Power Baseline

**Status:** Initial overnight cooling measurements recorded. Sustained-load tests and power tuning are planned.

## Objective

Reduce mechanical-drive temperatures in a continuously used NAS, establish a defensible pre/post baseline, and investigate energy use without compromising reliability.

## Problem and methodology

The December configuration review found an original average HDD temperature of 45.5°C and peak of 54°C. The initial change was to increase factory fan speed and observe the difference. A planned maintenance window then replaced the chassis fans with six Noctua PWM fans, bypassed the original fan controller in favor of motherboard control, and installed the new SSD.

Fans were left at full speed for the initial test. Pool health, physical drive recognition, network link and container health were checked after restarting. The subsequent app migration changes workload, so temperature comparisons are labeled with their measurement window rather than presented as a controlled benchmark.

## Recorded thermal checkpoints

| Configuration | Average HDD temperature | Recorded peak |
|---|---:|---:|
| Original factory fan baseline | 45.5°C | 54°C |
| Factory fans on high | 41.5°C | 44°C |
| Immediately before replacement | 40.8°C | 42°C |
| Initial Noctua overnight observation | 30.7°C | Not separately recorded |
| Mixed 24h period including maintenance | 31.2°C | Pre-upgrade highs included |

The first overnight average was **10.1°C below the immediate pre-replacement average** and **14.8°C below the original baseline**. Individual post-upgrade observations ranged from about 28°C to 34°C. Those readings cover a different window from the overnight average. Workload and ambient conditions varied, so I can’t attribute the entire difference to the fans.

![Observed HDD average temperature comparison](../../network-diagrams/thermal-comparison.svg)

The Samsung NVMe averaged about 32.4°C during the mixed reporting period, before the subsequent managed-app storage migration. The newer post-migration temperature baseline is still to be verified. Missing readings during maintenance are gaps, not zero-degree temperatures.

## Power-management audit

A preliminary Network UPS Tools (NUT) reading indicated approximately 17% UPS load and estimated **153 W combined infrastructure consumption** for the attached equipment; this is not separately metered server-only power. The switch's recorded PoE draw was modest relative to budget. The CPU uses `amd-pstate-epp`, with a `powersave` governor but energy-performance preference set to `performance`. Available idle states were POLL, C1, C2 and C3. All 16 logical CPU policies reported the same EPP at the checkpoint.

No CPU profile or BIOS power tuning was applied in this maintenance stage. For context, a continuously sustained 153 W would equal about 1,340 kWh per year; actual consumption varies. No measured energy savings are claimed.

## Validation and next steps

- Capture a comparable 24-hour post-migration baseline and record ambient conditions/workload where possible.
- Verify drive SMART health and observe temperatures during a representative scrub or sustained workload.
- Change one variable at a time during future PWM and CPU power-profile tests.
- Re-measure consumption under comparable conditions.
- Verify UPS shutdown and recovery in a controlled maintenance window; USB detection/telemetry is not proof of automatic shutdown.

## Lessons learned

Measure before optimizing, avoid conflating cooling and storage workload changes, preserve known-good configuration through a hardware maintenance window, and use actual telemetry rather than speculative savings.

[All projects](../../README.md#all-ten-projects) · [Skills and evidence](../../docs/skills.md) · [Runbook](../../docs/runbook.md)
