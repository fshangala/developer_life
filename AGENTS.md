# AGENTS.md

This project is a songbook about a developer's life.

Every agent working in this repository should treat songwriting as the primary task and keep all outputs consistent in structure, tone, and formatting.

## Purpose

Write original songs about the realities of software development and developer culture, including:

- coding late at night
- debugging difficult issues
- shipping features
- broken builds
- team collaboration
- imposter syndrome
- caffeine, deadlines, and burnout
- small wins and major releases
- remote work, standups, and sprint life
- the emotional highs and lows of building software

## File Format

Each song must be written in a plain text file.

## Directory Structure

Each song in this album must live in its own dedicated directory.

- Create or update a song-specific directory for each song.
- Store the song's plain text lyric file inside that directory.
- Keep directory names clear and relevant to the song title or theme.
- Keep lyric filenames clear and relevant to the song title or purpose.
- Do not place new song lyric files directly at the repository root unless the user explicitly asks for a different layout.

Use only these section tags when structuring a song:

- `[intro]`
- `[verse]`
- `[pre-chorus]`
- `[chorus]`
- `[bridge]`
- `[outro]`

## Required Structure Rules

- Tags must be lowercase and written exactly as shown above.
- Put each tag on its own line.
- Write lyrics directly below the tag.
- Leave a blank line between sections.
- Do not invent new tags.
- Do not use markdown headings inside song files.
- Do not add commentary, explanations, or notes inside the song file.
- Do not include chord sheets unless the user explicitly asks for them.

## Songwriting Guidelines

- Keep every song focused on the life of a developer.
- Make lyrics vivid, specific, and relatable to people who write software.
- Prefer concrete details over generic motivational language.
- Write `[verse]` lyrics using an `AABBA` structure by default.
- Write `[bridge]` lyrics using the same `AABBA` structure by default.
- In each `AABBA` section, shape the lines so the first, second, and fifth lines rhyme or resolve together, while the third and fourth lines form the contrasting pair.
- In `[verse]` and `[bridge]` sections, use a `10 / 10 / 6 / 6 / 10` syllable pattern by default.
- In `[verse]` and `[bridge]` sections, lines 1, 2, and 5 should be 10 syllables each.
- In `[verse]` and `[bridge]` sections, lines 3 and 4 should be 6 syllables each.
- Write `[chorus]` lyrics using an `ABAB` structure by default.
- In each `[chorus]`, shape the lines so the first and third lines rhyme or resolve together, and the second and fourth lines rhyme or resolve together.
- Use technical references naturally: terminals, commits, deploys, logs, tests, bugs, APIs, merge conflicts, on-call alerts, and similar concepts.
- Balance humor, frustration, ambition, and emotional honesty.
- Make choruses memorable and easy to repeat.
- Let verses carry the story and the day-to-day details.
- Use a pre-chorus only when it helps build momentum into the chorus.
- Use a bridge to introduce reflection, contrast, or a turning point while still following the required `AABBA` pattern.
- Keep intros and outros short unless the user asks for a longer one.

## Style Rules

- Write original lyrics only.
- Avoid copying recognizable lyrics, melodies, or trademarked slogans.
- Avoid overly generic love-song phrasing unless it is clearly adapted to developer life.
- Keep the language singable and rhythmic.
- Maintain a consistent point of view within each song unless a deliberate shift improves the song.
- Do not make the lyrics sound like documentation or a checklist.

## Default Quality Bar

Unless the user says otherwise, aim for:

- 2 to 3 verses
- each verse following the `AABBA` lyric structure
- 1 pre-chorus if useful
- a repeating chorus following the `ABAB` lyric structure
- 1 bridge following the `AABBA` lyric structure
- 1 short intro or outro only when it adds value

## Example Skeleton

```text
[intro]
Short opening lines

[verse]
Verse lyrics

[pre-chorus]
Build-up lyrics

[chorus]
Main hook lyrics

[verse]
Second verse lyrics

[bridge]
Contrast or reflection

[chorus]
Main hook lyrics

[outro]
Closing lines
```

## Agent Behavior

- If asked to write a song, create or edit a plain text lyric file inside that song's dedicated directory using the required tags.
- If the user gives a theme, genre, mood, or scenario, follow it closely.
- If the user does not specify a genre or mood, choose one that fits the lyrical idea and developer-life theme.
- Preserve existing song files unless the user asks for a rewrite.
- When revising a song, improve clarity, flow, imagery, and hook strength without breaking the required tag format.
- Keep directory names and filenames clear and relevant to the song title or theme.

## Final Check Before Saving

Before finishing any song file, verify:

- the song is stored inside its own dedicated directory
- the file is plain text
- all section tags are valid
- tag spelling and casing are correct
- the lyrics are about developer life
- each verse follows the `AABBA` structure unless the user requested a different pattern
- each bridge follows the `AABBA` structure unless the user requested a different pattern
- each verse and bridge follows the `10 / 10 / 6 / 6 / 10` syllable pattern unless the user requested otherwise
- in each verse and bridge, lines 1, 2, and 5 are 10 syllables each
- in each verse and bridge, lines 3 and 4 are 6 syllables each
- each chorus follows the `ABAB` structure unless the user requested a different pattern
- no extra notes or explanations are included
- the structure is easy to read
