# Voices

VideoDubber speaks with **voices**, and every voice belongs to an **engine** (the
model that speaks it). This page explains the voice library: which engines and
voices exist, how they are downloaded and checked, what the licence badges mean,
and how the catalog is maintained. Cloning a voice from a recording is in
[VOICE_CLONING.md](VOICE_CLONING.md).

## For users: the Voices screen

Open **Giọng đọc / Voices** in the top bar.

- **Engines** (top card): each engine with what it can do, its licence, and an
  **Install** button per build when it is not installed. An engine downloads
  once; after that every voice it ships is ready, offline too. On a computer with
  an NVIDIA card an engine may offer a **GPU build** next to the CPU build; the
  app marks the one that runs well here ("Fits this computer") but you can
  install either.
- **Filters**: search by name, style or licence (diacritics optional: "hai dang"
  finds "Hải Đăng"), language, engine, gender, Vietnamese regional accent,
  licence, installed only, favourites only.
- **Each voice**: ☆ to favourite it (favourites come first in every list),
  ▶ to play a sample, its tags, its size, its **licence badge** (hover for the
  exact licence and the credit line), and **Install**.
- **Samples play before anything is installed.** The app downloads the sample
  once, checks it against the checksum in the catalog, and keeps it in its
  temporary cache (Settings → Storage can clear it; it downloads again when
  played).

