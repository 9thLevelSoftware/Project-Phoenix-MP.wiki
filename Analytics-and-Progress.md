# Analytics And Progress

Analytics turns workout history into progress views, PRs, readiness, and training feedback. Select the correct profile before reviewing your results. See [[What's New]] for release availability of newer features.

## Main Analytics Areas

The bottom navigation includes **Analytics** and **Smart Insights**.

Open **Analytics** and choose **Dashboard**, **Progress**, or **History**. Analytics includes:

- Workout history.
- Progress views.
- Personal records.
- Exercise detail pages.
- Export/import tools for history and PR data.

Smart Insights includes:

- Readiness and training suggestions.
- Snapshot, Trends, Diagnostics, and Actions organization.
- Muscle-group and weekly-volume analysis.
- Time-of-day average-intensity analysis.

Suggestions depend on recorded history and available measurements; missing data is not proof that you are fully recovered.

## History

History shows completed sessions and grouped routine sessions. You can filter by recent time periods and open session details.

History cards can include:

- Exercise or routine name.
- Date/time.
- Mode.
- Weight, reps, volume, and duration.
- PR indicators.
- Set summary details.
- Biomechanics or quality summaries when available.

## Personal Records

Project Phoenix tracks PRs by exercise and mode. PRs include:

- Max weight.
- Max volume.
- Estimated 1RM.
- Combined, concentric, and eccentric phases where supported.
- Cable-aware display so per-cable and total-load semantics stay consistent.

Routine exercises can use **% of PR** targets. Their scaling basis can be max-weight PR, max-volume PR, or estimated 1RM. A profile-specific exercise training baseline can be used as fallback when no matching PR exists. A training baseline is not itself a personal record.

## Exercise Detail And 1RM

Exercise detail pages show:

- Estimated 1RM.
- 1RM progression.
- Volume progression.
- Exercise-specific history.
- A path to VBT-based 1RM assessment when connected to the trainer.

The **Assess 1RM** Launch Pad action opens a picker-based assessment flow. Exercise detail can also start assessment for a specific exercise.

### Understand The Numbers

Rep-based estimated 1RM, velocity-estimated 1RM, and actual max-weight PRs are different measurements. Do not treat one as a tested maximum or relabel it as another. Trainer weight is **per cable** unless explicitly labeled total; compare like-for-like exercises, modes, and units.

Exercise Insights are also available from **Profile** after choosing an exercise. The assessment flow needs suitable trainer connection and measurements; an estimate is not a requirement to attempt a maximal lift.

### Polar Session Data (Where Available)

A session with recorded Polar H10 data can show heart-rate and movement summaries. Recovery measurements appear only when their observation window completed; missing values are not zero. These are training measurements, not clinical assessments. They stay local or in file backups, not Phoenix Portal. See [[Integrations-and-Sync]] before moving devices.

## Readiness And Smart Suggestions

Smart Insights is designed to help answer:

- What muscle groups have been trained recently?
- Is volume trending up or down?
- Are readiness cutoffs suggesting a lighter day?
- Are there actions worth taking before the next session?

Treat suggestions as training context, not medical advice.

## Badges And Gamification

**Profile → Workout Behavior** can enable or disable gamification. When enabled, the Badges screen shows achievements and streak-style progress.

Backups include earned badges, streak history, and gamification stats so they can be restored with the rest of your data.
