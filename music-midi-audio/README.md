# ML Music MIDI Audio

This repository contains the music/MIDI exercise from the notebook.

## What this exercise covers

The exercise demonstrates how music can be represented using numbers:

- MIDI as digital sheet music
- piano-key IDs such as C4 = 60
- encoding a melody as numeric values
- creating a MIDI file with `music21`
- converting MIDI to WAV audio with FluidSynth
- displaying the resulting audio

The example melody is:

`C4, C4, G4, G4, A4, A4, G4`

which is encoded as:

`[60, 60, 67, 67, 69, 69, 67]`

## Notebook

Open `notebook.ipynb` to run the exercise.

## Requirements

Install the Python dependencies with:

```bash
pip install -r requirements.txt
```

The original notebook also installs/downloads FluidSynth, `wget`, `midi2audio`, and a Soundfont as part of the exercise.

## Project structure

```text
ml-music-midi-audio/
├── README.md
├── notebook.ipynb
└── requirements.txt
```
