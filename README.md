# shorts-caption-kit

Word-by-word captions and a hook checker for YouTube Shorts, Reels and
TikTok scripts. Pure Python, standard library only — no dependencies.

<!-- After publishing, replace YOUR-USERNAME below to enable badges:
[![CI](https://github.com/YOUR-USERNAME/shorts-caption-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/YOUR-USERNAME/shorts-caption-kit/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
-->

## Why

Short-form captions read best 1–2 words at a time, large, and clear of
the platform buttons at the bottom of a 9:16 frame. This tool turns a
script (with word timings from your voiceover/TTS tool, or estimated
from speaking pace) into ready-to-burn **SRT** or styled **ASS**
captions, and checks your script's hook and length before you record.

## Install

```bash
git clone https://github.com/YOUR-USERNAME/shorts-caption-kit.git
cd shorts-caption-kit
pip install .
```

Or run without installing: `PYTHONPATH=src python -m shorts_caption_kit --help`

## Usage

Check a script's hook, word count and estimated duration:

```bash
shorts-caption-kit check examples/script.txt
```

Generate captions from word timings JSON:

```bash
shorts-caption-kit captions --timings examples/timings.json --out captions.ass
shorts-caption-kit captions --timings examples/timings.json --out captions.srt
```

No timings yet? Estimate them from the script:

```bash
shorts-caption-kit captions --script examples/script.txt --out captions.ass --wpm 170
```

Options: `--max-words` (default 2), `--max-chars` (default 18),
`--font-size` for ASS (default 64, on a 1080×1920 canvas).

### Timings format

```json
[
  {"word": "He", "start": 0.00, "end": 0.25},
  {"word": "watered", "start": 0.25, "end": 0.70}
]
```

A `{"words": [...]}` wrapper and `"text"` instead of `"word"` are also
accepted. Most TTS / forced-alignment tools can export this shape.

### Burn captions into a video

```bash
ffmpeg -i input.mp4 -vf "ass=captions.ass" -c:a copy output.mp4
```

## Python API

```python
from shorts_caption_kit import load_timings, group_words, to_ass, check_script

cues = group_words(load_timings("timings.json"), max_words=2)
open("captions.ass", "w").write(to_ass(cues))
print(check_script(open("script.txt").read()).to_text())
```

## Examples

See [`examples/`](examples/) for a sample script, timings, and the
generated `.srt` / `.ass` outputs.

## Tests

```bash
python -m unittest discover -s tests -v
```

## Contributing

Issues and pull requests are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
