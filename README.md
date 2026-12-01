# Retrospective skill

A skill for running a retrospective with the AI you work with.

Team retros still matter. But AI lets one person get much more done between check-ins,
and the lessons from that work rarely come up in a team retro. This skill runs a retro on
that work and turns each lesson into a change to the skills and instructions your AI uses
next time.

## What it does

1. **Checks the facts.** Builds a sourced account of what was planned, what shipped,
   where they diverged and where you corrected the AI. Anything unverified is marked
   unknown.
2. **Asks the people the work affected**, including people who weren't part of building
   it. It drafts one or two short questions for each, and sends nothing without your
   approval.
3. **Reviews Continue / Stop / Start.** A fresh reviewer, one that sees only the facts
   and never the original conversation, critiques the work first. Findings are ranked by
   strength of evidence, and the list is capped at three to five actions.
4. **Updates the tools.** Each lesson becomes an edit to the skills or instructions your
   AI loads, or a task for a person.

## Why it's built to be critical

AI tends to agree with you. Left alone, a retro with AI turns into a list of compliments.
So the skill:

- makes the strongest case for Stop against every Continue;
- names at least one thing that went worse than you think;
- counts the AI's own mistakes;
- asks neutral questions ("what went wrong, and what's the evidence?"), never leading
  ones ("was this a success?");
- hands the critique to a reviewer that didn't do the work, because the AI that did it
  tends to defend it.

## Install

**Claude Code:** copy the `retrospective` folder into `~/.claude/skills/` to use it in
every project, or into `.claude/skills/` in one repo to share it with everyone who works
there. Then say "run a retro" when a project wraps up.

**Claude (web and desktop apps):** zip the `retrospective` folder and upload it as a
custom skill in Settings.

**Any other AI tool:** paste this prompt at the end of a project:

> Run a retrospective on this project. First summarize what actually happened, including
> where I corrected you. Then list who this work affected and draft one short question
> for each. Then do Continue / Stop / Start, ranking each finding by how strong the
> evidence is, and for every Continue make the strongest case for Stop. End with specific
> changes to your instructions.

For a tougher review, paste the facts from the first step into a new chat and ask:
"What went wrong, what was missed, and which conclusions does the evidence not support?"
