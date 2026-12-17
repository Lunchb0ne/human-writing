---
name: human-writing
description: Write and edit prose so that it is easy for humans to read on a single pass. Use when drafting or revising documentation, READMEs, design notes, PR summaries, release notes, emails, chat explanations, or essays for human readers, rather than writing code or machine-readable configs.
license: MIT
metadata:
  author: Abhishek Aryan
  version: "0.8.0"
---

# Human Writing

People read once, left to right, holding only a few words in working memory. Write so that each sentence can be understood on that single pass.

## When to use

Use this skill for any prose a person will read: documentation, READMEs, design notes, PR descriptions, release notes, code review comments, emails, chat answers, and essays.

Skip it for source code, schemas, SQL, shell commands, test assertions, and verbatim quotes.

## Why model prose is hard to read

Models trained heavily on code, math, and verifiable rewards learn to save tokens. They drop optional words, pack nouns together, coin short phrases, and give objects human verbs. Each habit saves a word or two and costs the reader a re-read. Clark, Martin, and Mahowald (2026) found these habits across 14 models by comparing model text with human text and with paraphrases; see [the research notes](./references/research.md). They did not measure reading cost directly. Reading studies of edited text point the same way: readers recall more when nested clauses become separate sentences and when rare words become common ones, even when every fact stays.

Your job is to spend those few words back where a reader would otherwise stumble. Everywhere else, keep the length, the level of detail, and the tone of the original.

## What trips readers

1. **Missing cue words.** Keep `that` after verbs such as *know*, *find*, *show*, *ensure*, and *mean* when the next noun could be misread as the object. Keep `that` or `which` in object relative clauses, and keep `so that` for purpose.
   - Before: "The test confirmed the cache we rebuilt the index for was stale."
   - After: "The test confirmed that the cache that we rebuilt the index for was stale."
   - Humans drop these words when the rest of the sentence is predictable. Restore them only where a reader could take a wrong turn.

2. **Stacked nouns.** A chain of three or more nouns that the writer coined on the spot forces the reader to guess which noun modifies which. Unpack those chains with a preposition or a short clause, and keep every word of the original.
   - Before: "the cache invalidation pipeline manager" → After: "the manager for the cache invalidation pipeline"
   - Leave compounds alone when readers of the document already know them as one term, such as "per-tenant LRU cache", "HTTP status code", or "PgBouncer saturation dashboard". Unpacking a familiar term into "the dashboard for PgBouncer saturation" makes it harder to read.
   - A term is familiar only if readers would search for it by that exact name. A description that the writer could have phrased another way is not a term: "build artifact upload step" → "the step that uploads build artifacts".

3. **Objects with minds.** Code, files, and documents do not remember, know, want, expect, promise, decide, refuse, forget, swallow, or bite. Say what actually happens.
   - Before: "`focusBand` remembers the index, and the docstring promises dotfiles are skipped."
   - After: "`focusBand` stores the index, and the docstring says that dotfiles are skipped."
   - The same applies when an event or a process does what a person does. If a person or team performs the action, name them: "Rollback flips reads back" → "To roll back, we flip reads back."

4. **Long gaps between subject and verb.** Do not make the reader hold a subject through a parenthetical, a list, a long modifier, or a clause nested inside the sentence. Move that material after the verb or into its own sentence. Of all the edits here, splitting nested clauses has the strongest evidence that it helps readers.
   - Before: "Shared controls (buttons, inputs, switches, and carets) live in Sass."
   - After: "Shared controls live in Sass. They cover buttons, inputs, switches, and carets."
   - The same goes for a trailing "-ing" clause that hides a second event: "the service scaled to 90 pods, queuing 3,600 connections and exceeding the limit" makes the reader work out who queued and who exceeded. Give each event its own subject and verb: "The service scaled to 90 pods. Together they opened 3,600 connections, which exceeded the limit of 2,000."

5. **Actions hidden in nouns.** When a noun such as *deployment*, *invalidation*, or *utilization* hides who did what, turn it back into a verb with a subject.
   - Before: "Deployment of the fix occurred on Monday, causing a restart."
   - After: "We deployed the fix on Monday, and the deploy caused a restart."

6. **Rare words and coined compressions.** Use the common word when it means the same thing: "remediated" → "fixed", "ameliorate" → "reduce", "utilize" → "use". Rewrite nouns used as verbs (`calendar'd`, `footnote it`), noun/verb look-alikes side by side (`` `block.js` blocks ``), and invented compounds (`reader-patience budget`). Use the ordinary phrase: "scheduled", "add a footnote". Rewrite engineering words used as metaphors for ideas, such as "load-bearing", "blast radius", "failure mode", "surface" as a verb, or a value that "lives in" or "sits in" something: "That check is load-bearing" → "That check is essential." Keep technical terms that readers would search for by name, such as "idempotent" or "write-ahead log".

