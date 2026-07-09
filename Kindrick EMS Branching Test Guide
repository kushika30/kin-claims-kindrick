# Kindrick EMS Branching Test Guide

This guide documents how [`kindrick_ems_branching_function.js`](/Users/kushika/Documents/New%20project/kindrick_ems_branching_function.js) makes its decision, in the exact order the function evaluates inputs.

## Outputs

The function returns one of these final paths:

- `step_16` -> `board_up`
- `step_17` -> `roof_tarping`
- `step_18` -> `board_up, roof_tarping`
- `step_20` -> `none`

## Decision Order

The function checks conditions in this order:

1. Loss date must be within 7 days.
2. Loss type must be `Wind`.
3. If `ho6 = true`, go to the Step 14-style windows check.
4. Else if `mh3 = true`, go to the Step 14-style windows check.
5. Else if `tree_on_home = true`, go to the Step 14-style windows check.
6. Else if `tile_roof = true`, go to the Step 14-style windows check.
7. Else if `rsps = false`, return `step_18`.
8. Else count interior rooms:
   - `0` or `1` room -> Step 14-style windows check
   - `2+` rooms -> Step 15-style windows check
9. Windows check result:
   - Step 14 path:
     - `windows_doors_damaged = true` -> `step_16`
     - `windows_doors_damaged = false` -> `step_20`
   - Step 15 path:
     - `windows_doors_damaged = true` -> `step_18`
     - `windows_doors_damaged = false` -> `step_17`

## Mermaid Flowchart

```mermaid
flowchart TD
    A["Start"] --> B{"Loss date within 7 days?"}
    B -- "No" --> Z20a["step_20 / none"]
    B -- "Yes" --> C{"Loss type = Wind?"}

    C -- "No" --> Z20b["step_20 / none"]
    C -- "Yes" --> D{"HO6 = true?"}

    D -- "Yes" --> W14
    D -- "No" --> E{"MH3 = true?"}

    E -- "Yes" --> W14
    E -- "No" --> F{"Tree on home = true?"}

    F -- "Yes" --> W14
    F -- "No" --> G{"Tile roof = true?"}

    G -- "Yes" --> W14
    G -- "No" --> H{"RSPS = false?"}

    H -- "Yes" --> Z18a["step_18 / board_up, roof_tarping"]
    H -- "No" --> I{"Interior rooms <= 1?"}

    I -- "Yes" --> W14{"Windows or doors damaged?"}
    I -- "No" --> W15{"Windows or doors damaged?"}

    W14 -- "Yes" --> Z16["step_16 / board_up"]
    W14 -- "No" --> Z20c["step_20 / none"]

    W15 -- "Yes" --> Z18b["step_18 / board_up, roof_tarping"]
    W15 -- "No" --> Z17["step_17 / roof_tarping"]
```

## Important Testing Note

This function is first-match wins.

That means if an earlier condition is already true, changing a later condition may do nothing.

Example:

- If `tree_on_home = true`, the function already routes into the Step 14-style branch.
- Changing `ho6` from `false` to `true` will not change the result, because the function never needs `ho6` anymore once an earlier true condition already set the branch.

## Minimal Test Payloads

Use the same headers each time:

- `Content-Type: application/json`
- `x-regal-secret: <your secret>`

Base values used below:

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
  "windows_doors_damaged": false,
  "collected_interior_damage": "kitchen"
}
```

## Copy-Paste Cases

### Case 1: `step_20` because loss date is too old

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
  "windows_doors_damaged": true,
  "collected_interior_damage": "kitchen,bedroom"
}
```

Expected:

```json
{
  "path": "step_20",
  "recommendation": "none"
}
```

### Case 2: `step_20` because loss type is not wind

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
  "windows_doors_damaged": true,
  "collected_interior_damage": "kitchen,bedroom"
}
```

Expected:

```json
{
  "path": "step_20",
  "recommendation": "none"
}
```

### Case 3: `step_16` from HO6 path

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
  "windows_doors_damaged": true,
  "collected_interior_damage": "kitchen,bedroom"
}
```

Expected:

```json
{
  "path": "step_16",
  "recommendation": "board_up"
}
```

### Case 4: `step_20` from HO6 path without windows damage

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
  "windows_doors_damaged": false,
  "collected_interior_damage": "kitchen,bedroom"
}
```

Expected:

```json
{
  "path": "step_20",
  "recommendation": "none"
}
```

### Case 5: `step_18` because RSPS is false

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
  "windows_doors_damaged": false,
  "collected_interior_damage": "kitchen"
}
```

Expected:

```json
{
  "path": "step_18",
  "recommendation": "board_up, roof_tarping"
}
```

### Case 6: `step_20` from one-room branch without windows damage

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
  "windows_doors_damaged": false,
  "collected_interior_damage": "kitchen"
}
```

Expected:

```json
{
  "path": "step_20",
  "recommendation": "none"
}
```

### Case 7: `step_16` from one-room branch with windows damage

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
  "windows_doors_damaged": true,
  "collected_interior_damage": "kitchen"
}
```

Expected:

```json
{
  "path": "step_16",
  "recommendation": "board_up"
}
```

### Case 8: `step_17` from multi-room branch without windows damage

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
  "windows_doors_damaged": false,
  "collected_interior_damage": "kitchen,bedroom"
}
```

Expected:

```json
{
  "path": "step_17",
  "recommendation": "roof_tarping"
}
```

### Case 9: `step_18` from multi-room branch with windows damage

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
  "windows_doors_damaged": true,
  "collected_interior_damage": "kitchen,bedroom"
}
```

Expected:

```json
{
  "path": "step_18",
  "recommendation": "board_up, roof_tarping"
}
```

## Quick Toggle Matrix

If you want the smallest possible set of manual tests, use this matrix:

| Test | loss_date | loss_type | ho6 | mh3 | tree_on_home | tile_roof | rsps | interior rooms | windows_doors_damaged | Expected |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | within 7 days | Wind | false | false | false | false | true | 1 | false | `step_20` |
| B | within 7 days | Wind | false | false | false | false | true | 1 | true | `step_16` |
| C | within 7 days | Wind | false | false | false | false | true | 2+ | false | `step_17` |
| D | within 7 days | Wind | false | false | false | false | true | 2+ | true | `step_18` |
| E | within 7 days | Wind | true | false | false | false | true | 2+ | true | `step_16` |
| F | within 7 days | Wind | false | false | false | false | false | 1 | false | `step_18` |
| G | older than 7 days | Wind | any | any | any | any | any | any | any | `step_20` |
| H | within 7 days | not Wind | any | any | any | any | any | any | any | `step_20` |

## Where To Find It

This file lives here:

- [kindrick_ems_branching_test_guide.md](/Users/kushika/Documents/New%20project/kindrick_ems_branching_test_guide.md)
