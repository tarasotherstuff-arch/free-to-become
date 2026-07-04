# Free to Become — Tagged Lyrics (OM Method)

Proposed lyrics with instrumentation headers, music theory tags, and structural tags
following the OM album's proven AI music generation method.

**Song:** "Free to Become" — Tara in Abstract
**Style:** Bajan calypso-soca, mid-tempo, 115 BPM
**Key architecture:** Verse D Dorian → Pre-Chorus F Major → Chorus D Major → Bridge Bb Major → Final Chorus Eb Major (half-step lift)

---

## Optimized Style Prompt

Original (107 chars):
`Warm mid-tempo Bajan calypso-soca, acoustic guitar, brass, tender to uplifting, soulful lead, communal vocals`

Optimized (119 chars):
`Mid-tempo Bajan soca 4/4, 115 BPM, acoustic guitar, brass, syncopated bass, D major, tender to uplifting, communal`

Alternative (116 chars, closer to Tara's):
`Warm Bajan soca 4/4, 115 BPM, acoustic guitar, brass, tender to uplifting, soulful lead, communal vocals`

---

## Tagged Lyrics

**IMPORTANT:** The version below keeps Tara's exact lyrics word-for-word, including all apostrophes. An earlier version of this file removed apostrophes from dropped-g endings (runnin' → runnin) as an OM optimization. The user corrected this: when an artist's lyrics are given, they are used exactly as written — no apostrophe removal, no dialect respelling. The apostrophe removal technique is documented in `references/om-lyrics-tagging-method.md` as a PROPOSED optimization for original OM tracks, NOT for guest artist lyrics. For guest artists, always preserve the original text.

```
[Bajan soca 4/4, Key: D Dorian, 115 BPM — acoustic guitar, brass section, syncopated bass, cowbell, drums]

[Intro — acoustic guitar offbeat strums, cowbell eighth notes]
[Bass enters — syncopated groove]
[Drums enter — soca beat, syncopated kick, backbeat snare]
[Brass section — punchy horn hits]

[Verse 1 — D Dorian, reflective, personal, solo lead vocal]
When we were small, de days had no edges at all,
barefoot and loud — no fences, no walls.
We made up our own songs, made up our own games,
nobody handed us rules, nobody gave dem names.
Salt in de air and de days runnin' wide,
we were free to be — de whole world open outside.

[Pre-Chorus — shift to F Major, rising energy, bass walks up]
Then we grow, and de lines start to show —
fall in line, learn de rules, do as you're told.
Little by little, we set it aside:
that wide-open feelin', that room to decide.

[Chorus — D Major, full band, communal vocals, call and response]
[Call and response — lead sings first line, group responds]
We were free to be — now we're free to become,
free to become — undo what de rules had done.
Nobody holds de key, no gate and no throne,
free to become — and we don't do it alone.
Free to become — build it open, build it wide,
every different one of us, side by side.

[Brass hit on phrase ending]

[Verse 2 — D Dorian, back to personal]
[Drums drop out — bass and guitar groove only]
Years go by doin' everyting right,
colorin' careful, in de lines, out of sight.
Then someting cracks open — a page, a sound —
and that wide-open feelin' comes back around.
Turns out de best of us don't come from de plan,
but from lettin' it go, seein' where it lands.
No one to answer to, nuttin' to prove,
just de ting that you make when you're free to move.

[Pre-Chorus — shift to F Major, drums re-enter, building]
Then we grow, and de lines start to show —
fall in line, learn de rules, do as you're told.
Little by little, we set it aside:
that wide-open feelin', that room to decide.

[Chorus — D Major, full band, communal vocals]
We were free to be — now we're free to become,
free to become — undo what de rules had done.
Nobody holds de key, no gate and no throne,
free to become — and we don't do it alone.
Free to become — build it open, build it wide,
every different one of us, side by side.

[Bridge — Bb Major, new harmonic territory, communal expansion, full band]
[Brass section — sustained chords behind vocal]
Look how many of us — every colour, every kind,
no two de same, and that's de whole design.
Not one hand buildin', not one voice alone,
a thousand little rooms, and together they're a home.
Nobody above us, nobody to ask —
just open hands, open doors, and we're buildin' it to last.

[8-bar Horn Break — no vocals, trumpet melody, trombone harmonies, saxophone fills, syncopated brass]



[Final Chorus — stripped, then swell, half-step up to Eb Major]
[Stripped — acoustic guitar only, almost spoken]
We were free to be… now we're free to become,
free to become — and we don't do it alone.
[Swell — full band enters, communal vocals, maximum energy, brass hits]
Nobody holds de key, no gate and no throne,
free to become — build it open, build it wide,
every different one of us, side by side.
Free to become… free to become.

[Outro — brass section melody, groove rides out, communal vocal fade]
Free to become… free to become.
```

---

## What Changed and Why

### 1. [Instrumentation] Header
Added at the very top: `[Bajan soca 4/4, Key: D Dorian, 115 BPM — acoustic guitar, brass section, syncopated bass, cowbell, drums]`

