# Regal Voice Agent Guide: Using the `determine_ems_path` Twilio Function

This document is the go-to analyst guide for using the `determine_ems_path` Twilio function inside a Regal voice agent.

It explains:
- what the function does
- when the voice agent should call it
- what EMS-specific variables the prompt must populate
- how to configure the Regal custom action
- how the roof-damage qualifier works
- how mixed exterior damage should be handled
- how to QA the implementation

This guide assumes:
- the voice agent uses dedicated EMS variables
- the Twilio function uses normalized payload keys
- `exterior_damage` may contain multiple comma-separated enums
- roof qualification is triggered when the exterior list includes `roof_damage_visible` or `roof_damage_suspected`

---

## 1. What This Function Does

The `determine_ems_path` function decides whether the agent should offer emergency mitigation services and, if so, which EMS path to follow.

It returns one of four values:
- `none`
- `board_up_only`
- `roof_tarping_only`
- `both`

The function does **not**:
- speak to the customer
- file the claim
- replace the rest of the intake flow

It only makes the EMS routing decision.

---

## 2. Why Use Separate EMS Variables

The EMS variables should be separate from the main collected claim variables.

Recommended EMS variables:
- `[ems_loss_date]`
- `[ems_loss_type]`
- `[ems_interior_damage]`
- `[ems_exterior_damage]`
- `[ems_loss_description]`
- `[ems_derived_interior_room_bucket]`
- `[ems_tree_on_home]`
- `[ems_windows_doors_damaged]`

Why this is useful:
- EMS routing can use tightly normalized values
- the claim creation flow can keep broader collected variables
- the EMS function stays stable even if claim-field collection changes later
- analysts can debug EMS inputs independently from the larger claim flow

Important:
- the Twilio code does **not** need to change if Regal maps these EMS variables into the same payload keys the function already expects

---

## 3. Where The Function Belongs In The Voice Flow

The function should be called **after** the agent has collected the facts needed for EMS routing.

Recommended order:
1. Cause of loss
2. Date of loss
3. Damage description
4. Interior room clarification if needed
5. Personal property damage
6. Livability
7. Call `determine_ems_path`
8. Use the result to choose the next EMS step

Do not call the function too early.

The prompt should explicitly instruct the agent to:
- call the action after livability is collected
- wait for the result
- follow the result exactly
- not manually reason through EMS eligibility after the function returns

---

## 4. EMS Variables The Prompt Must Populate

### EMS-specific variables
- `[ems_loss_date]`
- `[ems_loss_type]`
- `[ems_interior_damage]`
- `[ems_exterior_damage]`
- `[ems_loss_description]`
- `[ems_derived_interior_room_bucket]`
- `[ems_tree_on_home]`
- `[ems_windows_doors_damaged]`

### Other conversation variables
- `[collected_personal_property_damage]`
- `[collected_livable]`
- `[collected_unlivable_reason]`

### Contact attributes used by the EMS action
- `{{contact.customProperties.HO6}}`
- `{{contact.customProperties.MH3}}`
- `{{contact.customProperties.tileRoof}}`
- `{{contact.customProperties.RSPS}}`

### Time value
- `{{current_time}}`

---

## 5. Input Normalization Rules

## 5.1 `ems_loss_type`

Normalize wind-related answers to:
- `Wind`

Examples that should map to `Wind`:
- wind
- windstorm
- storm winds
- wind damage

The function only routes into EMS when the normalized loss type is wind.

---

## 5.2 `ems_loss_date`

Expected format:
- `YYYY-MM-DD`

Example:
- `2026-07-13`

The prompt should normalize natural speech into that format before the action is called whenever possible.

---

## 5.3 `ems_interior_damage`

This should be a comma-separated list of normalized interior enums.

Recommended values:
- `kitchen`
- `bathroom`
- `laundry_room`
- `garage`
- `basement`
- `attic`
- `bedroom`
- `common_area`
- `wall`
- `flooring`
- `ceiling`
- `living_room`
- `dining_room`
- `other`

Examples:
- `bedroom`
- `ceiling, bedroom`
- `kitchen, dining_room`
- `""`

If no interior damage is mentioned:
- set `[ems_interior_damage] = ""`

Do not use:
- `None`
- `none`

---

## 5.4 `ems_derived_interior_room_bucket`

Allowed values:
- `zero_or_one_room`
- `multiple_rooms`

Rules:
- use `zero_or_one_room` for 0 or 1 damaged interior room
- use `multiple_rooms` for 2 or more damaged interior rooms

Do not use:
- `0`
- `1`
- `2`
- `one room`
- `two rooms`

If the caller is vague, the prompt should ask a follow-up.

Examples:
- "just one bedroom" -> `zero_or_one_room`
- "kitchen and two bedrooms" -> `multiple_rooms`

---

