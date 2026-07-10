# Kindrick EMS Branching Test Guide

This guide documents how the current Twilio EMS function works and how to test every branch using Postman or Regal SMS test logic.

Primary implementation:

- [kindrick_ems_branching_function.js](/Users/kushika/Documents/New%20project/kindrick_ems_branching_function.js)

If you are using the newer deployed Twilio function with debug output, this guide matches that behavior:

- Response shape uses `ems_path`, `next_step`, and `reason`
- `DEBUG_MODE=true` adds a `debug` block
- `current_time` can be ISO format or Regal's human-readable format like `Friday, July 10, 2026 at 03:04:56 PM UTC`

## Final Outputs

The function returns one of these EMS paths:

- `none` -> `next_step: 20`
- `board_up_only` -> `next_step: 16`
- `roof_tarping_only` -> `next_step: 17`
- `both` -> `next_step: 18`

## Response Shape

Successful responses look like:

```json
{
  "ems_path": "board_up_only",
  "next_step": 16,
  "reason": "Step 14 -> windows/doors damaged"
}
```

When `DEBUG_MODE=true`, the response also includes:

```json
{
  "debug": {
    "received": { "...": "raw request payload" },
    "normalized": { "...": "normalized booleans and parsed values" },
    "routed_to": "step14"
  }
}
```

## Decision Order

The function checks conditions in this exact order:

1. Loss date must be within 7 days.
2. Loss type must be `Wind`.
3. If `ho6 = true`, go to the Step 14-style windows check.
4. Else if `mh3 = true`, go to the Step 14-style windows check.
5. Else if `tree_on_home = true`, go to the Step 14-style windows check.
6. Else if `tile_roof = true`, go to the Step 14-style windows check.
7. If `rsps = false`, do not auto-return `both`.
   Continue to a windows/doors check so the final result can distinguish:
   `board_up_only`, `roof_tarping_only`, or `both`
8. If `rsps = true`, use interior room count to determine roof-tarping eligibility:
   `0` or `1` room -> no roof tarping, but still perform the windows/doors check
   `2+` rooms -> roof tarping is eligible, then perform the windows/doors check
9. Windows check result:
   No roof tarping eligible:
   `windows_doors_damaged = true` -> `board_up_only`
   `windows_doors_damaged = false` -> `none`
   Roof tarping eligible:
   `windows_doors_damaged = true` -> `both`
   `windows_doors_damaged = false` -> `roof_tarping_only`

## Mermaid Flowchart

```mermaid
flowchart TD
    A["Start"] --> B{"Loss date within 7 days?"}
    B -- "No" --> Z20a["ems_path = none / next_step = 20"]
    B -- "Yes" --> C{"Loss type = Wind?"}

    C -- "No" --> Z20b["ems_path = none / next_step = 20"]
    C -- "Yes" --> D{"HO6 = true?"}

    D -- "Yes" --> W14
    D -- "No" --> E{"MH3 = true?"}

    E -- "Yes" --> W14
    E -- "No" --> F{"Tree on home = true?"}

    F -- "Yes" --> W14
    F -- "No" --> G{"Tile roof = true?"}

    G -- "Yes" --> W14
    G -- "No" --> H{"RSPS = false?"}

    H -- "Yes" --> R1{"Windows or doors damaged?"}
    H -- "No" --> I{"Interior rooms <= 1?"}

    I -- "Yes" --> W14{"Windows or doors damaged?"}
    I -- "No" --> W15{"Windows or doors damaged?"}

    R1 -- "Yes" --> Z18a["ems_path = both or board_up_only depending on roof-only vs mixed damage rules"]
    R1 -- "No" --> Z17a["ems_path = roof_tarping_only when only roof damage is present"]

    W14 -- "Yes" --> Z16["ems_path = board_up_only / next_step = 16"]
    W14 -- "No" --> Z20c["ems_path = none / next_step = 20"]

    W15 -- "Yes" --> Z18b["ems_path = both / next_step = 18"]
    W15 -- "No" --> Z17["ems_path = roof_tarping_only / next_step = 17"]
```

## Important Testing Notes

This function is first-match wins.

That means if an earlier condition is already true, changing a later condition may do nothing.

Examples:

- If `tree_on_home = true`, the function already routes into the Step 14-style branch.
- If `ho6 = true`, the function never uses room count to decide Step 14 vs Step 15.
- The intended RSPS-false behavior is not "auto both." It should still check windows/doors before deciding between board-up, roof tarping, or both.

