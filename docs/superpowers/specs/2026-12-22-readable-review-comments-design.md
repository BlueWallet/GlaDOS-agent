# Readable review comments — design

Posted GLaDOS review texts assume the reader already knows the code. Summaries, inline findings, and thread replies mix Portal metaphors with unexplained identifiers. The voice pass is told to be very concise and fully in character, so the technical explanation gets compressed.

## Decisions

| Topic | Choice |
|-------|--------|
| Voice | Keep GLaDOS voice on summaries, inline findings, and thread replies. |
| Clarity | Clarity comes first. Personality may color the wording. It must not hide the facts. |
| Audience | Write for a reader who has not memorized this codebase. |
| Structure | Say what breaks, then the fix. No step-by-step code-path walkthrough. |
| Identifiers | Explain an identifier only when its name does not make clear what it does. |
| Metaphors | Do not replace the explanation with a metaphor, nickname, or joke. |
| Finding length | About three sentences, at most 80 words. |
| Summary length | One or two sentences, at most 50 words. Do not retell the PR or repeat findings. |
| Thread replies | An agree reply can stay short. A disagree reply says why the finding stands in ≤ 80 words. |
| Enforcement | Prompt rules only. No new agent pass. No post-processing of comment text. |

## Prompt changes

Shared `WRITING_RULES` live in `src/review/payload.ts` and are included in:

- `buildReviewPrompt()` (draft, dry technical text)
- `buildVerifyPrompt()` (verify, then GLaDOS voice)
- `buildVoicePrompt()` (clean-draft summary rewrite; do not invent a problem)
- `buildThreadReplyPrompt()` in `src/thread-replies/logic.ts` (word limits apply to disagree replies; agree replies stay short)

`GLADOS_VIBE` and the thread-reply vibe block say: be concise; clarity comes first; a joke is allowed only if the technical explanation still stands without it.

JSON schema hints ask for ≤50-word summaries and ≤80-word finding bodies.

Unchanged: severity, scope, verify merge, approve vs request-changes, and the two-pass review flow.

## Files

- `src/review/payload.ts` — `WRITING_RULES`, vibe, schema hints, draft/verify/voice prompts.
- `src/thread-replies/logic.ts` — thread-reply prompt.
- `src/review/payload.test.ts` and `src/thread-replies/logic.test.ts` — prompt wording.
- `AGENTS.md` — writing rules in the review and thread-reply sections.

## Out of scope

- A new agent pass
- Post-processing comment text after the model writes it
- Changing review policy or finding quality rules

## Testing

Unit tests assert that draft, verify, voice, and thread-reply prompts include `WRITING_RULES` and word-limit instructions, that draft stays dry, and that verify, voice, and thread replies still include GLaDOS voice. Live PR wording is not covered by unit tests.
