# Routines And Supersets

Routines let you pre-build workouts so you can move through exercises without configuring every set from scratch.

## Routine Basics

A routine can include:

- Exercise name and exercise library mapping.
- Mode, weight, reps, sets, and rest timing.
- Per-set rest timing when configured.
- Echo level and eccentric load for Echo sets.
- TUT/TUT Beast or Eccentric Only mode settings.
- Percent-of-PR weight targets when a PR exists.
- Superset grouping.

## Creating A Routine

1. Open **Workout**.
2. Tap **Routines**.
3. Create a new routine or edit an existing one.
4. Add exercises from the library.
5. Configure each exercise's mode, weight, reps, sets, rest, and optional advanced fields.
6. Save the routine.

The editor supports reordering exercises and preserving superset order. When routine structure changes, the app normalizes ordering so supersets remain contiguous and runnable.

## Routine Groups

Routine groups organize your saved routines. The Routines screen shows ungrouped routines first, then routines under named groups.

You can:

- Create groups.
- Rename groups.
- Delete groups.
- Move routines into or out of groups.
- Collapse and expand group sections.

## Copy, Move, And Duplicate

The routine list supports selection workflows for managing routines:

- **Duplicate** creates a local copy of selected routines.
- **Move to profile** transfers selected routines to another profile.
- **Copy to profile** keeps the original and creates a copy in another profile.
- **Move to group** organizes routines inside routine groups.

Supersets are deep-copied when duplicating routines so the copied routine does not share internal superset IDs with the original.

## Supersets

A superset is a first-class container inside a routine. It groups exercises that should be performed back-to-back.

Superset behavior:

- Superset exercises are kept together.
- You can reorder whole supersets among top-level routine items.
- You can reorder exercises within a superset.
- In-round transitions use the superset's shorter rest.
- At the end of the superset round, the app returns to the exercise rest timing.

Typical use:

- Pair opposing muscles.
- Combine accessories.
- Reduce workout time.

## Running A Routine

1. Open **Routines**.
2. Tap the routine.
3. Review the routine overview unless auto-start is enabled.
4. Start the first set.
5. Follow each Set Ready, Active Workout, Rest, and Summary step.
6. Finish on the Routine Complete screen.

If you leave during a routine, Project Phoenix may offer to resume or restart the routine depending on saved progress.

## Auto-Start And Rest Behavior

Settings includes **Auto-Start Routine** and countdown preferences. When auto-start is enabled and the trainer is connected, the app can skip the routine overview and move directly into the first set.

Rest behavior comes from the routine:

- Normal exercises use their configured rest.
- Superset transitions can use shorter superset rest.
- Per-set rest times are supported when enabled.
- Zero or very short rest should be used deliberately.
