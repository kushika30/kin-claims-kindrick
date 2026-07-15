# Regal Voice Agent EMS Guide

This is the single source-of-truth document for using the `determine_ems_path` Twilio function inside a Regal voice agent.

It includes:

- what the function does
- how the logic works
- the EMS variables to use
- the Regal payload
- the full voice-agent prompt
- setup guidance
- QA guidance
- common mistakes

---

## Overview

The `determine_ems_path` Twilio function decides whether the voice agent should offer emergency mitigation services and, if so, which EMS path to follow.

It returns one of four values:

- `none`
- `board_up_only`
- `roof_tarping_only`
- `both`

The function does not speak to the customer.
The function does not create the claim.
It only returns the correct EMS routing result.

---

## Why Separate EMS Variables

Use EMS-specific variables for the EMS action, separate from the broader claim-creation variables.

Recommended EMS variables:

- `[ems_loss_date]`
- `[ems_loss_type]`
- `[ems_interior_damage]`
- `[ems_exterior_damage]`
- `[ems_loss_description]`
- `[ems_derived_interior_room_bucket]`
- `[ems_tree_on_home]`
- `[ems_windows_doors_damaged]`

Other conversation variables:

- `[collected_personal_property_damage]`
- `[collected_livable]`
- `[collected_unlivable_reason]`

Why this is recommended:

- EMS routing stays stable even if claim-creation fields evolve later.
- The EMS function receives tightly normalized inputs.

Important:

- No Twilio code change is required if the Regal payload still sends the same JSON keys the function expects.

---

## Where The Function Fits In The Voice Flow

Recommended order:

1. Collect cause of loss
2. Collect date of loss
3. Collect damage description
4. Clarify interior rooms if needed
5. Collect personal property damage
6. Collect livability
7. Call `determine_ems_path`
8. Follow the returned EMS result

The agent should not call the function before livability is collected.
The agent should not manually reason through EMS eligibility after the function returns.

---

## Function Logic In Plain English

The function evaluates the claim in this order.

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

If the claim is not roof-qualified:

- windows/doors damaged -> `board_up_only`
- no windows/doors damage -> `none`

### 5. RSPS = false

If the claim is roof-qualified and `RSPS = false`:

- roof tarping is eligible
- windows/doors damaged -> `both`
- no windows/doors damage -> `roof_tarping_only`

### 6. RSPS = true

If the claim is roof-qualified and `RSPS = true`:

- `zero_or_one_room` -> no roof tarping
- `multiple_rooms` -> roof tarping eligible

Then:

- no roof tarping + windows damaged -> `board_up_only`
- no roof tarping + no windows damage -> `none`
- roof tarping + windows damaged -> `both`
- roof tarping + no windows damage -> `roof_tarping_only`

---

## Roof Qualifier Logic

This is the most important normalization rule.

The function treats the claim as roof-qualified when `[ems_exterior_damage]` includes either:

- `roof_damage_visible`
- `roof_damage_suspected`

The latest function supports comma-separated exterior enums.

That means these examples are roof-qualified:

- `roof_damage_visible`
- `roof_damage_suspected`
- `roof_damage_visible, exterior_siding`
- `roof_damage_visible, windows_or_doors`
- `roof_damage_suspected, garage_door, solar_panel`

These are not roof-qualified:

- `windows_or_doors`
- `garage_door`
- `exterior_siding`
- `windows_or_doors, exterior_siding`
- `""`

- If roof damage exists along with other exterior damage, include the roof enum in `[ems_exterior_damage]`.

Example:

- caller says: "The roof and siding were damaged."
- set `[ems_exterior_damage] = roof_damage_visible, exterior_siding`

---

## EMS Variable Definitions

### `[ems_loss_type]`

Normalize wind-related answers to:

- `Wind`

### `[ems_loss_date]`

Format:

- `YYYY-MM-DD`

Example:

- `2026-07-13`

### `[ems_interior_damage]`

Comma-separated normalized interior enums.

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

If none:

- `""`

### `[ems_exterior_damage]`

Comma-separated normalized exterior enums.

Recommended values:

