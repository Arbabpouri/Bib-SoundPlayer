# Bib Sound Player

A lightweight Python utility for Windows that generates configurable or randomized PC speaker beep sequences using the built-in `winsound` module.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

## Features

- **Fixed Beep Sequences**: Play a specified number of beeps at a given frequency (Hz) and duration (ms) via `Bib.play_beep(freq, time)`.
- **Random Beep Music**: Generate randomized beep sequences with frequencies in `100–1200` Hz and durations in `300–500` ms via `Bib.play_music()`.
- **Input Validation**: Validates that play count, frequency, and duration are integers (and play count is positive) before playback.
- **Graceful Interruption**: Catches `KeyboardInterrupt` (`Ctrl+C`) and runtime exceptions cleanly during playback.

## Tech Stack

- **Language**: Python 3.x
- **Standard Library**: `winsound` (`Beep`), `random` (`randint`)
- **OS Requirement**: Windows (required by `winsound`)

## Project Structure

```text
Bib-SoundPlayer/
├── Beep.py
├── LICENSE
└── README.md
```

## Getting Started

### Prerequisites

- Windows operating system
- Python 3.x (no external packages required)

### Installation

```bash
git clone https://github.com/Arbabpouri/Bib-SoundPlayer.git
cd Bib-SoundPlayer
```

## Usage

### Run Directly

Running `Beep.py` as a script plays 20 random beeps (`Bib(20).play_music()`):

```bash
python Beep.py
```

### Use as a Module

```python
from Beep import Bib

# Play 5 beeps at 800 Hz for 300 ms each
player = Bib(5)
player.play_beep(freq=800, time=300)

# Play 10 random beeps (100–1200 Hz, 300–500 ms)
music_player = Bib(10)
music_player.play_music()
```

> **Note:** Each call to `play_beep` or `play_music` decrements `self.number` to `0`, so create a new `Bib` instance if you want to play another sequence.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
