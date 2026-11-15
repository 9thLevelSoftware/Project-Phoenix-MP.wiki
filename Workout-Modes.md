# Workout Modes

Project Phoenix supports the main Vitruvian workout modes exposed by the app and trainer protocol. Mode availability can vary by exercise type; cable-only settings are hidden for bodyweight exercises.

## Old School

Classic fixed-resistance lifting. Use it when you want predictable load through the rep and simple progression.

Common use:

- Strength work.
- Learning a movement.
- Testing whether connection and load control are stable.

## Pump

Pump changes resistance based on movement speed. It is better suited to higher-rep work where you want responsive resistance rather than a fixed-feel set.

Common use:

- Hypertrophy sets.
- Higher-rep accessories.
- Fast but controlled reps.

## TUT

Time Under Tension is intended for controlled movement with sustained resistance.

Common use:

- Slower controlled reps.
- Technique work.
- Consistent rep timing.

## TUT Beast

TUT Beast is a more intense TUT variant. In the app it is selected as a TUT sub-option.

Common use:

- Advanced tempo work.
- Shorter sets with a harder feel.
- Controlled overload when normal TUT is too easy.

## Eccentric Only

Eccentric Only focuses load on the lowering phase. Use it conservatively because eccentric work can be more fatiguing than it feels during the set.

Common use:

- Negative-focused accessories.
- Plateau work.
- Controlled eccentric overload.

## Echo

Echo adapts resistance to your output instead of using a fixed programmed working weight.

Echo levels:

- **Hard**
- **Harder**
- **Hardest**
- **Epic**

Echo eccentric load options shown in the app include:

- 0%
- 50%
- 75%
- 100%
- 110%
- 120%
- 130%
- 140%
- 150%

These percentages configure Echo eccentric load. They are not percentages of your PR or a combined two-cable weight. Increase conservatively.

## Mode Notes

- PRs are tracked by exercise and mode, with phase-aware PR support for combined, concentric, and eccentric work.
- Echo set summaries include warmup, working, burnout, and peak-weight information when available.
- Bodyweight exercises use bodyweight and accessory-load handling instead of cable-only controls.
- If a mode behaves unexpectedly, capture Connection Logs and Machine Diagnostics before filing an issue.

## Modes Versus Workout Flows

**Just Lift is a workout flow, not a separate resistance mode.** Its mode picker offers Old School, Pump, TUT (with Standard/Beast options), and Echo. Single Exercise and routine configuration expose their applicable mode controls, including Eccentric Only.

Fixed resistance is entered **per cable**. A rep target, AMRAP (as many reps as possible), and a duration are set-ending choices, not resistance modes. AMRAP does not automatically stop merely because a rep target was reached. Bodyweight exercises use timed sets instead of cable-mode configuration.
