---
name: ai-learning-coach-skill
description: This skill should be used when a user wants to learn a new skill, technology, or subject with AI as a personal tutor and learning-system designer. It operationalizes a six-step closed-loop learning method (learning ladder to resource filtering to 20% core to AI examiner to one-page cheat sheet to Feynman feedback) and a five-stage competency map, and ships ready-to-use prompt templates for each step. Trigger when users say things like "用AI学XX", "怎么学XX技能", "帮我制定学习计划", "AI当我的老师/教练", "tenx learning", or ask to learn/master a topic faster with an AI coach.
agent_created: true
---

# AI Learning Coach

## Overview

Turn an AI assistant into a structured personal learning system instead of a search box. Apply a six-step closed loop plus a five-stage competency map so the learner always knows where they stand, what to study next, and whether they truly understand. Use this skill whenever a user wants to pick up or master any skill (technical or not) with AI guidance.

## When to use

- User wants to learn a new skill, technology, or subject and asks how to start or for a plan.
- User asks the AI to act as a tutor, teacher, or study coach.
- User wants practice materials, self-tests, cheat sheets, or Feynman-style review.
- User wants to map their current level and the path to mastery.
- User wants to organize learning output (mistake log, project log, knowledge cards) or set up a recurring self-test.

## Workflow: six-step closed loop

Execute the steps in order. Steps 4-6 form an inner iteration loop (test → compress → feedback) that repeats until the learner can teach the topic back.

### Step 1 — Build the learning ladder (map)
Before any study, ask the AI to decompose the target skill into 4-6 progressive levels from absolute beginner to independent practitioner. Each level must state: what to master, common mistakes, and the gate criteria to advance. This produces a "competency map" the learner returns to for orientation. Anchor the levels on the five-stage model defined in `references/prompts.md` (入门 → 进阶 → 熟练 → 精通 → 大神).

### Step 2 — Filter resources (cut noise)
Given abundant but messy resources, ask the AI to select the 5 most worthwhile resources for the topic, annotate each with audience, difficulty, how to use, and what to skip, then assemble them into a 7-day path. Principle: fewer resources that actually get used beat a large collection that is only bookmarked.

### Step 3 — Extract the core 20% (plan)
Ask the AI to identify the ~20% of content that drives 80% of real outcomes, then design a fixed-number study plan (e.g., 10 sessions x 2 hours) where each session ships with practice resources and review questions. This converts "learn a huge thing" into "finish today's 2 hours."

### Step 4 — AI examiner (test)
Have the AI quiz the learner one question at a time, easy to hard, scoring each answer, pointing out gaps, and re-explaining only what was missed. Stop only when the learner stalls. This exposes fake understanding ("I watched it, so I know") versus real understanding ("I can answer it").

### Step 5 — One-page cheat sheet (compress)
After each topic, ask the AI to compress it into one page: one-sentence definition, key concepts, real examples, common errors, a pre-use checklist, and 5 quick self-test questions. Built for 5-minute pre-exam / pre-interview / pre-project recall.

### Step 6 — Feynman feedback (close the loop)
Ask the AI to first explain a concept in words a 12-year-old understands, then have the learner explain it back; the AI flags vagueness, confusions, and "advanced words used without real grasp," and loops the learner back to re-explain. Anything that cannot be simply explained is not yet understood.

## Deliverables the skill should produce

- A competency ladder / five-stage map for the topic.
- A filtered resource list plus a short learning path.
- A session-by-session study plan with practice and review.
- AI examiner question sets and a knowledge-gap report.
- One-page cheat sheets per topic.
- A Feynman transcript proving the learner can teach it back.
- Optionally, a reusable template document (mistake log / project log / knowledge cards) and a recurring self-test automation.

## Resources

- `references/prompts.md` — copy-ready prompt templates for each of the six steps plus the five-stage definitions. Load this whenever generating prompts for the user or when the user asks "what do I say to the AI."