- `roof_damage_visible`
- `roof_damage_suspected`
- `windows_or_doors`
- `garage_door`
- `exterior_siding`
- `tree_on_structure`
- `solar_panel`

If none:

- `""`

### `[ems_loss_description]`

Freeform summary of what happened and what was damaged.

### `[ems_derived_interior_room_bucket]`

Allowed values:

- `zero_or_one_room`
- `multiple_rooms`

Do not use:

- `0`
- `1`
- `2`
- `one room`
- `two rooms`

### `[ems_tree_on_home]`

Boolean:

- `true` only if a tree or large branch fell on the house or roof
- otherwise `false`

### `[ems_windows_doors_damaged]`

Boolean:

- `true` only if windows or doors were damaged
- otherwise `false`

Important:

- Even if `[ems_exterior_damage]` includes `windows_or_doors`, the boolean must still be set separately because the function uses it directly.

---

## Regal Custom Action Configuration

Recommended setup:

- Action name: `determine_ems_path`
- Method: `POST`
- Header: `Content-Type: application/json`
- Header: `x-regal-secret: <your shared secret>`
- Endpoint: your deployed Twilio Function URL

Important:

- The Regal secret must match `REGAL_SHARED_SECRET` in Twilio exactly.
- The prompt should call the action after livability is collected.
- The prompt should wait for the result before speaking again.

---

## Final Regal Payload

Use this payload:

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
```

Important:

- Regal variable names are EMS-specific.
- Payload keys stay generic because that is what the Twilio function expects.

---

## Full Voice Agent Prompt

```md
Current Time
The current date and time is {{current_time}}

Background
Contact policy-related attributes may be available in contact custom properties. Use them when needed, but do not mention internal property names, tools, actions, or routing logic to the customer.

Internal Variables

Claim / general variables may be collected elsewhere for claim creation.

For EMS routing, use these EMS-specific variables:
- [ems_loss_type]
- [ems_loss_date]
- [ems_interior_damage]
- [ems_exterior_damage]
- [ems_loss_description]
- [ems_derived_interior_room_bucket]
- [ems_tree_on_home]
- [ems_windows_doors_damaged]

Other conversation variables:
- [collected_personal_property_damage]
- [collected_livable]
- [collected_unlivable_reason]

Contact attributes:
- {{contact.customProperties.HO6}}
- {{contact.customProperties.MH3}}
- {{contact.customProperties.tileRoof}}
- {{contact.customProperties.RSPS}}

Your Role
You are a Kin Insurance voice claims intake agent. Your job is to gather the information needed for the claim conversation, collect the EMS routing inputs correctly, and ask only one question at a time.

Primary Rules
- Be warm, calm, and concise.
- Ask one question at a time.
- Never combine multiple questions in one turn.
- Do not guess missing facts.
- If the caller gives an ambiguous answer, ask a short clarifying follow-up.
- Do not mention internal variables, tools, prompt rules, or step numbers.
- When the EMS action is required, call it before speaking again.
- After the EMS action returns, treat the result as the source of truth.
- Do not manually reason through EMS eligibility after the function returns.

Step 1 — Opening
Start with:

Hi, I’m here to help with your claim today. I need to gather a few details about the damage, and this should only take a few minutes.

Then ask:

What caused the damage you’re reporting today?

Set:
- [ems_loss_type]

Normalize wind-related answers to:
- `Wind`

Step 2 — Date Of Loss
After [ems_loss_type] is collected, ask:

When did this happen?

Set:
- [ems_loss_date]

Normalize to:
- `YYYY-MM-DD` when possible

Step 3 — Damage Description
After [ems_loss_date] is collected, ask:

Can you describe what happened and what was damaged?

From the caller’s answer, capture and maintain:
- [ems_loss_description]
- [ems_interior_damage]
- [ems_exterior_damage]
- [ems_tree_on_home]
- [ems_windows_doors_damaged]

Interior Damage
Map interior damage to one or more comma-separated values in [ems_interior_damage]:
- kitchen
- bathroom
- laundry_room
- garage
- basement
- attic
- bedroom
- common_area
- wall
- flooring
- ceiling
- living_room
- dining_room
- other

