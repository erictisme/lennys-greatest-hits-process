# Lenny's Greatest Hits — How It Was Made

This is the process behind [lennys-greatest-hits.vercel.app](https://lennys-greatest-hits.vercel.app) — 102 AI-generated songs from Lenny Rachitsky's podcast and newsletter archive. Won his "build something cool with my data" hackathon.

---

## The short version

Lenny has 638 pieces of content full of hard-won wisdom. Most people have read 10–20 of them. Songs stick in your head. If you can hum the lesson, you remember it.

So I turned his archive into an album. 102 songs. 11 albums. Topics like hiring your first 10 people, shipping before you're ready, not breaking your streak, and what it actually means to find product-market fit. Each track is rooted in a specific Lenny episode or newsletter.

---

## Who built this

I'm Eric — 28 years old, from Singapore. I have a violin diploma and sing in a church band. I'm not a developer. I built this entirely by directing AI tools — Claude Code for research and lyrics, Suno v5 for the music. No code written by hand.

I had writer's block for years. I'd stare at a blank page and nothing would come. This project broke that.

---

## What's in this repo

The song generation pipeline — not the web app.

```
PIPELINE.md                   Step-by-step: how a song goes from idea to MP3
content/
  prompt-template.md          The two-phase Claude prompt (research → songwriting)
  lyric-craft-guide.md        6 rules for lyrics that don't sound like AI slop
  artist-palette.md           How genre was chosen for each song
  examples/
    first-ten/                Liturgical folk — about hiring your first 10 people
    the-vibe-coder/           Dream-pop — about the rise of vibe coding
    burnout/                  Slow acoustic soul — about Andy Johns and burnout in tech
```

Each example includes the finished lyrics and the exact Suno prompt used to generate it.

---

## The two things that made the difference

**1. Two-phase pipeline.** Research first, songwriting second. Claude read the actual source material — not a summary — and extracted specific quotes, numbers, and the emotional core before writing a single word of lyrics. Skipping this produces generic AI lyrics. Reading the source produces songs with real detail.

**2. A critique-and-rewrite step.** After writing the first draft, the prompt instructs Claude to self-critique against a checklist, then rewrite. Most AI lyrics fail because there's no editing pass. This one has it built in.

---

## The length limitation question

Suno v5 has a per-generation character limit. The fix is keeping each section short — under 400 characters per pass — and using structure tags (`[Verse 1]`, `[Chorus]`, `[Bridge]`) so Suno knows exactly what it's building. Dense, syllable-counted lyrics (6–12 syllables per line) also help: Suno mumbles when lines are too long or contain hard consonant clusters.

See `PIPELINE.md` for the full breakdown.

---

© 2026 Eric Tan. All rights reserved.
