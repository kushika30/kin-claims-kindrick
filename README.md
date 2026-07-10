# Kindrick EMS Function Documentation

This document explains the `determine_ems_path` function in plain language for Kin stakeholders. It is written for business users, operations teams, QA, and anyone reviewing how the SMS claim intake flow works without needing to read code.

## What This Function Does

The function decides whether the SMS claims agent should ask the customer about emergency mitigation services, and if so, which EMS question to ask.

It does not talk to the customer directly.

It does not file the claim.

It only makes one routing decision:

- Skip EMS entirely
- Ask about board-up only
- Ask about roof tarping only
- Ask about both board-up and roof tarping

## Why This Function Exists

Without this function, the SMS agent would have to reason through several business rules on its own. That makes outcomes less consistent.

This function makes the EMS decision in a deterministic way so the same inputs always produce the same result.

## Where It Fits In The SMS Flow

The SMS agent collects claim details in this order:

1. Cause of loss
2. Date of loss
3. Damage description
4. Whether the home is livable

Immediately after livability is collected, the agent calls `determine_ems_path`.

The function returns the EMS routing result, and the agent uses that result to decide the next step.

## What The Agent Does With The Result

The function returns one of four possible `ems_path` values:

- `none`
- `board_up_only`
- `roof_tarping_only`
- `both`

The SMS agent then maps those to the next step:

- `none` -> skip EMS and go to the final confirmation step
- `board_up_only` -> ask the board-up question
- `roof_tarping_only` -> ask the roof tarping question
- `both` -> ask the combined board-up and/or roof tarping question

## Business Rules In Plain English

The function evaluates the claim in the following order.

### Rule 1: Date of Loss

The loss must be within 7 days.

If the loss is older than 7 days, the function returns:

- `ems_path = none`

### Rule 2: Cause of Loss

The loss type must be `Wind`.

If the cause is anything other than `Wind`, the function returns:

- `ems_path = none`

Examples that will skip EMS:

- `Water Damage`
- `Hail`
- `Flood`
- `Fire`

### Rule 3: Early Step 14 Flags

If any of the following are true, the function goes to the narrower Step 14-style check:

- HO6 is true
- MH3 is true
- Tree on home is true
- Tile roof is true

At that point:

- If windows or doors are damaged, return `board_up_only`
- If windows or doors are not damaged, return `none`

### Rule 4: RSPS and Window/Door Check

RSPS does not mean the function should immediately offer both services.

The intended business logic is:

If RSPS is false:

- Roof damage can support roof tarping
- The function should still check whether windows or doors are damaged
- If only roof damage exists, return `roof_tarping_only`
- If only windows or doors are damaged, return `board_up_only`
- If both roof damage and windows or doors damage exist, return `both`

If RSPS is true:

- The function uses interior room count to decide whether roof tarping is eligible
- The function should still check whether windows or doors are damaged before deciding the final EMS path

### Rule 5: Interior Damage Count When RSPS Is True

If RSPS is true and there are 0 or 1 interior damage areas:

- Roof tarping should not be offered based on room count
- The function should still do the windows/doors check
- If windows or doors are damaged, return `board_up_only`
- If windows or doors are not damaged, return `none`

If RSPS is true and there are 2 or more interior damage areas:

- Roof tarping is eligible
- The function should still do the windows/doors check
- If windows or doors are damaged, return `both`
- If windows or doors are not damaged, return `roof_tarping_only`

## Inputs The Function Uses

The function uses the following values from the SMS conversation and contact profile.

### Conversation Values

- `loss_date`
- `current_time`
- `loss_type`
- `interior_damage`
- `windows_doors_damaged`
- `tree_on_home`

### Contact Profile Values

- `HO6`
- `MH3`
- `tileRoof`
- `RSPS`

## Expected Input Formats

### `loss_date`

Expected format:

- `YYYY-MM-DD`

Example:

- `2026-07-09`

This is important. The date should already be normalized by the SMS agent before it calls the function.

### `current_time`

The function currently supports either of these:

- ISO timestamp, such as `2026-07-10T14:00:00Z`
- Regal-style human readable time, such as `Friday, July 10, 2026 at 03:04:56 PM UTC`

### `loss_type`

This should match the loss type chosen by the SMS agent.

The function treats this value case-insensitively for the purpose of checking whether it is `Wind`.

These all behave the same:

- `Wind`
- `wind`
- `WIND`

Any non-wind value will skip EMS.

### `interior_damage`

This should be a comma-separated list of interior damage values.

Examples:

- `""`
- `ceiling`
- `kitchen,bedroom`
- `kitchen, bedroom, ceiling`