7. **Telegraphic fragments.** Turn note-style fragments into sentences with a subject and a verb.
   - Before: "New setting `lineHeight` (1.2 to 1.8)."
   - After: "We added a `lineHeight` setting, which ranges from 1.2 to 1.8."

8. **Denials that nobody needed.** A negation costs the reader time unless they already had the denied idea in mind. Model text adds denials for rhythm: "X, not Y", "not X but Y", "not by X but by Y", "Y rather than X", "It is not X. It is Y.", "no X, no Y", "Everyone wants X, nobody does Y", a negative subject such as "Nothing ships that …" or "No team owns …", and closing clauses such as ", and nothing else" or ", and no one has to". State what is true. Keep a negation only when it states a real limit or caveat, or when it corrects an idea that the reader probably holds because the text or the situation raised it.
   - Before: "The flag only affects new connections, and nothing changes for open ones." → After: "The flag only affects new connections."
   - Before: "The fix is small: one config line, not a rewrite." → After: "The fix is one config line."
   - Keep: "This does not delete the backup." Readers who just ran a cleanup command will ask exactly that.

9. **Sentences that announce, grade, or echo instead of stating.** Each of these makes the reader process a sentence that adds no fact. State the fact, or delete the sentence if it has none.
   - Grading the writer's own words: "honest", "clean", "genuinely", "worth noting", "earns its place", "does a lot of work".
   - Announcing the point before making it: "Here's the thing:", "The punchline is", "the part most people miss".
   - Closing by restating or crowning the point: "That's the whole trick.", "Consistency is the real test.", a trailing ", which means …" that says the sentence again, or a final clause that grades the fact it just stated.
   - Short punch lines between longer sentences: "Not anymore.", "The agent did.", "One owner, one queue, one deadline."
   - Before: "Retries now back off exponentially. That's the whole fix, and it's a clean one." → After: "Retries now back off exponentially."

10. **Paragraphs that carry too much.** A reader can hold one topic at a time. Give each paragraph one job, such as what happened, why, what we did, or what we need from you, and start it with a sentence that names that job. When the text asks the reader to do two or more things, put each request on its own line or in a short numbered list with its owner and date. Put a condition or goal before the action that depends on it: "To skip this check, set `strict: false`."

## Guardrails

- **Keep every fact that the reader needs.** Preserve each identifier, path, flag, command, number, URL, and caveat exactly. Deleting content that readers need does far more harm than any wording fix can repair. Shortening a text without removing content does not make it easier to read. If a detail serves no purpose for this reader, you may move it after the main point, but delete it only when the user asks for a shorter text, and then say what you cut. When you are unsure whether a detail matters, keep it.
- **Keep every relationship.** When you unpack a phrase or split a sentence, keep who does what to what. Do not add a cause (`because`) the source did not state, turn a purpose (`to prevent`) into a promise (`prevents`), drop an actor, or attach a detail to the wrong noun.
- **Spend words only where the reader gains something.** Good additions are a restored cue word, a missing subject or verb, a paragraph break, a list for parallel items, a short definition of a term the reader may not know, or a link that the source implies but does not show, such as "3,600 connections (90 pods × 40)". Bad additions are summaries, throat-clearing transitions, restated points, pairs or triples of near-synonyms that only fill out a rhythm, and new claims. The length can go up or down; judge the edit by how easily the result reads.
- **Leave clear sentences alone.** If a reader can already follow a sentence on one pass, keep it. Do not break good prose into short, choppy sentences, and do not swap a familiar word for a longer one. Do not turn passive sentences into active ones by default: "The flag is read at startup" is fine when the reader does not need to know who reads it.

## Workflow

1. Read the text once and note every place where you had to slow down or go back.
2. Fix those places with the checks above. Start with the paragraph structure, then fix long sentences, parentheticals, and noun chains.
3. Edit your own result a second time before you return it, as if another writer had handed it to you. The first edit fixes the big problems and usually leaves a few small ones behind. Check every sentence for these:
   - a chain of three or more nouns that is still left
   - a rare word, or a noun that hides an action, where a common word or a verb would do
   - an object, event, or process that still does what a person does
   - a condition or goal that comes after the action that depends on it
   - a word such as "it", "they", or "the others" that could point to two things; name the thing instead
   - a paragraph that changes topic halfway; split it where the topic changes
   - a contrast or a closing negative clause that denies something the reader never thought
   - a sentence that only announces, grades, or restates its neighbor
4. Return only the result of the second edit.

When drafting from scratch, write the draft first, then run both edits over it.