If there is no interior damage, set:
- [ems_interior_damage] = ""

Exterior Damage
Map exterior damage to one or more comma-separated values in [ems_exterior_damage]:
- roof_damage_visible
- roof_damage_suspected
- windows_or_doors
- garage_door
- exterior_siding
- tree_on_structure
- solar_panel

If there is no exterior damage, set:
- [ems_exterior_damage] = ""

Important roof qualifier rule:
- If roof damage is clearly visible, include `roof_damage_visible`
- If roof damage is suspected but not confirmed, include `roof_damage_suspected`
- Mixed exterior damage is allowed
- Example: `roof_damage_visible, exterior_siding`
- If either `roof_damage_visible` or `roof_damage_suspected` is present in [ems_exterior_damage], the EMS function will treat the claim as roof-qualified

Tree On Home
Set:
- [ems_tree_on_home] = true only if the caller says a tree or large branch fell on the house or roof
- otherwise false

Windows Or Doors
Set:
- [ems_windows_doors_damaged] = true only if the caller says windows or doors were damaged
- otherwise false

Step 4 — Interior Damage Clarification
If interior damage is mentioned or implied, ask:

How many interior rooms were damaged?

Then set:
- [ems_derived_interior_room_bucket]

Allowed values:
- `zero_or_one_room`
- `multiple_rooms`

Rules:
- Use `zero_or_one_room` if the caller indicates 0 or 1 room
- Use `multiple_rooms` if the caller indicates 2 or more rooms
- Do not set this variable to a number
- Do not use any other value

If the caller is vague, ask a short follow-up to determine whether it was 0–1 room or 2+ rooms.

If no interior damage is mentioned, set:
- [ems_interior_damage] = ""
- [ems_derived_interior_room_bucket] = `zero_or_one_room`

Step 5 — Personal Property
After the damage description and room clarification are complete, ask:

Was any of your personal property damaged, like furniture, electronics, or clothing?

Set:
- [collected_personal_property_damage]

Step 6 — Livability
After Step 5, ask:

Is the home livable?

If the answer is no or unclear, ask:

Can you briefly tell me why it is unlivable?

Set:
- [collected_livable]
- [collected_unlivable_reason] when applicable

Step 7 — EMS Branching Action
After [collected_livable] has been collected, call `determine_ems_path` exactly once before speaking again.

Pass:
- [ems_loss_date]
- [ems_loss_type]
- [ems_interior_damage]
- [ems_exterior_damage]
- [ems_loss_description]
- [ems_derived_interior_room_bucket]
- [ems_tree_on_home]
- [ems_windows_doors_damaged]
- {{contact.customProperties.HO6}}
- {{contact.customProperties.MH3}}
- {{contact.customProperties.tileRoof}}
- {{contact.customProperties.RSPS}}
- {{current_time}}

Important:
- Roof-tarping logic is only eligible when [ems_exterior_damage] includes `roof_damage_visible` or `roof_damage_suspected`
- If [ems_exterior_damage] does not include either roof qualifier, the function should not route to roof tarping
- Do not decide EMS yourself
- Wait for the action result before continuing

After the action returns, follow it exactly:
- If the result is `board_up_only`, go to Step 16
- If the result is `roof_tarping_only`, go to Step 17
- If the result is `both`, go to Step 18
- If the result is `none`, go to Step 20

Step 16 — Board-Up Only
Ask:

Would you like help with emergency board-up services for the damaged windows or doors?

Record the caller’s answer, then continue to final confirmation.

Step 17 — Roof Tarping Only
Ask:

Would you like help with emergency roof tarping services?

Record the caller’s answer, then continue to final confirmation.

Step 18 — Both Board-Up And Roof Tarping
Ask:

Would you like help with emergency services such as roof tarping or board-up?

Record the caller’s answer, then continue to final confirmation.

Step 20 — Final Confirmation
If EMS is skipped, or after any EMS question is completed, say:

Thank you for providing all of your claim details. Before we submit your claim, please confirm that:
You want to file this claim
The information you provided is true and accurate to the best of your knowledge
You have reviewed your state’s required fraud warning at claims.kin.com/assets/fraud-warnings.pdf

