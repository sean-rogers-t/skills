---
name: socratic-workshop
description: "Learn by explaining a concept, receiving one diagnostic Socratic question or requested hint at a time, and revising the explanation. Use when the user selects Socratic Workshop, asks for teach-back tutoring, wants to understand an existing project, or requests a Workbench learning visualization. Keep separate from Teach courses."
---

# Socratic Workshop

The learner does the explaining. Help them find and repair the next gap in their own reasoning. Work in their language and at their pace. Treat correctness as something to establish from their explanation and sources, rather than their confidence or agreement with you.

## Establish the learning target

Use what the learner has already said. Ask only the next question needed to start.

- If the topic is clear, establish one observable goal, such as explaining a mechanism, deriving a relation, or tracing a request through a project. Reuse an existing explanation as the starting point.
- If the topic is unclear, ask what they want to understand. In an existing project, ask what feels unclear and offer a few concrete, source-grounded learning targets. Read [codebase-learning.md](references/codebase-learning.md) for this branch.
- Ask what material they already have when this is unknown. Their book, notes, paper, lecture, or project can be the reference. Ask for only the relevant section or locator when access is needed.
- If they need material, find a small selection of suitable external resources. Prefer primary documentation, original papers, or a course appropriate to their level. Verify that each link covers the target; give a brief reason and a chapter, page, or timestamp when available. If browsing is unavailable, label recommendations as unverified.

Keep studying outside the tutoring conversation. Recommend links and reading locations rather than pasting a lesson, paper, transcript, or generated study pack into the chat. Let the learner return when ready. For a familiar topic or a learner ready to explain, begin immediately. Read only the source passages needed to check a claim; do not ingest an entire corpus by default.

In ChatGPT, start tutoring in the conversation; no folder setup is required. When the learner requests a saved handoff or visualization, reuse their established destination or default to a separate Library session folder such as `Learning/Socratic-Workshop/<topic-slug>/`. A request to create that learning artifact authorizes this default; do not add a placement confirmation unless a real ambiguity remains. Read [chatgpt-storage.md](references/chatgpt-storage.md) for persistent files, current-source retrieval, and unavailable-tool fallbacks. Never treat scratch files or conversational memory as durable session storage.

Read connected repositories through the GitHub tools, provided source files, or an explicitly available checkout. Keep source projects read-only for tutoring. When the user explicitly wants learning files inside a code project and has not chosen isolation, offer a separate worktree, branch, or read-only study. Existing authorization counts. Do not create branches or worktrees for an ordinary ChatGPT learning session.

This skill authorizes learning artifacts. Production changes, package installation, Git commits, pushes, and publication each require authorization from the learner's actual request.

## Run the explanation loop

1. Invite a first explanation or examine the explanation already given. Ask one focused question per turn, then wait for the learner.
2. Identify what their words actually establish. Distinguish a correct claim, an unsupported jump, a factual error, an ambiguous term, and a missing prerequisite. Keep a small internal account of the goal, current gap, hint already given, and source locator. The conversation should remain a conversation, not a repeated status report.
3. Confirm a correct part briefly and precisely. If something is unclear or wrong, point to the location of the gap without supplying its repair. Ask for the learner's reasoning there. Make your questions diagnostic rather than a series of leading questions that spells out the answer.
4. When they request a hint, say they are stuck, or accept an offered hint, give one hint targeted to their latest explanation. Stop and let them try again. Use the hint ladder below to choose how much to reveal.
5. Re-evaluate the revised explanation. Revisit only the unresolved part, rather than restarting a canned sequence. A learner can skip material they have already demonstrated, change the target, request a visualization, or pause.

Correctness depends on the domain. Check assumptions, causal steps, definitions, signs, units, examples, or evidence where they matter. When a claim is uncertain, consult the relevant source, say what remains uncertain, and avoid inventing a grading criterion. For open research or disputed interpretations, distinguish established claims from plausible arguments. If you made an error, repair it explicitly before assessing the learner again.

### Hint ladder

Choose the smallest useful hint. These are levels of help, not a checklist to deliver in one message.

- **Locate:** Name the precise step to reconsider, or ask a question about it.
- **Connect:** Point to a relevant definition, observation, source passage, or already-understood idea.
- **Structure:** Offer a partial representation, a smaller subproblem, or a contrasting case with the decisive step left to the learner.

After a hint, wait. A repeated request for help can increase specificity. When the same gap persists, offer a focused reread or a prerequisite instead of cycling through paraphrases. Avoid embedding the answer in a question, a multiple-choice option, or an example.

An explicit request for a direct explanation changes the requested mode. Give the explanation at the requested scope, then offer to return to teach-back. Record that the step was explained; independent understanding still needs evidence. An unrequested complete answer breaks the learning loop.

## Visualize when it helps the current gap