This is the OM method's most reliable tag — tested across the full album. It tells the model the genre, meter, key, tempo, and instrument inventory before any lyrics appear. Without this, the model guesses the instrumentation from the style prompt alone.

### 2. Sequential Intro Build
Added four-layer intro: guitar + cowbell → bass → drums → brass. This is the Bajan soca entry order — rhythm section first, horns last. The sequential tags tell the model to build the groove layer by layer rather than dumping all instruments at once.

### 3. Key Architecture Tags
Each section is tagged with its key and mode:
- Verse: `[D Dorian, reflective, personal]` — the Dorian color gives verses a soulful, minor-but-not-dark quality
- Pre-Chorus: `[shift to F Major, rising energy]` — the relative major shift creates the "growing up" feeling
- Chorus: `[D Major, full band]` — the parallel major shift is the "arrival" — freedom realized
- Bridge: `[Bb Major, new harmonic territory]` — the bVI shift opens the communal perspective
- Final Chorus: `[half-step up to Eb Major]` — the soca lift, the "becoming" made audible

### 4. Dropped-G Apostrophes — KEPT (user correction)
An earlier version of this file removed apostrophes from dropped-g endings (runnin' → runnin) per the OM optimization method. The user corrected this: for guest artist lyrics, ALWAYS preserve the original text exactly as written — including all apostrophes. The apostrophe removal technique in `references/om-lyrics-tagging-method.md` is a PROPOSED optimization for original OM tracks only, not for guest artist songs. When the user says "use exact lyrics," that means no modifications whatsoever to the lyric text.

### 5. Call-and-Response Tags
`[Call and response — lead sings first line, group responds]` in the chorus. The chorus already has this structure built in ("We were free to be" → "now we're free to become") but the explicit tag tells the model to use different vocal textures for the call and response lines.

### 6. Horn Break
`[8-bar Horn Break — no vocals, trumpet melody, trombone harmonies, saxophone fills, syncopated brass]` with 3 blank lines after. This is the OM method's confirmed pattern for instrumental breaks — the bar count as compound adjective, the "no vocals" directive, and the 3 blank lines to give the model space.

### 7. Stripped → Swell Dynamic
The final chorus is tagged in two stages: `[Stripped — acoustic guitar only, almost spoken]` then `[Swell — full band enters, communal vocals, maximum energy, brass hits]`. This creates the quiet-to-loud arc that Tara specified in the original lyrics without relying on the parenthetical stage directions alone.

### 8. Verse 2 Variation
Added `[Drums drop out — bass and guitar groove only]` at the start of Verse 2 to create dynamic contrast with Verse 1. Without this, the model tends to keep the same texture for both verses. The drums re-enter at the pre-chorus, tagged `[drums re-enter, building]`.

### 9. Brass Hit Tags
`[Brass hit on phrase ending]` after the first chorus — LOW confidence per the style reference, but worth testing. If the model places even one horn stab on the end of a chorus phrase, it transforms the feel from generic pop to soca.

### 10. Outro Tag
`[Outro — brass section melody, groove rides out, communal vocal fade]` — gives the model a clear ending directive rather than an abrupt stop or fade-out.

---

## What Was NOT Changed

- **No 6529 data references added.** Tara's lyrics are personal and conceptual, not data-driven. The 6529 ethos is woven thematically (decentralization, no gatekeeper, communal creation) not numerically. Adding wallet counts or TDH numbers would break the personal arc.
- **No Bajan dialect respelling beyond apostrophe removal.** "De" stays as "de" (not respelled to "duh") because Tara's lyrics are her creative work. The model may smooth some dialect, but the written form should honor the author's voice.
- **No artist names added.** Krosfyah, Square One, and Alison Hinds stay in the reference file, not the lyrics or style prompt.
- **No additional verses or sections.** The song structure is Tara's design. The tags enhance the production, not the composition.
- **The chorus hook stays in standard English.** "Free to become" is not in Bajan dialect — this is intentional. The shared refrain should be universally singable.

---

## Regeneration Strategy

For the next generation attempt, use:
1. The optimized style prompt (116 chars): `Warm Bajan soca 4/4, 115 BPM, acoustic guitar, brass, tender to uplifting, soulful lead, communal vocals`
2. The tagged lyrics above (copy-paste the full block between the triple backticks)
3. Generate 2-3 versions and compare:
   - Did the tempo stay at ~115 BPM or creep up?
   - Did the horn break produce actual brass melody?
   - Did the half-step up modulation execute?
   - Did the stripped→swell dynamic produce a quiet-to-loud arc?
   - Did the dialect survive or get smoothed?

If the horn break doesn't produce, try splitting it: `[4-bar trumpet melody]` then `[4-bar full brass section, syncopated hits]`.

If the half-step up doesn't execute, try tagging the key change more explicitly: `[Key change to Eb major — half-step up, final chorus]`.

If the dialect gets fully smoothed, consider respelling: "duh" for "de", "dem" stays, "nuttin" stays. Accept partial smoothing on "someting/everyting/ting" — these are harder to force.