# The Pipeline

How a song goes from "Lenny has an episode about this" to a finished MP3.

---

## Tools

| Tool | Role |
|---|---|
| **Claude Code** | Research, lyric writing, self-critique, rewriting |
| **Lenny MCP** | Custom MCP server giving Claude read access to Lenny's full archive (638 pieces) |
| **Suno v5** | Music generation — Custom Mode with explicit lyrics + style prompt |

---

## Step 1 — Pick a topic

Each batch starts with a list of 10–15 song ideas in a `tasks.json` file. Each idea has:
- A topic (e.g. "The rise of the professional vibe coder")
- The MCP filename to read (e.g. `podcast/lazar-jovanovic-vibe-coding.md`)
- The album it belongs to
- Why this idea is worth a song

The full prompt template that drives this is in `content/prompt-template.md`.

---

## Step 2 — Research phase (Phase 1)

Claude reads the actual source material via the Lenny MCP — not a summary, the full piece. It extracts:

- The story arc (beginning → turning point → resolution)
- Specific numbers and facts (exact percentages, company names, real moments)
- Quotable lines that could become lyrics
- The emotional core: what human tension does this capture?
- The ONE thing this song should teach

It also rates the material on 5 dimensions (story power, singability, emotional resonance, etc.) and generates 3 candidate chorus hooks.

This phase is what makes the songs feel real rather than generic. "Forty percent said they'd be devastated if we disappeared" is a lyric because Claude read Rahul Vohra's actual Sean Ellis test result in the source material. It didn't invent that detail.

Output: a research brief saved to `content/songs/batch{N}/research/{slug}.md`

---

## Step 3 — Songwriting phase (Phase 2)

Claude reads the research brief, then reads 3 quality guides before writing a single word:
- `content/lyric-craft-guide.md` — 6 core rules
- `content/artist-palette.md` — genre and style guidance
- The batch feedback file — what went wrong in the previous batch

Then it writes the first draft, **critiques it against a checklist**, and rewrites it.

The critique step is the most important part. Without it, AI lyrics pass through a single generation with no editing. With it, Claude catches thesis-statement choruses, lines that are too long to sing, insider references that won't land outside tech, and filler rhymes that exist only to complete the rhyme scheme.

Output: finished lyrics + a Suno-ready style prompt saved to `content/songs/batch{N}/lyrics/{slug}.md` and `content/songs/batch{N}/suno-prompts/{slug}.txt`

---

## Step 4 — Suno generation

Each song goes into Suno v5 in Custom Mode with:
- The full lyrics
- A detailed style prompt

**On length limits:** Suno v5 has a character limit per generation. The solution is keeping each section short — under 400 characters of lyrics per generation pass — and using structure tags (`[Verse 1]`, `[Chorus]`, `[Bridge]`) so Suno knows exactly what it's building. Lines are kept to 6–12 syllables. Longer lines cause mumbling; hard consonant clusters (like "continuous discovery") cause garbling. The craft guide addresses this directly.

**Style prompts** follow this format:
```
[Vocal style], [instruments], [BPM], [key], [reference artists + what quality], [mood/energy], [unique sonic element]
```

Example: *"Liturgical folk anthem with warm organ. Fingerpicked acoustic guitar, Hammond organ pads. Warm male tenor, close-mic, intimate on verses, full open congregational tone on choruses. BPM 92, key of D major. CityAlight hymn simplicity. The organ makes this feel like a chapel, not a coffee shop."*

3 versions are generated per song. The best makes it into the app.

---

## Step 5 — Batch feedback loop

After each batch, a feedback file captures:
- What went well
- What went wrong
- Specific rules for the next batch

This is how quality improved across 8 batches. Batch 1 had thesis-statement choruses in 8 of 11 songs and zero chorus variation. By batch 6, the critique-and-rewrite step was catching those problems before they shipped.

---

## What "consistently producing bangers" actually looks like

There's no magic prompt. It's a system:

1. Read the real source material — not a summary
2. Extract the specific detail that makes it feel lived-in
3. Write to quality rules, not just instructions
4. Critique and rewrite before finalizing
5. Match genre to emotional energy, not to habit
6. Vary the batch sonically — don't let 10 songs all be acoustic folk

The `content/examples/` folder has 3 finished songs showing the full pipeline output: different genres, different emotional registers, different topics.