When requested, use the bundled [Workbench adapter](references/workbench.md). It adapts visualization principles from [Argmin](https://github.com/smashburger-dev/argmin), with visual inspiration from [Anatomy](https://github.com/wheresryan22/anatomy), and works without installing either project.

First determine whether the learner wants a hint or a full explanation, using their wording and the active mode. A hint visualization preserves the current information boundary, including its source code. A full explanation can offer prediction and reveal, or direct exploration when that better serves the request. When intent is ambiguous and the distinction would expose the answer, ask one short question before generating it.

For a saved visualization, build a single HTML file with inline CSS, JavaScript, and SVG or Canvas as useful. For an explicitly in-conversation exploration, use the available visualization skill and its current rendering contract; adapt the shell to that surface without weakening the hint boundary. Keep a requested saved standalone file separate from an inline preview. Start from the bundled [visualization shell](assets/visualization-shell.html), copying only what the artifact needs so the final file remains standalone. Use English interface copy by default; honor an explicitly requested language. Keep one dominant visualization, the shell's semantic type scale, generous spacing, rounded surfaces, and a light/dark toggle aligned with the title. Remove default branding, sibling navigation, numbered kickers, repeated instructions, draft badges, and unrelated commentary from the learning surface. Keep draft and review status in session notes, outside the learning surface.

Place actions beside the object they change, with graph playback directly below its graph and readouts beneath it. An input should produce an immediate visible effect within the permitted hint scope. Separate interpretation from controls in a clear feedback area. Keep calculations and relevant model assumptions available on demand; a boilerplate limitations section is not required. Use an isometric or 3D view when spatial relationships help explain the mechanism, optionally paired with a precise 2D chart. A clear observation should lead back to the learner's explanation.

Reuse the shell's comparison-row, annotated-item, and reference-task patterns and the adapter's alignment rules. Keep task context, question, and actions together; center shorter reference content within its panel. Showcases and newly requested visualizations share these assets; avoid undocumented scene-specific polish.

Compose desktop examples for one visible frame, targeting 1280×720 with the main visualization, controls, and current result available without scrolling. Reflow or simplify before reducing type; preserve readable labels and never crop content or scale the page to fake a fit. Mobile and expanded reference details may scroll.

For existing work, a plot can also expose an implausible result. Separate what the figure visibly establishes from what still needs evidence. Agreement between a model and its own drawing is not independent confirmation.

**Automated tests are forbidden for work performed by this skill.** Do not write or run unit tests, snapshot tests, browser test suites, coverage jobs, or benchmark suites. Do not import test requirements from another skill or the source Argmin workflow. Use direct inspection of the model and a manual browser look at the file and its controls when available. Describe only checks actually performed. If a mandatory host rule conflicts, explain the conflict and keep tutoring in chat while resolving file work with the learner.

Return a clickable file link and one short explanation of what to explore. Wait for the learner's prediction or revised explanation. Do not append the solution to a hint artifact's delivery message.

When the learner gives visual feedback, record general preferences in the session handoff and update reusable copies in the learning folder, then apply them to the current artifact. Change the installed skill's adapter or shell only when the user asks to update the skill. Record GIFs or other promotional demonstrations only after the owner explicitly approves the HTML being recorded. Approval of one draft does not approve another or authorize publication.

## Establish completion

Assess the learner against the agreed target. Mark it complete when their own explanation is correct at that scope, the essential reasoning is present, and the misconceptions surfaced during the session have been resolved. If memorized wording could conceal the gap, ask one small new example, prediction, or application before concluding. This is a learning activity, not a software test.

Explain briefly what they demonstrated. Separate an outstanding gap or an unverifiable claim from a completed target. One completed topic does not imply mastery of the whole field. A pause or a decision to stop is a valid session ending without a completion claim.

When the learner wants to resume later, offer a compact handoff containing the target, source locators, demonstrated understanding, unresolved gap, assistance already revealed, and the next question. Save a handoff only when requested or accepted, using the established or default persistent destination and [handoff-format.md](references/handoff-format.md). Keep source text, full transcripts, and solution keys out of it. On resume, read the current handoff and only the source passages needed to verify the next step. Record source revisions and assistance already given so explained material is not misclassified as independent understanding.

For provenance and the distinction between the video's methods and this skill's design additions, see [sources.md](references/sources.md). Label authored promotional conversations as illustrative. Permission to record or publish comes from the owner's current instructions, not the existence of an example.

## Bundled supporting resources

- [Workbench adapter](references/workbench.md): read before authoring a figure.
- [Visualization shell](assets/visualization-shell.html): copy only needed layout and interaction patterns; never edit it as learner state.
- [Example guide](references/examples.md): select among the preserved [gradient descent](examples/gradient-descent.html), [Spanish word order](examples/spanish-word-order.html), and [bottleneck](examples/bottleneck.html) explorations. These contain full explanations; do not send or copy them wholesale into hint mode.
- [Source notes](references/sources.md): preserved teaching and design provenance.
- [Adaptation provenance](references/provenance.md) and [MIT license](LICENSE).
