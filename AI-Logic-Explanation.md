# MindPatch AI Logic and Five-Day Adaptation

## Purpose

The AI planner is a conceptual simulation showing how MindPatch could use user-provided mood scores, screen-time information, time of day, routine patterns, and activity responses to recommend manageable wellness actions.

The assignment does not require a trained or deployed AI model. This project demonstrates predefined conditional rules and an illustrative behaviour log.

## Inputs

- Mood score (1–5)
- Screen-time duration
- Time of day
- Routine or usage pattern, including sleep window
- Previous suggestions
- Whether the user completed, postponed, or skipped an activity

## Decision logic

The assignment gives this example rule:

```text
IF mood score < 3 AND screen time > 2 hours:
    suggest a 20-minute break
```

The flowchart expands the concept into a reset path and a preventive path. Suggestions can include a short walk, breathing, an offline activity, a screen-free bedtime routine, or gratitude reflection. A suggestion is an invitation, not an instruction; the user can accept, snooze, or dismiss it.

## Flowchart sequence

1. Collect mood, screen-time, time-of-day, and routine inputs.
2. Compare the current inputs with the user's usual routine.
3. Decide whether a reset may be useful.
4. Build a personal plan with a manageable activity.
5. Send a timely, optional, non-repetitive nudge.
6. Record whether the user completed, postponed, or skipped the activity.
7. Update the activity log.
8. After five days of data, review recurring usage times, helpful activities, and skipped nudges.
9. Ask whether the routine appears to have improved in the illustrative model.
10. Keep successful habits or make goals easier and adjust timing, then adapt the next plan.

## Five-day illustrative simulation

The workbook `MindPatch_5_Day_AI_Adaptation_Simulation.xlsx` contains three sheets:

- `5-Day Behaviour Log`
- `5-Day Pattern Analysis`
- `Adapted Day 6 Plan`

The example records evening usage patterns, mood scores, recommendation responses, and completion outcomes. The sample pattern points toward a shorter wind-down activity and a contextual reminder on Day 6.

**Data note:** These five-day records are illustrative simulated data, not measurements from actual users or a live app deployment.

## Contextual nudges

Example: “You usually take a break around this time. Would a 10-minute screen-free reset help?”

Nudges should be limited, optional, and sensitive to preferences. Avoid guilt-inducing language, persistent alerts, or implying that the application knows more about a user than the entered data supports.

## Ethical and design considerations

- Collect only information needed for the feature.
- Explain why a recommendation appears.
- Give users control over reminders and personal entries.
- Do not infer a diagnosis from mood scores.
- Do not claim that screen time caused a mood change.
- Treat journal entries and personal wellbeing information as sensitive.
- Make suggestions adaptable and easy to dismiss.

## Limitations and possible future integrations

The current concept demonstrates rule-based decision-making, not machine learning. Future integrations such as device screen-time data, calendar context, wearable data, or sentiment analysis would require explicit consent, clear explanations, data minimisation, and careful privacy review.
