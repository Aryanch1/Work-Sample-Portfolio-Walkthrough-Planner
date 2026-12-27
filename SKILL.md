---
name: Work Sample Portfolio Walkthrough Planner
description: "Scripts a five minute walkthrough of one work sample: problem, choices, tradeoffs, and result, for portfolio interviews. Trigger with /work-sample-portfolio-walkthrough-planner, or in plain words such as use Work Sample Portfolio Walkthrough Planner for this. Help trigger: /work-sample-portfolio-walkthrough-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Work Sample Portfolio Walkthrough Planner

Author: Aryanmouli Cherupalli

Theme: January Job Hunt and Interview Preparation

Scripts a five minute walkthrough of one work sample: problem, choices, tradeoffs, and result, for portfolio interviews.

## How to trigger this skill

**Command style**

- `/work-sample-portfolio-walkthrough-planner`
- `/work-sample-portfolio-walkthrough-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Work Sample Portfolio Walkthrough Planner for this"
- "Scripts a five minute walkthrough of one work sample: problem, choices, tradeoffs, and result, for portfolio interviews."
- "Run /work-sample-portfolio-walkthrough-planner on my details"

**Help style** - hear what this skill does without running it:

- `/work-sample-portfolio-walkthrough-planner help`
- "What does /work-sample-portfolio-walkthrough-planner do?"
- "What does this skill do?"
- "Explain the Work Sample Portfolio Walkthrough Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. chosen work sample
2. decisions made
3. measurable result

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Open with the problem and constraints in two sentences.
2. Explain two key choices and what was rejected.
3. Show the result with numbers the user can defend.
4. Prepare answers for the three likeliest follow up questions.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
WORK SAMPLE PORTFOLIO WALKTHROUGH PLANNER RESULT
Opening framing: <...>
Key choices: <...>
Result evidence: <...>
Follow up answers: <...>
```

## Honesty rules

- Never claim credit for team work that was not yours; name your part precisely.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Sample: checkout redesign. Choices: guest checkout, fewer form fields. Result: completion up 18 percent.

Output:

```
WORK SAMPLE PORTFOLIO WALKTHROUGH PLANNER RESULT
Opening framing: Opening: mobile checkout abandonment was the problem, small team, six weeks.
Key choices: Choices: guest checkout added; form cut from nine fields to five.
Result evidence: Result: completion up 18 percent in the month after launch.
Follow up answers: Follow ups prepared on testing, analytics, and what failed first.
```