A voice is picked per project in the new-project wizard ("Voice") and in the
editor's Project panel. The wizard lists only the voices of the chosen
Text to speech engine for the target language, and changing the engine changes
the list (and the chosen voice, to that engine's recommended one): a voice of
another engine would stop the dub at Start. **Listen**, beside the list, plays
the chosen voice there. The wizard's link "Listen to and compare every voice"
opens this screen on the target language, with **Back to the new project** at
the top; the form keeps everything entered in it while you are away (in memory
until the app closes, cleared once the project is created).

### Reading a text aloud

**Công cụ / Tools → Đọc văn bản / Read aloud** has a voice read a text, with no
project, and saves the reading as an audio file. The Voices screen leads there
too: **Đọc văn bản / Read a text aloud** at the top, and **Read a text** beside
every installed voice and every voice of your own.

- Paste or type the text: up to 100,000 characters, about two hours of speech.
  A blank line starts a new paragraph. The screen counts the sentences and
  estimates the length as you type.
- Choose the voice (your own voices first, then your favourites) and press
  **Listen**: it plays the first sentence of your text in that voice. A voice
  that speaks many languages asks which language the text is in.
- **Speed** from 0.5× to 2×. A voice that cannot change its own speed is
  stretched, at the same pitch. The **pauses** after each sentence and each
  paragraph stay as set at any speed.
- **Format**: MP3 (plays everywhere), M4A (AAC), Opus (the smallest files for
  speech), Ogg Vorbis, FLAC or WAV (lossless). Only the formats this computer's
  FFmpeg can write are offered. A lossy format has a quality choice; the
  recommended one already sounds like the voice itself.
- **Loudness**: podcast and audiobook −16 LUFS (the default), YouTube and
  Spotify −14, TV and radio −23, or unchanged.
- **Also save subtitles (.srt)**: each sentence on screen while it is said, for
  a video made from the reading.

**Read aloud** starts it. The reading goes on if you leave the screen: it shows
in the activity list, and the screen picks it up again when you come back.
**Save as…** writes the audio (and the .srt beside it) where you choose, and
**Show in folder** opens that folder. Until it is saved, a reading is kept for a
day in VideoDubber's temporary files, while the app stays open. Sentences the
same voice has already said with the same words come from the cache instead of
being said again. Nothing leaves the computer unless you choose an OpenAI voice,
which the list marks "cloud, billed": your text is then sent to OpenAI and
billed to your key.

An AI agent does the same over MCP with `read_aloud` (see MCP.md).

#### Expression: pauses, pace, tone and emphasis

**Biểu cảm / Expression** makes a reading sound less flat. It stays off until you
turn it on, uses no AI and sends nothing anywhere: the voice reads as usual, then
the app shapes the sound. Dubbing never uses it.

- **Style**: Audiobook, Storytelling, News or Calm sets the speed, the pauses and
  the tone at once. Change any of them afterwards and the style becomes Custom.
- **Tone of the whole reading**: calm, warm, happy, excited, sad or serious. A
  tone changes the pace, the pitch and the colour of the voice a little.
- **Pause by punctuation**: a little longer after a question or an exclamation,
  longer after an ellipsis, and at a colon or a dash inside a long sentence.
- **Marks in the text**: words in square brackets. Write them by hand, or with
  the toolbar over the text: select some words, then press a button. Vietnamese
  and English words both work.

| Mark | What it does |
|---|---|
| `[ngừng 1s]` · `[pause 500ms]` | A pause where it stands, up to 30 s. |
| `[chậm]…[/chậm]` · `[nhanh]…[/nhanh]` | Slower (85 %) or faster (115 %). `[chậm 70%]` or `[tốc độ 1.2x]` sets the pace. |
| `[to]…[/to]` · `[nhỏ]…[/nhỏ]` | Louder (+3 dB) or softer (−4 dB). `[to 6dB]` sets how much. |
| `[giọng cao]…[/giọng cao]` · `[giọng trầm]…[/giọng trầm]` | A little higher or lower (1.5 semitones). `[giọng cao 3]` sets how much. |
| `[nhấn]…[/nhấn]` | Emphasis: a little slower, louder and higher, with a short beat before. |
| `[buồn]…[/buồn]`, and the other tones | Another tone for one passage. |
| `[cười]` · `[thở dài]` · `[hắng giọng]` | A laugh, a sigh, clearing the throat. Only VieNeu 3.8 voices make them (experimental); other voices leave them out. On a voice of your own (a clone), a sound often garbles the word right after it, so listen and keep sounds rare. |

`[/]` closes the passage opened last. Square brackets that are not a mark, such
as a chapter title `[Chương 1]`, are read as written, and the screen lists them.
Turn off **Read the marks in the text** when a text has many brackets of its
own. Without Expression, every bracket is read as written.

A sentence is still voiced once and kept: changing a tone, a pace or a pause
voices nothing again, it only reshapes the sentences already said. A mark that
starts or ends inside a sentence cuts it there with a short break, and each piece
is voiced on its own; the subtitles keep the sentence whole. **Listen** plays
the voice alone, without the shaping. The pitch is changed by the app: with
Rubber Band in FFmpeg (the Windows build) the voice keeps its timbre; without it
(the macOS build), a pitch change also moves the timbre slightly.

### Engines

| Engine | Voices | Languages | Runs on | Download |
|---|---|---|---|---|
| **VieNeu-TTS 3.8** | 25 presets + voice cloning | Vietnamese | CPU, or an NVIDIA GPU | ~0.9 GB (CPU), ~4.6 GB (GPU, PyTorch) |
| **VieNeu v3** (the ten earlier voices) | 10 presets | Vietnamese | CPU, or an NVIDIA GPU | ~1.5 GB / ~4.5 GB |
| **ZeroTTS** | 8 presets | Vietnamese | CPU (7× faster than real time on Apple Silicon, 2.5× on a Windows desktop CPU) | ~1.5 GB |
| **Piper** (built in) | 183 voices, 2,719 speakers | 53 languages | any computer | each voice 20–120 MB |
| **Kokoro** | 54 presets | English, Japanese, Chinese, Spanish, French, Hindi, Italian, Portuguese | CPU (3× faster than real time on a Windows desktop, 5–7× on Apple Silicon) | ~0.5 GB |
| **Supertonic 3** | 10 presets, each in 31 languages | incl. Vietnamese (slow: lines about twice as long, so prefer VieNeu or ZeroTTS for Vietnamese), Korean, Japanese | CPU (3–4× faster than real time on a Windows desktop, 6× on Apple Silicon) | ~0.5 GB |
| **OpenAI** (cloud, opt-in) | 11 | many | OpenAI's servers; needs an API key | none |

Why two VieNeu engines: VieNeu's SDK 3.8 dropped four of the ten voices the app
shipped first (among them the old default, Ngọc Lan). A project keeps the voice
it was made with, so the older engine stays, and new projects default to 3.8.
Voices never change by themselves: a project whose voice its engine does not
have stops at **Start** with the voice, its engine and what to do, instead of
speaking in another voice.

**Multi-speaker Piper models** (VCTK, LibriTTS, vivos…) hold many speakers in one
download; a speaker is the voice id plus `#index` (`en_GB-vctk-medium#12`).

### Licence badges

| Badge | Meaning |
|---|---|
| Free to use | CC0, public domain, MIT, Apache-2.0, BSD: commercial use included. |
| Attribution | CC BY, CC BY-SA, GPL data: usable commercially with credit (the credit line is in the badge's tooltip). |
| Use restrictions | OpenRAIL (Supertonic): commercial use allowed except the uses it forbids; speech must be disclosed as machine-generated. |
| Non-commercial | CC BY-NC and research-only datasets. |
| Service terms | A cloud service's voices, under its terms. |
| Unclear | The source does not state a licence; the tooltip links the model card. Check it before commercial use. |

The badge is the catalog's reading of the upstream model card, not legal advice.

## Casting: which speaker gets which voice

**Choose voices by gender** (the editor's Project tab → Cast; MCP `cast_voices`)
gives every detected speaker a voice. The screen is in the
[user guide](USER_GUIDE.md#voices-for-minor-speakers); these are its rules
(`voices/casting.ts`, `voices/castGroups.ts`, `voices/speakerCast.ts`).

- **Characters, not speaker ids.** The speaker ids the character sheet gives one
  name are ranked by their talk time together and get one voice.
- **The user's lead voices first** (Voices → Lead voices, up to six per gender,
  in order) to the most-heard characters, then their other confirmed clones, then
  the built-in voices. A narrator or a system voice takes neither a lead nor a
  clone. The reply's candidates (the voices a swap or a pool may use) list the
  lead voices first and mark them `lead`: the list read as if every clone were
  offered alike (claude-dubber, 2026-12-07). Every confirmed clone stays a
  candidate, since a swap may name any of them.
- **A voice palette** (0.31.0, claude-dubber C1). The user wanted a few voices for
  a whole series, each shared by several characters (four men's voices and six
  women's), and claude-dubber got it only by swapping every speaker with its own
  script: 213 swaps for Xuyên Không, 45 for one part of Bọ Hung. **Cast only these
  voices** (the Cast panel, and New project, so a preset saved from it keeps
  it; `settings.voicePalette`, `cast_voices` `palette`) casts each gender from its
  list and nothing else:
  - its voices, in its order, go to the most-heard characters (a lead voice or a
    clone to a character only, never a narrator);
  - every other speaker, most-heard first, takes the voice whose speakers it
    clashes with least, then each moves while a move lowers its clash. Two
    speakers on one voice clash by 20 for each time one answers the other within
    3 s, plus 2 for each minute both are heard in the same 2-minute window
    (claude-dubber's own colouring, `PALETTE_TURN_GAP_MS`, `PALETTE_WINDOW_MS`);
  - the notes name up to five pairs that still share a voice where they meet;
  - a gender the palette leaves out is cast as usual, a voice kept for one main
    character is never shared, and a speaker detected later takes the palette's
    first built-in voice that is not a lead voice (a lead one only when the
    palette has no other built-in, never a clone).
- **Every speaker of a gender swapped by hand** keeps a built-in default voice for
  that gender. An applied cast with every speaker swapped used to clear both
  defaults, and claude-dubber set them back by hand on 44 parts (C5).
- **A dub waiting in the queue takes its voices** where it waits until its voice
  step starts (C2; RUN_QUEUE.md).

### What speaker detection cannot tell apart

- **The gender is read from the voice's pitch.** A man speaking high or in a
  put-on voice reads as a woman: Mật Danh 006's clowns, Hầu Cô and Captain Sa Sa
  were cast women's voices (2026-12-07). `get_speakers` says how sure each gender
  is; set the right one with a swap, or with `cast_voices` `genders` (in the
  editor: **Man** / **Woman** beside a speaker the cast asks about). A gender
  you give is never asked about again. Where no speaker talks long enough to
  compare voices with, pitch alone decides, and the cast does not trust a
  woman's gender read that way: an animated Tôn Ngộ Không read female at 286 Hz
  and was cast a woman's voice (claude-dubber C23). The cast lists such
  speakers with their pitch and asks; a cast applied before anyone answers
  leaves them the project's voice.
- **Many speaker ids for few characters.** When a cast has at least twice as
  many voices as the character sheet has characters, plus four, and 30 % of the
  talk is past the most-heard as many, its notes offer to detect the speakers
  again for that many (`detect_speakers` `numSpeakers`), or to give the lines
  their character's id by the text (`adjust_lines` `speakerId`). An animated
  short heard 60 ids for its 9 characters.
- **Alike voices share one speaker id.** In an animation one actor often voices
  several characters, and characters with alike voices come out as one speaker.
  On the two subtitle-read series of 2026-12, claude-dubber relabelled 7,696 of
  8,186 lines of Mèo (64 characters) and 11,865 of 12,670 of Mật Danh 006 (69)
  from the text (C14). Measured on Mèo against its labels:
  - each detected speaker taken as its main character leaves 67.9 % of the lines
    right, and moving every line's window 150–800 ms either way, or taking only
    its first or second half, does no better;
  - of 938 pairs of lines of two characters at most 0.5 s apart, 296 got the same
    detected speaker, and in 244 of those the detection heard one speaker
    throughout the 3 s around the change.

  The voice prints themselves do not part those characters, so no rule over them
  can; nor did any voice-print relabelling measured on Xuyên Không (2026-11-30:
  six models, vocals only, thresholds, line clustering, anchors). The lines can
  (who is addressed, names, turn-taking): set the speaker of a line in the
  editor, or `adjust_lines` `speakerId`, before a series' parts are made. No code
  changed for it.

## How it works

- **The catalog** is a reviewed snapshot inside the app:
  `packages/node-orchestrator/src/voices/catalog/<engine>.json`, one file per
  engine, each listing its upstream sources at **pinned commits**. Every file a
  voice downloads carries its URL (at that commit, never a branch), sha256 and
  size; the installer refuses a download that does not match, discards it and
  starts over (`setup/installer.ts`, `verifyPinned`).
- **Routes** (`voices/voiceRoutes.ts`): `GET /voices` (filters: `language`,
  `engine`, `gender`, `accent`, `license`, `installed`, `favorite`, `kind`, `q`,
  `limit`, `offset`), `GET /voices/engines`, `GET /voices/:id/preview`,
  `PUT /voices/:id/favorite`, `POST /voices/:id/install` (`{ packId? }`).
  `GET /setup/voices` and `POST /setup/install-voice` are unchanged.
- **Previews** (`voices/previewCache.ts`): downloaded by the orchestrator (the
  webview only loads media from it), checked against their sha256, cached in
  `<config>/cache/voice-previews/<sha256>.<ext>`.
- **Favourites**: `<config>/voices/favorites.json`.
- **MCP**: `list_voices` (the same filters) and `install_voice`. No MCP tool can
  create a cloned voice or record consent; that is the user's, in the app.

## Maintaining the catalog

```bash
node scripts/gen-voice-catalog.mjs            # every engine
node scripts/gen-voice-catalog.mjs piper      # one engine
node scripts/check-voice-catalog.mjs          # also part of `pnpm check`
```

To move an engine to a newer upstream, change its revision in `SOURCES`
(`scripts/gen-voice-catalog.mjs`), regenerate, and review the diff, licences
first. The generator reads the dataset licence from each Piper `MODEL_CARD`;
cards that only say "See URL" or nothing land in **Unclear** until someone reads
the source and records the answer in `scripts/voice-license-overrides.json`
(`{ "<voice id>": { "category": "...", "label": "..." } }`).

Voice ids are stored in projects: **an id never changes**. A voice an engine
update removes stays in the catalog with `replacedBy` naming its stand-in, so
the run gate can suggest it.

### Samples we render ourselves

Piper and ZeroTTS host a sample of every voice upstream. VieNeu 3.8, Kokoro and
Supertonic do not, so their samples are made here, once, and published as
assets of the GitHub release **`voice-previews-1`**, a pre-release that is never
marked Latest (the updater follows Latest). Each voice says one greeting in its
own language (Vietnamese when it speaks Vietnamese), 64 kbps mono MP3, about
30-70 KB:

```bash
# an orchestrator with the engines installed (spare port, isolated home)
node scripts/render-voice-previews.mjs --orchestrator http://127.0.0.1:5291 --release voice-previews-1
gh release create voice-previews-1 --prerelease --latest=false --notes-file <notes> <tmp>/vd-voice-previews/*.mp3
node scripts/gen-voice-catalog.mjs vieneu && node scripts/gen-voice-catalog.mjs kokoro && node scripts/gen-voice-catalog.mjs supertonic
```

The render script writes `scripts/voice-previews.json` (URL, sha256, size per
voice), which the generator merges into the catalogs. `--match <regex>` with
`--force` redoes some voices (then `gh release upload --clobber` the files).
**Listen to, or at least transcribe, every new sample before publishing it.**
The first render of Kokoro's Japanese voices was 20-25 s of espeak-ng reading
each kanji by its name; Whisper large-v3 caught it, and Kokoro now phonemizes
Japanese and Chinese with misaki, the G2P its voices were trained with.

The check enforces: ids unique across engines, the id prefix naming the engine
(`vieneu38-`, `vieneu-v3-`, `zerotts-`, `kokoro-`, `supertonic-`, `openai-`;
anything else is Piper), every file and preview pinned and hashed, every voice
with a licence category and label.

### Adding an engine

1. Its catalog generator in `scripts/gen-voice-catalog.mjs` and its id prefix in
   `voiceEngineOfId` (shared `models/voices.ts`) and the check script.
2. Its `VoiceEngineInfo` in `voices/voiceCatalog.ts` (provider id, packs,
   languages, cloning, speed control, licence).
3. Its engine pack(s) (`engines/enginePackCatalog.ts`, `engines/uvRequirements.ts`,
   a launch spec in `engines/engineManager.ts`) and its provider
   (`providers/registry.ts`).
4. Its adapter in the engine server (`workers/tts-engine-neural/vd_tts_engine`).
5. Strings: `voices.engine.<id>` and `voices.engine-about.<id>` in both
   `en.json` and `vi.json`.
