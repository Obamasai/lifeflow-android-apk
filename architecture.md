# Idea Workflow architecture

## Product shape
Idea Workflow is a calm personal operating system: a focused dashboard for today, with lightweight spaces for tasks, relationships, growth, discovery, journaling, and Workflow AI.

## Design direction
- **Design Movement:** Quiet luxury productivity — warm paper surfaces, editorial typography, and tactile utility.
- **Core Principles:** Calm over clutter; meaningful progress over gamification; one clear next action; private by default.
- **Color Philosophy:** Warm off-white gives the product a human, analog feeling. Forest green is reserved for action and progress. Ink and soft gray create hierarchy without visual noise.
- **Layout Paradigm:** A persistent left rail paired with a generous editorial canvas and asymmetric content blocks, rather than a dense admin grid.
- **Signature Elements:** Forest-green “ritual” highlights, thin timeline rules, and pill-shaped context labels.
- **Interaction Philosophy:** Every action should feel reversible, lightweight, and encouraging. Feedback uses small toasts and inline state changes instead of disruptive modals.
- **Animation:** Use short 150–220ms fades and small translations only for view changes, hover, and completion feedback. No loops or ornamental motion.
- **Typography System:** Inter for UI clarity, with generous display sizing for greetings and section titles. Labels use compact uppercase tracking.
- **Brand Essence:** A personal life workspace for people who want to make room for what matters. Calm, thoughtful, quietly optimistic.
- **Brand Voice:** Specific, warm, and grounded. “Let’s make today count.” “Small progress still counts.”
- **Wordmark & Logo:** A compact monogram built from two offset brackets, suggesting ideas moving into flow.
- **Signature Brand Color:** Forest green `#426B55`.

## Technical shape
The starter React/Express/tRPC/Drizzle stack remains intact. The first milestone uses local persistence for fast, credit-efficient interaction prototyping and keeps a server-side AI boundary available for later provider wiring. No API key is exposed to the client. The route manifest covers the shell's pages.
