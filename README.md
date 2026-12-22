# rirog

Clock page CLK2612221355B, published 2026-12-22 13:55 UTC.

rirog plans the feeding, proofing, and retarding schedule for a bakery's sourdough starters and levains. It works backwards from the first loaf out of the oven, so every culture is fed at the moment it will be most active on the bench.

## What it does

You describe each starter once: flour blend, hydration, feeding ratio, and the room temperature it usually lives in. rirog then builds a timeline for every bake on the production sheet. The timeline lists feeds, levain builds, bulk fermentation checkpoints, shaping, cold retard, and the final proof, each with a target clock time.

Temperature is the main input. rirog reads the proofer and walk-in probes and shifts the timeline when a room runs warm or cold. It never silently rewrites a schedule; it proposes the change and waits for the head baker to accept or reject it.

## Installation

Download the single binary from your bakery's internal mirror and place it on the prep-station laptop. rirog stores its state in a plain SQLite file beside the production sheet, so there is no server to run.

    chmod +x rirog
    ./rirog setup --sheet ./production.csv

## Quick start

Register a starter, then ask rirog for tomorrow's plan:

    rirog starter add --name rye-mother --flour "rye 60 / white 40" --hydration 100
    rirog plan --date tomorrow --sheet ./production.csv

The plan prints one row per bake with its earliest feed and latest shaping time. Anything marked with an exclamation point needs a person to confirm, usually because a probe reading was missing or the sheet has two bakes that compete for the same proofer shelf.

## Hydration and feeding

Each starter carries a target hydration and a feeding ratio, written as mother, flour, and water parts. rirog converts these into exact weights so that a feed for two kilograms of levain comes out the same way on every shift. Weights are rounded to five grams, and the rounding is shown on the plan so nobody is surprised at the bench.

When a starter has been refrigerated, rirog adds a warming feed before the first bake. The warming feed length depends on how long the jar spent cold, which is why the cold-storage log matters as much as the recipe.

## Retard windows

Cold retard is where most timing errors hide. rirog keeps a minimum and maximum window for every shape. The minimum protects flavour development, and the maximum protects the crumb from over-fermenting. If the planned window is squeezed to nothing, rirog says so instead of quietly shortening it.

## Commands

`rirog starter add` registers a culture. `rirog starter list` shows all of them with their last feed. `rirog plan` builds the timeline for a date. `rirog log feed` records a feed that actually happened, which improves the next plan. `rirog probe` reads the sensor files and prints current room temperatures.

## Troubleshooting

If a plan looks too early across the board, the room probe is probably reading low. Compare it against a handheld thermometer on the bench before changing any recipe values.

If the sheet fails to import, check that the bake times use the twenty-four hour format. rirog refuses to guess between morning and evening, because a seven o'clock shaping time entered as nineteen hundred would otherwise slip into the wrong shift.

## Design notes

rirog treats the starter as the clock and the sheet as a suggestion. Every change it proposes shows the reason in plain language, such as cooler room or late feed, so a new baker can learn the reasoning instead of memorising numbers. The timeline is recalculated from scratch each morning rather than patched in place.

## Licence

Free for use inside the bakery that deployed it. Recipe files are the property of the bakery and are never uploaded anywhere by the tool.
