# Contributing

Thanks for your interest in shorts-caption-kit!

## Getting started

```bash
git clone https://github.com/YOUR-USERNAME/shorts-caption-kit.git
cd shorts-caption-kit
python -m unittest discover -s tests -v
```

No dependencies are needed: the package uses only the Python standard
library, and contributions should keep it that way unless there's a
strong reason.

## Making a change

1. Open an issue first for anything larger than a small fix, so we can
   agree on the approach.
2. Keep changes focused; one topic per pull request.
3. Add or update tests for behaviour you change.
4. Make sure `python -m unittest discover -s tests` passes.
5. Describe what changed and why in the pull request.

## Good first contributions

- New caption styles / ASS presets
- Importers for timing formats from other TTS tools
- Checker rules (e.g. repeated words, reading-speed warnings)
- Documentation and example improvements

## Code of conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md).
