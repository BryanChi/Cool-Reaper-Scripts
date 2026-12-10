# Audio to MIDI

REAPER script: select audio items, run **Audio to MIDI.lua**, pick a mode and press Convert.
Each item gets a new track right under its own with a MIDI item over the same span
(take pitch and playrate are taken into account).

| Mode | Engine | Good for |
|------|--------|----------|
| Auto | picks Poly, Mono or Drums | anything |
| Piano | Transkun (piano-only, trained on MAESTRO) | solo piano: notes, velocities, sustain pedal as CC64 |
| Poly | Basic Pitch (Spotify, ONNX Runtime) | piano, guitar, chords, mixes |
| Mono | pYIN, RMVPE or SwiftF0 pitch tracking | bass, vocals, leads; optional pitch bends (±2 semitones) |
| Drums | 3 drums: per-band onsets; 5 drums: ADTOF model | kick 36 / snare 38 / hat 42 (+ toms 47 / cymbals 49) |

Mono pitch trackers (the Engine row; Auto uses the same pick when it lands on Mono):
- **pYIN** (librosa): the original, no model.
- **RMVPE** (ONNX Runtime): the voice-conversion world's pitch model, best on singing and still
  steady on a voice with some band left in. Downloads its model (about 350 MB) from Hugging Face
  on first use.
- **SwiftF0** (ONNX Runtime, 0.1 MB model): very fast and the most even across instruments, but
  it can't go below 47 Hz (F#1), so use pYIN or RMVPE for a 5-string or drop-tuned bass.

Drum kit: **3 drums** is the original band-energy sorter. **5 drums** runs ADTOF
(Zehren et al., PyTorch port by xavriley): kick, snare, toms, hi-hat and cymbals, trained on real
recordings. Its weights are CC BY-NC-SA 4.0 (non-commercial).

Auto goes to Drums when the sound is mostly percussive, else runs Basic Pitch and switches to Mono
when it found few real chords (overtone ghosts like octaves and 12ths don't count).

Options: Fewer / Normal / More notes, shortest note (30 / 60 / 120 ms), pitch bends, snap to the
project grid, add ReaSynth, mute the original.

Needs ReaImGui and a Python venv `.venv-midi` next to the script (or in any Scripts subfolder).
The window offers to set it up on first run; by hand:

    python3 -m venv .venv-midi
    .venv-midi/bin/pip install --no-deps basic-pitch==0.4.0
    .venv-midi/bin/pip install -r requirements.txt
    .venv-midi/bin/pip install transkun soxr moduleconf   # Piano mode (pulls PyTorch)
    .venv-midi/bin/pip install rmvpe-onnx swift-f0      # Mono: RMVPE and SwiftF0
    .venv-midi/bin/pip install "git+https://github.com/xavriley/ADTOF-pytorch@85c192e78f716ea0b111cc8a5ee4a8f6a3a4f8a9"   # Drums: 5 drums

Any file REAPER plays works: files libsndfile can't read (M4A, AAC, ALAC, MP4) are decoded
to a temp WAV first with macOS's afconvert, or ffmpeg when there is one.

`AudioToMidi.py` also works on its own:

    .venv-midi/bin/python AudioToMidi.py --in song.wav --out notes.txt --mode auto --bends --pitch rmvpe --kit adtof

Piano vs Poly on a 25 s Salamander Grand render with known notes (onset F1, mir_eval):
Transkun 0.97 (velocity correlation 0.90), Basic Pitch 0.69 (0.77). Piano inside a full mix does
worse; split the piano out first (Stem Split, 6 stems).

5 drums vs 3 drums on a synthetic 4-bar kit loop (50 ms window): kick 12/12 both, snare 8/8 both,
hi-hat 31/32 vs 19/32, cymbals 2/2 vs none. Synthetic sine toms were missed by both.