## Required Headers

Use these headers for direct testing:

- `Content-Type: application/json`
- `x-regal-secret: <your secret>`

Optional for debugging:

- Set Twilio environment variable `DEBUG_MODE=true`

## Supported `current_time` Formats

The current function accepts both:

ISO format:

```text
2026-07-10T14:00:00Z
```

Regal-style human-readable format:

```text
Friday, July 10, 2026 at 03:04:56 PM UTC
```

## Base Payload

Use this as a starting point:

```json
{
  "loss_date": "2026-07-05",
  "current_time": "2026-07-09T14:00:00Z",
  "loss_type": "Wind",
  "ho6": "false",
  "mh3": "false",
  "tree_on_home": false,
  "tile_roof": "false",
  "rsps": "true",
  "interior_damage": "kitchen",
  "windows_doors_damaged": false
}
```

## Copy-Paste Test Cases

### Case 1: `none` because loss date is too old

```json
{
  "loss_date": "2026-06-20",
  "current_time": "2026-07-09T14:00:00Z",
  "loss_type": "Wind",
  "ho6": "false",
  "mh3": "false",
  "tree_on_home": false,
  "tile_roof": "false",
  "rsps": "true",
  "interior_damage": "kitchen,bedroom",
  "windows_doors_damaged": true
}
```

Expected:

```json
{
  "ems_path": "none",
  "next_step": 20
}
```

### Case 2: `none` because loss type is not wind

```json
{
  "loss_date": "2026-07-05",
  "current_time": "2026-07-09T14:00:00Z",
  "loss_type": "Hail",
  "ho6": "false",
  "mh3": "false",
  "tree_on_home": false,
  "tile_roof": "false",
  "rsps": "true",
  "interior_damage": "kitchen,bedroom",
  "windows_doors_damaged": true
}
```

Expected:

```json
{
  "ems_path": "none",
  "next_step": 20
}
```

### Case 3: `board_up_only` from HO6 path

```json
{
  "loss_date": "2026-07-05",
  "current_time": "2026-07-09T14:00:00Z",
  "loss_type": "Wind",
  "ho6": "true",
  "mh3": "false",
  "tree_on_home": false,
  "tile_roof": "false",
  "rsps": "true",
  "interior_damage": "kitchen,bedroom",
  "windows_doors_damaged": true
}
```

Expected:

```json
{
  "ems_path": "board_up_only",
  "next_step": 16
}
```

### Case 4: `none` from HO6 path without windows damage

```json
{
  "loss_date": "2026-07-05",
  "current_time": "2026-07-09T14:00:00Z",
  "loss_type": "Wind",
  "ho6": "true",
  "mh3": "false",
  "tree_on_home": false,
  "tile_roof": "false",
  "rsps": "true",
  "interior_damage": "kitchen,bedroom",
  "windows_doors_damaged": false
}
```

Expected:

```json
{
  "ems_path": "none",
  "next_step": 20
}
```

### Case 5: RSPS false should still go through a windows/doors check

```json
{
  "loss_date": "2026-07-05",
  "current_time": "2026-07-09T14:00:00Z",
  "loss_type": "Wind",
  "ho6": "false",
  "mh3": "false",
  "tree_on_home": false,
  "tile_roof": "false",
  "rsps": "false",
  "interior_damage": "kitchen",
  "windows_doors_damaged": false
}
```

Expected under the intended business rules:

- if this is roof-only damage with no windows/doors damage -> `roof_tarping_only`
- if windows/doors damage is present and roof damage is also present -> `both`
- if only windows/doors damage is present -> `board_up_only`

Note:

The currently deployed function may still return `both` immediately when `rsps = false`. If so, that is a logic gap to be corrected in code, not the intended business rule.

### Case 6: `none` from one-room branch without windows damage

```json
{
  "loss_date": "2026-07-05",
  "current_time": "2026-07-09T14:00:00Z",
  "loss_type": "Wind",
  "ho6": "false",
  "mh3": "false",
  "tree_on_home": false,
  "tile_roof": "false",
  "rsps": "true",
  "interior_damage": "kitchen",
  "windows_doors_damaged": false
}
```

Expected:

```json
{
  "ems_path": "none",
  "next_step": 20
}
```

### Case 7: `board_up_only` from one-room branch with windows damage

