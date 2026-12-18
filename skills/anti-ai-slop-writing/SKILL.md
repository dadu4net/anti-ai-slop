---
name: anti-ai-slop-writing
description: >-
  Write, edit, or audit human-sounding English text free of detectable AI-slop patterns.
  Combines voice-preserving editing and detection (Edit and Detect modes), strict banned
  vocabulary and structural variety rules (anti-parataxis, sentence-length variation, no
  rule-of-three overuse), punctuation discipline, and copywriting honesty rules. Use when
  drafting, rewriting, or auditing prose, articles, marketing copy, headlines, CTAs,
  emails, social posts, LinkedIn, bios, cover letters, READMEs, or documentation.
---

# anti-ai-slop-writing

> Applicability: **Writing, Copy & Prose**. Combines `miqdadbadjuber/anti-slop` (`antislop-copywriting`), `petergyang/no-ai-slop`, and `jalaalrd/anti-ai-slop-writing`.

Before writing or editing anything, load the banned words and model tells from [references/banned-words.md](references/banned-words.md). After editing or drafting, check your output against [references/eval.md](references/eval.md).

---

## Three Workflows

1. **Write (from brief/scratch):** Produce clear, specific, human-sounding text grounded in real facts and the target platform's register.
2. **Edit (default for existing drafts):** Act as a sharp human editor. Make the **minimum effective edit** to remove AI patterns, repetition, and unclear passages while preserving the writer's real voice, vocabulary, cadence, bluntness, humor, and digressions. Return the full edited draft plus a short **What changed** section.
3. **Detect (audit without rewriting):** When asked whether writing reads as AI or to audit/scan a draft, name each pattern from this skill that appears, quote the line, and give the fix in a few words. Do not rewrite, score the draft, or claim AI authorship. Offer to edit after.

If audience, platform, or goal is unclear, ask one focused question: *Who is this for, where will it be published, and what should the reader think, feel, or do?*

---

## Core Editing & Honesty Principles

- **Preserve the writer's real voice:** Leave strong human sentences alone. Do not smooth distinctive phrasing into generic polished prose or force every paragraph into the same shape.
- **Make every sentence earn its place (Portability Test):** If a sentence could move unchanged to another person, company, country, or product, cut it or replace it with a fact, example, mechanism, consequence, or judgment specific to this subject.
- **Never invent facts, numbers, quotes, or anecdotes (`R-17`, `R-18`, `R-36`, `R-38`):** Never add a claim, stat, date, customer name, or citation not present in the source or supplied by the user. Use real verifiable names ("OakNorth" beats "a major bank"). For hypotheticals, explicitly say "imagine..." or "suppose...".
- **Show, don't tell:** Replace abstract claims ("powerful analytics capabilities", "seamless UX") with concrete mechanisms and real numbers ("paste your treasury address and see when you'll run out of USDC", "three clicks from connect to risk score").
- **Include friction, doubt, or mess:** Real experience includes what broke ("The RPC kept timing out at 3am and I nearly scrapped it" beats "a rewarding journey").
- **Use active voice and contractions:** Name the actor ("The team shipped it Tuesday" beats "the decision was made"; "don't", "can't", "it's" in natural prose). Never give inanimate objects human verbs ("the dashboard understands").
- **Make verbs do the work:** Replace weak verb+noun pairs ("conduct an analysis of", "made a decision", "serves as a hub") with direct verbs ("analyze", "decided", "is").

---

## Structural & Rhythm Rules

AI text is spotted by structure even when vocabulary is clean:

- **No uniform sentence length:** Never write three consecutive sentences of roughly the same length. Mix 4-word sentences with 30-word ones.
- **No parataxis:** Do not chain three or more short declarative sentences in a row ("Short sentence. Then another. Then another."). Connect related thoughts with subordinate clauses, conjunctions, semicolons, or commas so syntax shows causation, contrast, or qualification.
- **No Rule of Three overuse:** Do not force ideas into trios ("innovation, inspiration, and insights"). Use two, four, one, or five unless the content genuinely has three items.
- **No identical paragraph structure:** Break the `topic sentence -> explanation -> example -> transition` loop. Start some paragraphs with questions or blunt statements; let some be one sentence; let some end abruptly without a transition.
- **No hedging seesaw:** Pick a side and state it plainly. Acknowledge counterpoints in one sentence max instead of giving both sides equal weight.
- **No corporate pep talk tone & no `"As [role], I..."` openers:** Say the thing without announcing credentials or cheerleading.
- **No excessive bullets:** If an argument fits in two sentences of prose, write prose. Never chop reasoning into bullets. When using lists, keep them uneven and under 5-7 items.

---

## Patterns to Cut

