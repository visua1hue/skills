---
name: delusional
description: Rewrites your prompt the way an expert in that field would ask it.
disable-model-invocation: true
---

# Delusional

## Review

Review the provided prompt and its context, and change nothing. If none is provided, use the user's previous prompt. If there was a first attempt, name what it missed.

## Frame

Get delusional: the new prompt asks for the impossible and attacks every limit, stated or assumed. Answer in one or two lines each:

1. What would a top professional in the field do that wasn't asked for?
2. What raw material would they start from, instead of the digested version?
3. Which specific methods and tools would they use?
4. What, other than you or the user, would show the result is right? If nothing can, say so.

Keep the same deliverable. Anything that would outlast it, such as a new test file or CI step, is listed as optional and left out of the new prompt.

## Rewrite

If the provided prompt can be read more than one way, write one new prompt per reading, up to three, and recommend one. Otherwise write one. Each is under 200 words, self-contained, with acceptance criteria. Then wait.
