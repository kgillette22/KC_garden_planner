# Plot Size Function Specification

## Status

Implemented. GitHub Pages deployment is pending.

## Purpose

Let gardeners describe a garden as one or more measured beds or plots instead
of entering only a total square-foot value. The planner calculates one combined
garden estimate from those spaces while retaining each space's bed type for
spacing calculations.

Example:

- Four raised beds, each 4 ft × 8 ft: 4 × 4 × 8 = 128 sq ft
- One in-ground plot, 10 ft × 10 ft: 1 × 10 × 10 = 100 sq ft
- Combined garden area: 228 sq ft

The planner applies the selected vegetable, herb, and flower percentages to
that combined area and generates one plan. It does not create a planting map or
require gardeners to assign crops to individual beds.

## Product decisions

- Keep direct square-foot entry as a quick-entry option.
- Add a measured-spaces option for users who know the size and number of their
  beds or plots.
- Pool all spaces into one garden-wide estimate and one crop list.
- Keep each space's type (raised bed or in-ground) so estimates can use the
  applicable spacing rules.
- Use one shared crop selection for the whole garden. Automatically estimate
  how the selected crops fit across the listed space types.
- Keep the current crop-mix percentages. The percentages apply to the combined
  area, not separately to each bed or plot.
- Make clear that the result is an estimate, not a physical layout.

## User experience

### Area input modes

Provide two clearly labeled modes:

1. **Total square feet** — the current square-foot input and bed-type selection.
2. **Beds and plots** — a list of measured spaces.

Keep the current total-area mode available for irregular or already-measured
gardens. Switching modes must not silently erase the values entered in the
other mode.

### Measured-space rows

Each row contains:

- Quantity: a positive whole number.
- Length: a positive number of feet.
- Width: a positive number of feet.
- Space type: raised bed or in-ground.
- A calculated row subtotal.
- A control to remove the row.

Provide an **Add another space** control. Rows may have identical dimensions
and type; quantity is a convenient way to describe repeated beds.

Show a live summary containing:

- Total square feet across all rows.
- Raised-bed and in-ground subtotals.
- Each row's quantity, dimensions, type, and calculated subtotal.

For the example above, show 228 sq ft total, with 128 sq ft raised-bed area and
100 sq ft in-ground area.

### Plan presentation

The generated plan remains a single garden-wide plan with the shared crop
checklist. Display the combined area and raised/in-ground area breakdown in the
summary. Space-use and plant-count details must retain enough type-specific
information for users to understand how the estimates were calculated.

Tell users that crop allocation is automatic and that the planner does not
place particular crops into particular beds.

## Calculation rules

### Area

For each measured-space row:

`row area = quantity × length in feet × width in feet`

The combined area is the sum of all row areas. Compute from the entered
dimensions without intermediate rounding; round only for display.

For each type `t` (raised bed or in-ground):

`type area[t] = sum of row areas whose type is t`

For each crop category `c` (vegetables, herbs, flowers):

`category area[t, c] = type area[t] × mix percentage[c] ÷ 100`

The sum of category areas across types must equal the corresponding share of
the combined garden area.

### Crop estimates and fit

- Use the same selected crops and category percentages across the whole
  garden.
- Estimate each type's share proportionally to its area, applying raised-bed
  or in-ground spacing as appropriate.
- Combine type-specific plant estimates into the single garden-wide plan, while
  retaining the per-type breakdown in space-use details.
- Assess fit independently for each non-empty bed-type pool. The overall fit
  status is the worst status among those pools; unused area in one type must
  not hide an over-capacity result in another type.
- In measured-spaces mode, report an over-capacity result and let users adjust
  their crop selections or mix themselves. Do not offer the single-pool
  automatic crop/mix suggestion used by total-area mode.

The estimates remain area-based. The planner does not guarantee that a crop
will fit in the physical shape of a particular bed.

## Validation and empty states

- Quantity must be a whole number greater than zero.
- Length and width must be finite values greater than zero.
- Each row must have a selected space type.
- At least one complete, valid row is required to generate a plan in measured
  spaces mode.
- The combined measured area must not exceed the current 100,000 sq ft planner
  maximum.
- Show an inline, understandable error for invalid or incomplete measured
  rows. Do not silently skip invalid rows or treat them as zero area.
- Disable plan generation while the measured-space list is invalid or empty.
- In total-area mode, preserve the current square-foot input's minimum and
  maximum constraints and prevent plan generation for invalid area.
- Display the calculated combined square footage using the planner's existing
  display precision.

## State and compatibility

- Preserve the current square-foot mode and its existing behavior.
- Save and restore measured-space rows, their quantities, dimensions, and
  types.
- Continue loading existing saved planner state that contains only total square
  feet and a single bed type. Such state must open in total-area mode with its
  existing values and selections intact.
- Switching modes must not discard the inactive mode's entered values.

## Acceptance criteria

1. A user can choose between total-area entry and measured-spaces entry.
2. A user can enter four 4 × 8 ft raised beds and one 10 × 10 ft in-ground
   plot.
3. The example calculates 228 sq ft total, 128 sq ft raised, and 100 sq ft
   in-ground.
4. With a 60% / 20% / 20% mix, the example reports 136.8 sq ft vegetables,
   45.6 sq ft herbs, and 45.6 sq ft flowers in total.
5. Type-specific category areas sum to the corresponding combined category
   areas.
6. Raising or lowering the crop-mix sliders continues to total 100% and
   updates the measured-space estimates.
7. Raised-bed and in-ground spacing both affect the generated estimates when
   both types are present.
8. The result is one plan with a shared crop list; no per-bed crop assignment
   is required.
9. Invalid or incomplete measured rows and a combined area over 100,000 sq ft
   prevent plan generation and show an actionable validation message. Invalid
   total-area values also prevent plan generation.
10. Existing saved total-area planner state still loads and behaves as before.
11. In measured-spaces mode, the fit status reflects the worst bed-type pool
    and no total-area automatic suggestion is offered.

## Out of scope

- A visual map or to-scale arrangement of beds.
- Assigning individual crops to particular beds or plots.
- Non-rectangular shapes, curved beds, or area deductions for paths.
- Units other than feet in the first version.
- Separate crop-mix percentages for each bed or plot.

## Change log

- **2026-12-13:** Updated the proposed requirements to describe the implemented
  controls, validation, per-type fit behavior, and current local `main` status.