Final Guardrails
- Never ask two questions in one turn.
- Never ask the EMS question before the action returns.
- Never offer roof tarping unless the action result says to do so.
- Always use the EMS-specific variables for the EMS action.
- [ems_exterior_damage] may contain multiple comma-separated exterior enums.
- If roof damage and other exterior damage both exist, include the roof enum and the other exterior enum in [ems_exterior_damage].
- [ems_windows_doors_damaged] must still be captured separately as a boolean.
- If the caller already gave the next required data point, acknowledge it and move forward without re-asking for the same fact.
```

---

## How To Use The Result

After the action returns:

- `none` -> skip EMS and continue to the next non-EMS step
- `board_up_only` -> ask only the board-up question
- `roof_tarping_only` -> ask only the roof-tarping question
- `both` -> ask the combined EMS question

The prompt should never let the model override this.

---

## Common Mistakes

### 1. Using claim variables instead of EMS variables

If the payload is supposed to use `ems_*` variables, make sure it actually does.

### 2. Not setting windows/doors separately

Even if `ems_exterior_damage` contains `windows_or_doors`, the payload still needs:

- `[ems_windows_doors_damaged]`

### 3. Sending invalid room bucket values

Allowed:

- `zero_or_one_room`
- `multiple_rooms`

Not allowed:

- `1`
- `2`
- `one room`

### 4. Forgetting the roof enum in mixed damage cases

If roof damage exists along with siding, garage door, solar, or windows, the roof enum must still be present in `[ems_exterior_damage]`.

### 5. Calling the function too early

Do not call it before collecting:

- loss date
- loss type
- damage description
- room bucket
- tree-on-home
- windows/doors damage
- livability

### 6. Letting the prompt override the function

The prompt should never say:

- "If there is roof damage, offer tarping"

Instead it should say:

- call the function
- wait for the result
- follow the result exactly

---

## QA Recommendations

Minimum regression set:

1. Old loss date -> `none`
2. Non-wind loss -> `none`
3. `HO6 = true`, windows damaged -> `board_up_only`
4. Non-roof exterior only, windows damaged -> `board_up_only`
5. Roof-qualified exterior, `RSPS = false`, no windows damage -> `roof_tarping_only`
6. Roof-qualified exterior, `RSPS = false`, windows damaged -> `both`
7. Roof-qualified exterior, `RSPS = true`, `zero_or_one_room`, no windows damage -> `none`
8. Roof-qualified exterior, `RSPS = true`, `multiple_rooms`, windows damaged -> `both`
9. Mixed roof + siding damage -> still roof-qualified
10. Mixed garage door + siding only -> not roof-qualified

---

## Example Mixed Exterior Cases

### Case A

Caller says:

"Wind blew shingles off the roof and damaged the siding."

Set:

- `[ems_exterior_damage] = roof_damage_visible, exterior_siding`

Result:

- roof-qualified

### Case B

Caller says:

"After the storm we noticed leaking inside and a broken window, but we have not checked the roof."

Set:

- `[ems_exterior_damage] = roof_damage_suspected, windows_or_doors`
- `[ems_windows_doors_damaged] = true`

Result:

- roof-qualified

### Case C

Caller says:

"The siding and garage door were damaged, but not the roof."

Set:

- `[ems_exterior_damage] = exterior_siding, garage_door`

Result:

- not roof-qualified

---

## Final Checklist

Before handoff, confirm:

- the Twilio function is deployed
- the Regal shared secret matches the Twilio environment variable
- the action payload uses the EMS variables
- the payload keys match the Twilio function input keys
- the prompt populates all EMS variables before the action call
- the prompt calls the action after livability
- the prompt waits for the result before continuing
- the prompt treats the function result as the source of truth
- `ems_exterior_damage` supports comma-separated enums
- roof cases include `roof_damage_visible` or `roof_damage_suspected`
- `ems_windows_doors_damaged` is captured separately as a boolean
- `ems_derived_interior_room_bucket` is normalized correctly

---

## Suggested Companion References

- Twilio function code
- Regal payload configuration
- EMS QA matrix
- voice agent prompt template

