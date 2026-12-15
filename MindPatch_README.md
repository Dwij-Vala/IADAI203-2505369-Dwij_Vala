# MindPatch
### A little better, every day.

**An AI-assisted digital wellness planner concept for students**

> From Empathy to Execution: Designing User-Centered AI Digital Solutions Prototype  
> CRS: Artificial Intelligence | Course: Critical and Creative Thinking  
> Student: Dwij Vala | Candidate Registration Number: 2505369

[Open the interactive Figma prototype](https://www.figma.com/proto/zS73SATLtb4PjEaEGJFxHm/Critical---Creative-Thinking-SA-Dwij-Vala?node-id=0-1&t=7lhRcGddt9QUlPRS-1)

---

## 1. Project overview

MindPatch is a student-focused digital wellness planner concept designed to help users understand their digital habits, reflect on their emotional state, and gradually build healthier routines. It brings mood logging, screen-time awareness, personalised detox suggestions, gratitude journaling, and habit tracking into one cohesive experience.

The aim is not to make students feel guilty about using technology or to impose strict restrictions. MindPatch uses supportive prompts and manageable activities to encourage more mindful technology use.

**Tagline:** A little better, every day.

## 2. The problem

Students may find it difficult to maintain a healthy balance between digital activities and personal well-being. Screen-time information, mood reflection, and wellness resources can be separate, making it harder to recognise personal patterns and turn awareness into achievable routines.

MindPatch brings these elements together in one accessible experience. It is intended to support self-awareness and gradual behaviour change. It is not designed to diagnose, treat, or replace professional mental-health support.

## 3. Primary research

A short exploratory survey was completed by **10 school students**. The sample is small and should not be treated as representative of all students.

| Finding | Result |
|---|---:|
| Respondents aged 15–17 | 80% |
| Reported 4 or more hours of daily screen time | 70% |
| Often or always used phone longer than intended | 90% |
| Often or always checked phone immediately after waking | 90% |
| Frequently or very frequently felt mentally exhausted after extended screen use | 60% |
| Reported at least some perceived impact on sleep | 80% |
| Rarely or never tracked their mood | 80% |
| Tried reducing screen time but struggled | 80% |
| Found personalised recommendations at least somewhat useful | 90% |
| Were positive or likely to try AI recommendations | 90% |

The most requested feature was screen-time monitoring (10 out of 10 responses). Mood tracking, personalised detox recommendations, and daily wellness tips each received 8 out of 10 responses. Habit tracking and rewards/achievements each received 7 out of 10.

Two free-text responses were: “It should actually help me to reduce my screentime.” and “Being more personalized.”

**Limitations:** The sample contained 10 school students, 80% of whom were aged 15–17. Data was self-reported, and open-ended responses were limited. The results describe these participants only and do not establish that screen time caused a particular mood, sleep, or health outcome.

See [survey analysis](documentation/research/survey-analysis.md) and [raw survey responses](documentation/research/primary-survey-raw.csv).

## 4. Research-informed design

The project explored digital well-being, digital fatigue, student routines, behaviour-change techniques, gentle nudges, and emotional design. The assignment also suggested a high-level review of Headspace, Forest, and Reflectly. The design direction draws on approachable wellness activities, reflection, visual progress, and manageable habits rather than restrictive rules.

See [secondary research notes](documentation/research/secondary-research.md), [competitor review](documentation/research/competitor-review.md), and [reference register](documentation/research/references.md).

## 5. Core features

| Feature | Purpose |
|---|---|
| **MoodSpace** | Give users a simple way to log and reflect on their mood. |
| **ScreenSense** | Let users enter or review screen-time information and notice usage patterns. |
| **MindAI** | Present supportive detox suggestions based on mood, screen time, time of day, and routine. |
| **Gratitude Garden** | Provide a place to record positive moments and reflections. |
| **HabitBloom** | Help users set small wellness goals and follow progress through streaks or rewards. |
| **Daily Dose** | Share short, practical wellness suggestions. |
| **Profile and Settings** | Provide a place for personal preferences and app settings. |

The five compulsory features in the selected MindPatch scenario are mood logging, a screen-time input dashboard, an AI-generated detox planner, a gratitude journal, and a habit tracker with rewards.

## 6. Visual identity

The visual direction is called **Midnight Editorial**. It uses a warm editorial visual language rather than a conventional pastel wellness palette.

| Token | Value |
|---|---|
| Deep Charcoal | `#191919` |
| Warm Cream | `#F3EBDD` |
| Burnt Orange | `#E47745` |
| Muted Gold | `#D5AD68` |
| Warm Grey | `#AAA39A` |
| Off White | `#FAF6EF` |

Typography: Playfair Display for headings, DM Sans for body text and labels, and Space Grotesk for statistics and numbers. The prototype design frame is iPhone 16 (393 × 852 px).

## 7. User-centred design process

1. **Empathise and define:** explore student digital-wellness experiences through secondary research and a small primary survey; synthesise findings into an empathy map, personas, and a problem statement.
2. **Ideate and sketch:** use How Might We questions and SCAMPER to develop features, navigation, and screen concepts.
3. **Prototype:** create a high-fidelity clickable Figma prototype.
4. **Simulate AI logic:** map decision rules and demonstrate an illustrative five-day adaptation scenario.
5. **Test and reflect:** gather informal feedback from three people and record the feedback, decisions, limitations, and iteration work still required.

Supporting materials are available in the `documentation/` folder.

## 8. Navigation concept

The main navigation concept includes Home, Mood, AI Planner, Journal, and Habits. Supporting areas such as ScreenSense, Daily Dose, and Profile are accessible from the main experience.

Planned user journey:

`Home → MoodSpace → ScreenSense → MindAI → Suggested activity → Gratitude Garden → HabitBloom`

This is the planned journey; the Figma prototype is the source of truth for the actual clickable interactions and screens.

## 9. AI logic simulation

MindPatch's AI planner is represented as a **rule-based educational simulation**, not a deployed or trained machine-learning model.

Example decision rule:

```text
IF mood score < 3 AND screen time > 2 hours:
    suggest a 20-minute break
ELSE:
    offer a preventive or routine-based suggestion
```

The flowchart also considers time of day, routine patterns, user response to a suggestion, and behaviour logs. The five-day example demonstrates how recommendations could be adjusted after observing patterns such as evening usage or activity completion.

![MindPatch AI logic flowchart](documentation/ai-logic/AI-Logic-Flowchart.png)

- [AI logic explanation](documentation/ai-logic/AI-Logic-Explanation.md)
- [Five-day behaviour log and adaptation workbook](documentation/ai-logic/MindPatch_5_Day_AI_Adaptation_Simulation.xlsx)

The five-day records are illustrative simulated data, not data collected from app users.

## 10. User testing and reflection

The prototype was shared with **three people**. All three responded positively to the overall application and said they would like to use the complete application when available. One person suggested a diary-like feature where users could freely write about feelings and thoughts.

The diary suggestion was not added to the current prototype. It is recorded as a possible future enhancement, subject to further feedback and privacy considerations.

The assessment asks for at least two documented design iterations with before-and-after visuals. Those iterations are **not claimed as complete** in this repository until genuine changes and supporting visuals have been added. See [testing notes](documentation/testing/usability-testing.md) and [iteration evidence guide](documentation/iterations/README.md).

## 11. Prototype screenshots

Add screenshots captured directly from the Figma prototype to the `screenshots/` folder. Use the actual screens, not concept diagrams or generated substitutes. The folder includes a checklist of the evidence to capture.

## 12. Limitations and future scope

- The primary survey included only 10 school students and is not representative of the wider student population.
- Screen-time and wellbeing information in the survey is self-reported.
- The five-day AI log is simulated and does not demonstrate measured effectiveness.
- The planner uses predefined rules rather than a trained model.
- The prototype is an educational design concept, not a clinically validated wellness tool.
- Future work could include testing with a larger and more diverse group, an optional free-writing diary, stronger accessibility evaluation, and (with explicit consent and privacy safeguards) integrations with device screen-time or calendar data.

## 13. Repository contents

```text
README.md

documentation/
├── research/       Primary survey, analysis, secondary research, competitor review, references
├── empathy/        Empathy map and two research-informed personas
├── ideation/       HMW questions, SCAMPER, user journey, and design requirements
├── ai-logic/       Flowchart, logic explanation, and five-day simulation workbook
├── testing/        User-testing record and reflection
└── iterations/     Before-and-after evidence checklist

screenshots/        Actual Figma screen captures to be added
prototype/          Figma prototype link
submission/         Final submission checklist
```

## 14. Academic project details

- **Student:** Dwij Vala
- **Candidate registration number:** 2505369
- **CRS:** Artificial Intelligence
- **Course:** Critical and Creative Thinking
- **School:** Add the official school name before final submission.

---

*MindPatch is an educational prototype concept. It is not a medical device, diagnostic tool, or substitute for professional care.*
