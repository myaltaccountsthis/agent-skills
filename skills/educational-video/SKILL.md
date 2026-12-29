---
name: educational-video
description: Plan, script, storyboard, or review educational videos. Use for video lessons that teach a concept, procedure, or technical mechanism, especially animated STEM explainers.
---

# Educational video

Follow the project's audience assumptions, lesson guidelines, and production workflow. In LearningResources, read `INSTRUCTIONAL_DESIGN.md` and `AGENTS.md` in the project root before planning. Use the project's visual conventions, timing, and export settings. Apply its quality assurance checklist before delivering.

## Build the explanation

- Decide what the viewer should be able to explain, predict, or do. Open with a concrete question and show the actual inputs. Work a small case by hand, showing the intermediate steps and why each matters. Use an unresolved question or a limitation of the current method to motivate the next idea.
- State what the viewer is expected to know. Before relying on unfamiliar vocabulary, abbreviations, or symbols, show what they describe in the example and explain it in everyday language. Connect each new symbol to a visible object or quantity. Make assumptions explicit where they affect the reasoning.
- At a meaningful turning point, give the viewer enough information to predict the outcome. Keep the question visible and the clues neutral during the thinking pause. Reveal and explain the answer in a later beat. Where practice helps, reduce the guidance from a worked example to a nearby transfer or retrieval question.
- Return to the exact opening inputs and state the answer explicitly before generalizing. Let the reasoning, worked examples, and thinking pauses determine runtime. At tradeoffs, prioritize correctness and understanding, then progression, synchronization, and readability.

## Pair narration with visuals

- Storyboard the spoken line, the visible change, and the observation it supports together. Give each scene one observation and each beat one meaningful change. Name the exact object the viewer should look at. Stage comparisons, calculations, and process states as the corresponding phrases are spoken. Split a dense beat or cue its steps individually.
- Keep the input or previous representation visible while building the new one. Introduce a replacement example and say why it is needed before using it. Put labels and units next to their referents, use labels or shapes alongside color, and preserve captions. Use static visuals when motion adds no information.
- At a meaningful change of subject, including one inside a chapter, bridge from what the viewer can now do to the remaining question. Keep the completed picture visible in silence before a short narrated introduction. Show a concise heading, the completed idea, and the next question. Check that the introduction actually appears in the rendered sequence.

## Require independent script review in LearningResources

When creating or revising a LearningResources lesson, get a separate agent's review once the ordered narration, Markdown walkthrough, and scene code are ready, before final narration and rendering. Apply the same process when asked to review an existing lesson.

1. From the repository root, run `python review_lessons.py <lesson>` with the project environment and the registered render name, for example `python review_lessons.py compiler`. This invokes the configured independent reviewer. Let it assess the full script using the repository's `LESSON_REVIEW_PROMPT.md` in the project root.
2. Wait for success and read both files from the timestamped run printed by the command, `<lesson>.review.md` and `<lesson>.revised.md`. Self-review, tests, playback, earlier reports, and `--export-prompt` alone do not count as independent review.
3. Check the findings against the example and the user's goals. For authoring tasks, apply justified changes consistently across narration, walkthrough, and visuals. For review-only tasks, report the findings without editing the lesson. Carry any playback checks into export QA.
4. Link the review files and summarize what changed or remains unresolved. If the reviewer fails, address the cause and retry when possible. If still blocked, report the specific failure and mark independent review incomplete.

## Time the production

- Measure the narration clips at playback speed before laying out the timeline. Use a configurable estimate for silent previews and recalculate after narration edits. Give each cue a natural duration and finish the current explanation before transitioning. Use a match cut for a shared composition and follow the project's transition settings between distinct scenes.
- Keep settled, prediction, and subject holds at the point they serve. In LearningResources, use the frame-rounded 1.5-second beat hold and the configurable three-second default before a subject introduction. Let a longer thinking pause govern a shared boundary. Count the previous beat's trailing hold and the next scene's leading view of that same interval once. Use the project's 88% narration tempo and 48 kHz audio.
- In playback, examine long stretches of speech over an unchanged picture, starting with eight-second gaps. Keep the frame steady when the viewer still needs it. When narration advances, trace, reveal, or highlight the relevant object at the corresponding phrase. For separate chapter exports, check that joins preserve the full lesson's timing and holds.

## Review the requested deliverable

- Work the main example independently. Trace algorithms and check assumptions, intermediate states, units, and the final result across the narration, walkthrough, and visuals. Check the size or running-time argument when the lesson makes one. Read aloud through each subject boundary and explain why the next idea follows from the result on screen.
- When acting as the reviewer, use the full ordered narration, walkthrough, and planned visuals. Include scene and beat bindings, drawing and model code, section introductions, and timing data when available. Give findings by scene and beat, explain the likely viewer confusion, and propose concrete narration or visual changes. Record the worked checks and flag changes that still need implementation. For the LearningResources review tool's output format, see its `LESSON_REVIEW_PROMPT.md` in the project root.
- For rendered work, inspect a settled frame from every scene at export size and play through the narrated export. Check reveal order, prediction holds, subject cards, transitions, clipping or overlap in the image, glyphs, captions, and runtime. Check the exported audio for alignment, audibility, clipping, and natural pace. If only a script, storyboard, or source is available, check the planned cues and holds and list the remaining playback checks by scene and beat. Report only the checks actually performed.

## Use the animation skills when relevant

- If available, consult `$3b1b-style-animation` in the skill catalog for intuition-first mathematical explanations, visual continuity, and purposeful transforms.
- If available, consult `$manim` in the skill catalog when implementing or reviewing Manim scenes. Follow the project's installed version and renderer.