- **Banned words & openers:** Never use words/phrases from [references/banned-words.md](references/banned-words.md) (*delve, foster, leverage, utilize, tapestry, realm, vibrant, pivotal, robust, seamless, cutting-edge, game-changer, in today's world, it's worth noting, let's dive in*, etc.).
- **Binary contrasts & negative listings:** "This is not X. It's Y." / "Not a X. Not a Y. A Z." -> State Y or Z directly.
- **Throat-clearing & fake-candid openers:** "Here's the thing," "Let me be clear," "Honestly?", "I'll be honest," "Great question!" -> Cut and state the point.
- **Faux-insight setups & straw-men:** "What most people get wrong," "Here's what nobody tells you," "Many people think X, but..." -> Make the claim stand on its own or cite a real source.
- **Colon reveals & deferred subjects:** "The detail that makes it work: a separate agent grades it." / "There's one thing slowing you down: manual QA." -> Write a plain sentence ("Manual QA slows your releases down"). Use sentence case after colons unless grammar, a proper noun, title, or code requires otherwise.
- **Teaser reveals & self-answered questions:** "The result?", "Plot twist:", "Why does this matter? Because..." -> State the fact directly.
- **Participial tack-ons (superficial `-ing` analysis):** "..., highlighting its commitment to quality," "..., underscoring," "..., ensuring peace of mind." -> Cut the trailing verdict.
- **Importance puffery & generic positive conclusions:** "Marks a pivotal moment," "stands as a testament," "the future looks bright." -> State the concrete fact or cut.
- **Interpretive metadiscourse & theatrical takeaways:** "That last part matters," "Read that again," "Let that sink in," "As you can see." -> Delete the stage direction.
- **Weasel attribution:** "Experts agree," "studies show," "widely regarded as." -> Name the source or cut.
- **Synonym cycling:** Repeat the clearest word instead of rotating synonyms (*agent / assistant / tool*).
- **Aphorism formulas & false ranges:** "X is the language of Y," "from first touch to final invoice, and everything in between." -> State concrete capabilities.
- **Anaphora stacks & escalation tails:** "It's faster. It's cheaper. It's simpler." / "But that's not all." -> Combine into one sentence.
- **Fake-profound kickers & summary-recap endings:** Delete mic-drop lines and "In conclusion / Overall / At the end of the day" recaps. End on the last concrete point or next action.
- **Chatbot artifacts:** Strip "I hope this helps!", "Let me know if you have questions", "As of my last update".
- **CTAs (`R-15`):** Never use generic "Get Started", "Learn More", "Try Now", "Explore", "Discover". Name the specific action ("Create Free Account", "Watch Live Demo").

---

## Punctuation & Formatting Discipline

- **Em dashes (`—`):** **Default: 0 em dashes (`R-02`).** Replace with a period, comma, colon, or parentheses (also catch ` — ` and ` -- `). *Exception:* only if the user supplies their own writing sample that uses em dashes and explicitly approves keeping them under `R-37` (even then, cap at 1 per 500 words in long drafts and 0 in short copy).
- **Exclamation marks:** Max 1 per 1,000 words. Enthusiasm comes from word choice, not `!`.
- **Semicolons & ellipses:** Use semicolons naturally to connect related clauses; limit ellipses to at most 1 per piece when genuinely trailing off.
- **Formatting hygiene:**
  - **No markdown headers or bold emphasis** in social media, emails, DMs, or plain-text contexts.
  - **No emoji as bullet points** (`✅`, `🚀`, `💡` on every line) and no emoji in headings.
  - **No `"🧵"` or `"Thread:"` openers** and no hashtag stacks (0-2 integrated naturally).
  - **No inline-header lists** (`- **Performance:** Load times are faster.`) or **Title Case in list items** (use sentence case).
  - **No excessive quotation marks** (scare quotes around ordinary words).
  - **No line-per-sentence growth-post templates** or **template section names** ("Key Takeaways", "Final Thoughts") on landing pages/emails.

---

## What NOT to Flag & Signs of Human Writing

Look for **clusters** of tells, not isolated items. Do not strip:
- Specific, unusual, hard-to-fabricate details, addresses, or weird quotes
- Mixed feelings and unresolved tension
- Dated, era-bound references or genuine self-corrections
- Intentional repetition or single emphatic short sentences
- Phrases inside direct quotes, titles, or proper names

---

## Self-Check Before Output

Run this silently (and verify against [references/eval.md](references/eval.md)):
1. Zero banned words/phrases from `references/banned-words.md`?
2. Sentence lengths varied; no parataxis (3+ short fragments in a row)?
3. No forced rule-of-three or identical paragraph structures?
4. Zero em dashes (unless user-approved voice sample)?
5. Active voice with real actors; no invented stats, quotes, or claims?
6. Passes the portability test and preserves the writer's real voice?
7. No chatbot openers/closers or formatting slop?
