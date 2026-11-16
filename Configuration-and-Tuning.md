# Configuration and Tuning

All options with defaults: [docs/configuration.md](https://github.com/noskillor/bambu-print-guard/blob/main/docs/configuration.md).

## What the score means

The model draws boxes around suspicious areas; their confidences add up to the **frame score**.

| Situation | Typical frame score |
|---|---|
| clean print | 0 – 0.2 |
| reflections, purge line, support, toolhead in view | short spikes 0.1 – 0.5 |
| obvious spaghetti | 1 – 7 |

## The thresholds

| Setting | Default | Meaning |
|---|---|---|
| Alert threshold (`ewm_alert`) | 0.40 | *smoothed* score (average over the last frames) needed for an alert. Higher = fewer false alarms, later warning |
| Frame threshold (`frame_score_min`) | 0.25 | when a *single* frame counts as suspicious |
| Hits needed (`hits_needed` of `hits_window`) | 3 of 4 | suspicious frames needed in the last 4 (≈ 40 s) – protects against single reflections |
| Cooldown (`cooldown_s`) | 15 min | minimum time between two alerts |
| Warm-up layers (`min_layer`) | 3 | first layers are not scored – first-layer lines look like spaghetti to the AI |
| Cut safety layers (`safety_layers`) | 5 | "last good layer" = first detection minus this – a failure usually starts a bit earlier |

With the defaults an alert arrives ~20–40 s after a failure becomes visible.

## Tuning with sliders

With the tuning package and the `ha_settings` block in `config.json` the guard reads the six
sliders before every frame – no restart. In the example dashboard they are locked until you tap
**Edit** in the heading; they lock again after 3 minutes without a change. **Undo** reverts the
last changes (up to 6), **Defaults** resets everything (undoable).

## How to tune

1. Print normally for a few days and watch the **score history** and the **feedback counters**.
2. **False alarms** (counter "false alarms" grows) → raise *alert threshold* (e.g. 0.6) or *hits needed* (4).
3. **Missed failures** → lower *frame threshold* and *alert threshold*; check the score graph of the failed print.
4. Alarms at the very beginning of prints → raise *warm-up layers*.

## Good camera conditions

- **Light on** (light blueprint) – the most effective improvement.
- Clean camera lens, no film or reflections from the door.
- The model was trained on many printers; textured gold/silk filaments and transparent filaments
  give more noise than matte PLA – use the feedback counters to see how your setup behaves.