```json
{
  "loss_date": "2026-07-05",
  "current_time": "2026-07-09T14:00:00Z",
  "loss_type": "Wind",
  "ho6": "false",
  "mh3": "false",
  "tree_on_home": false,
  "tile_roof": "false",
  "rsps": "true",
  "interior_damage": "kitchen",
  "windows_doors_damaged": true
}
```

Expected:

```json
{
  "ems_path": "board_up_only",
  "next_step": 16
}
```

### Case 8: `roof_tarping_only` from multi-room branch without windows damage

```json
{
  "loss_date": "2026-07-05",
  "current_time": "2026-07-09T14:00:00Z",
  "loss_type": "Wind",
  "ho6": "false",
  "mh3": "false",
  "tree_on_home": false,
  "tile_roof": "false",
  "rsps": "true",
  "interior_damage": "kitchen,bedroom",
  "windows_doors_damaged": false
}
```

Expected:

```json
{
  "ems_path": "roof_tarping_only",
  "next_step": 17
}
```

### Case 9: `both` from multi-room branch with windows damage

```json
{
  "loss_date": "2026-07-05",
  "current_time": "2026-07-09T14:00:00Z",
  "loss_type": "Wind",
  "ho6": "false",
  "mh3": "false",
  "tree_on_home": false,
  "tile_roof": "false",
  "rsps": "true",
  "interior_damage": "kitchen,bedroom",
  "windows_doors_damaged": true
}
```

Expected:

```json
{
  "ems_path": "both",
  "next_step": 18
}
```

### Case 10: Regal-style `current_time` string parses correctly

```json
{
  "loss_date": "2026-07-05",
  "current_time": "Friday, July 10, 2026 at 03:04:56 PM UTC",
  "loss_type": "Wind",
  "ho6": "false",
  "mh3": "false",
  "tree_on_home": false,
  "tile_roof": "false",
  "rsps": "true",
  "interior_damage": "",
  "windows_doors_damaged": false
}
```

Expected:

```json
{
  "ems_path": "none",
  "next_step": 20
}
```

## Debug Mode: What To Look For

When `DEBUG_MODE=true`, compare these three parts of the response:

1. `debug.received`
   This is the raw incoming request body.

2. `debug.normalized`
   This shows the booleans after normalization and the parsed date values.

3. `debug.routed_to`
   This tells you whether the function chose:
   - `step14`
   - `step15`
   - `direct_both`

Example debug interpretation:

```json
{
  "debug": {
    "normalized": {
      "ho6": true,
      "tree_on_home": true,
      "windows_doors_damaged": true,
      "room_count": 2,
      "days_since_loss": 4
    },
    "routed_to": "step14"
  }
}
```

That means:

- An early flag forced the Step 14 branch
- Room count no longer matters
- If `windows_doors_damaged = true`, the final result becomes `board_up_only`

## Regal SMS Testing Notes

When testing through Regal:

- The action payload should still use `{{variables.variable_name}}` and `{{contact.customProperties...}}`
- The prompt may use square-bracket internal state like `[collected_loss_date]`, but the custom action payload should not
- If the function returns HTTP 400, your prompt should fall back to Step 20
- If Regal sends a human-readable `{{current_time}}`, the current Twilio function should now parse it

## Quick Matrix

| Test | loss_date | loss_type | ho6 | mh3 | tree_on_home | tile_roof | rsps | interior rooms | windows_doors_damaged | Expected |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | within 7 days | Wind | false | false | false | false | true | 1 | false | `none / 20` |
| B | within 7 days | Wind | false | false | false | false | true | 1 | true | `board_up_only / 16` |
| C | within 7 days | Wind | false | false | false | false | true | 2+ | false | `roof_tarping_only / 17` |
| D | within 7 days | Wind | false | false | false | false | true | 2+ | true | `both / 18` |
| E | within 7 days | Wind | true | false | false | false | true | 2+ | true | `board_up_only / 16` |
| F | within 7 days | Wind | false | false | false | false | false | 1 | false | `roof_tarping_only / 17` under intended rules |
| G | older than 7 days | Wind | any | any | any | any | any | any | any | `none / 20` |
| H | within 7 days | not Wind | any | any | any | any | any | any | any | `none / 20` |

## File Location

- [kindrick_ems_branching_test_guide.md](/Users/kushika/Documents/New%20project/kindrick_ems_branching_test_guide.md)