Spacing after commas does not matter. The function trims spaces before counting rooms.

### Boolean Fields

These fields are treated as booleans:

- `ho6`
- `mh3`
- `tree_on_home`
- `tile_roof`
- `rsps`
- `windows_doors_damaged`

The function treats these values as `true`:

- `true`
- `yes`
- `1`

The function treats everything else as `false`, including:

- `false`
- `no`
- `0`
- empty string
- `None`
- `none`
- `False`

This behavior is intentionally forgiving, but it means values like `None` are effectively treated as false.

## Case Sensitivity

### Not case-sensitive

- `loss_type` for the wind check
- boolean-like values such as `True`, `TRUE`, `yes`, or `FALSE`

### Effectively case-sensitive in business meaning

- Interior damage values should still be sent in the expected standard format from the SMS agent, even though the room count logic mainly just counts entries
- Contact property names in Regal and Twilio should match exactly at the configuration level

## What Happens On Failure

If the function cannot use the input correctly, it returns an error instead of an EMS path.

Common failure modes:

### Missing Required Fields

The function returns HTTP 400 if any of these are missing:

- `loss_date`
- `current_time`
- `loss_type`
- `windows_doors_damaged`
- `tree_on_home`

### Unparseable Dates

The function returns HTTP 400 if it cannot parse:

- `loss_date`
- `current_time`

### Missing Shared Secret

The function returns HTTP 500 if the Twilio environment variable `REGAL_SHARED_SECRET` is not set.

### Invalid Shared Secret

The function returns HTTP 401 if the inbound `x-regal-secret` header does not match the configured shared secret.

### Unexpected Internal Error

The function returns HTTP 500 if something unexpected happens during processing.

## What The SMS Agent Does If The Function Fails

The prompt currently tells the SMS agent:

- If the function fails or returns an error, go directly to Step 20

In practical terms, that means:

- the agent skips EMS
- the agent continues to claim confirmation

This is a safe fallback behavior because it avoids offering the wrong EMS option when the system is uncertain.

## How To Tell Whether The Function Was Called

You can tell the function was called if any of the following are available:

- Regal test logic shows an action invocation for `determine_ems_path`
- Regal shows the request payload and action result
- Twilio debug response shows the `debug` block
- Backend or Datadog logs show an outbound call to the Twilio endpoint

## How The SMS Agent “Picks This Up”

The SMS agent does not automatically know the EMS path.

Instead, it does this:

1. Collect the required conversation data
2. Call `determine_ems_path`
3. Read the returned `ems_path`
4. Continue to the correct next step

This means the function only works correctly if both pieces are correct:

- the prompt must clearly instruct the agent to call the function
- the custom action configuration must correctly send the right payload fields

## Examples

### Example 1: Skip EMS

Input summary:

- Loss date within 7 days
- Loss type = `Water Damage`

Result:

- `ems_path = none`
- `next_step = 20`

Reason:

- only wind losses continue into EMS logic

### Example 2: Board-Up Only

Input summary:

- Loss type = `Wind`
- Within 7 days
- Windows or doors damaged = true
- HO6 = true

Result:

- `ems_path = board_up_only`
- `next_step = 16`

### Example 3: Roof Tarping Only

Input summary:

- Loss type = `Wind`
- Within 7 days
- No early Step 14 flags
- RSPS = true
- Interior damage = `kitchen,bedroom`
- Windows or doors damaged = false

Result:

- `ems_path = roof_tarping_only`
- `next_step = 17`

### Example 4: Both

Input summary:

- Loss type = `Wind`
- Within 7 days
- No early Step 14 flags
- RSPS = false

Result:

- `ems_path = both`
- `next_step = 18`

## QA Checklist

When validating the behavior, confirm:

- the action was invoked
- the request payload matches the conversation
- `loss_type` is what the agent actually mapped
- booleans were normalized as expected
- `current_time` was parseable
- the returned `ems_path` matches the business rules

## Operational Notes

### Important Configuration Detail

In Regal:

- prompt variables may use bracket notation such as `[collected_loss_date]`
- custom action payload values still need Regal handlebar syntax such as `{{variables.collected_loss_date}}`

These are not interchangeable.

### Debug Mode

If Twilio `DEBUG_MODE=true`, the function includes extra debugging detail in the response:

- raw received payload
- normalized values
- chosen route

This is useful for QA and troubleshooting but should be treated as internal debugging information.

## Suggested Audience

This document is appropriate for:

- Kin operations
- product managers
- QA
- implementation teams
- support teams reviewing behavior

It is not written for policyholders or external customers.