## 5.5 `ems_tree_on_home`

Boolean:
- `true` only if a tree or large branch fell on the house or roof
- otherwise `false`

This should stay separate from exterior damage classification.

---

## 5.6 `ems_windows_doors_damaged`

Boolean:
- `true` only if windows or doors were damaged
- otherwise `false`

Important:
- even if `[ems_exterior_damage]` includes `windows_or_doors`, the boolean must still be captured separately because the function uses the boolean field for routing

---

## 5.7 `ems_exterior_damage`

This is a comma-separated list of normalized exterior enums.

Recommended values:
- `roof_damage_visible`
- `roof_damage_suspected`
- `windows_or_doors`
- `garage_door`
- `exterior_siding`
- `tree_on_structure`
- `solar_panel`

Examples:
- `roof_damage_visible`
- `roof_damage_suspected, exterior_siding`
- `windows_or_doors, garage_door`
- `roof_damage_visible, windows_or_doors, exterior_siding`
- `""`

If there is no exterior damage:
- set `[ems_exterior_damage] = ""`

Do not use:
- `None`
- `none`

---

## 6. How The Roof Qualifier Works

This is the most important rule in the updated function.

The function treats a claim as roof-qualified when `[ems_exterior_damage]` includes either:
- `roof_damage_visible`
- `roof_damage_suspected`

Because the function now parses comma-separated exterior enums, mixed cases work correctly.

Examples that **are roof-qualified**:
- `roof_damage_visible`
- `roof_damage_suspected`
- `roof_damage_visible, exterior_siding`
- `roof_damage_visible, windows_or_doors`
- `roof_damage_suspected, garage_door, solar_panel`

Examples that are **not roof-qualified**:
- `windows_or_doors`
- `garage_door`
- `exterior_siding`
- `windows_or_doors, exterior_siding`
- `""`

### Analyst takeaway
If the caller reports roof damage plus other exterior damage, include the roof enum in the list.

Example:
- caller says: "The wind damaged the roof and the siding."
- set `[ems_exterior_damage] = roof_damage_visible, exterior_siding`

That will still correctly trigger the roof qualifier.

---

## 7. High-Level Business Logic

The function checks conditions in this order.

### 1. Date of loss
If the loss is older than 7 days:
- return `none`

### 2. Cause of loss
If the loss type is not wind:
- return `none`

### 3. Step-14-style override conditions
If any of these are true:
- `HO6 = true`
- `MH3 = true`
- `ems_tree_on_home = true`
- `tileRoof = true`

Then the function only checks windows and doors:
- windows/doors damaged -> `board_up_only`
- no windows/doors damage -> `none`

### 4. Roof qualifier
If no roof-qualified exterior damage is present:
- windows/doors damaged -> `board_up_only`
- no windows/doors damage -> `none`

### 5. RSPS false
If roof-qualified exterior damage is present and `RSPS = false`:
- roof tarping is eligible
- windows/doors damaged -> `both`
- no windows/doors damage -> `roof_tarping_only`

### 6. RSPS true
If roof-qualified exterior damage is present and `RSPS = true`:
- `zero_or_one_room` -> no roof tarping
- `multiple_rooms` -> roof tarping eligible

Then:
- no roof tarping + windows damaged -> `board_up_only`
- no roof tarping + no windows damage -> `none`
- roof tarping + windows damaged -> `both`
- roof tarping + no windows damage -> `roof_tarping_only`

---

## 8. Regal Custom Action Configuration

Recommended action configuration:
- Action name: `determine_ems_path`
- Method: `POST`
- Header: `Content-Type: application/json`
- Header: `x-regal-secret: <shared secret>`
- Endpoint: your deployed Twilio Function URL

Important:
- the Regal shared secret must match `REGAL_SHARED_SECRET` in Twilio exactly
- the action should be called after livability is collected
- the prompt should wait for the result before continuing

---

## 9. Regal Payload To Use

Use this payload in Regal:

```json
{
  "loss_date": "{{variables.ems_loss_date}}",
  "current_time": "{{current_time}}",
  "loss_type": "{{variables.ems_loss_type}}",
  "ho6": "{{contact.customProperties.HO6}}",
  "mh3": "{{contact.customProperties.MH3}}",
  "tree_on_home": "{{variables.ems_tree_on_home}}",
  "tile_roof": "{{contact.customProperties.tileRoof}}",
  "rsps": "{{contact.customProperties.RSPS}}",
  "interior_damage": "{{variables.ems_interior_damage}}",
  "exterior_damage": "{{variables.ems_exterior_damage}}",
  "loss_description": "{{variables.ems_loss_description}}",
  "derived_interior_room_bucket": "{{variables.ems_derived_interior_room_bucket}}",
  "windows_doors_damaged": "{{variables.ems_windows_doors_damaged}}"
}
