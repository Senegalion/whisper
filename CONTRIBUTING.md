# Contributing

## Workflow

`main` is protected — nobody pushes to it directly. Every change goes through a branch and a pull request.

```bash
git switch main
git pull
git switch -c feat/audio-segmentation

# work, commit often
git add -p
git commit -m "feat: split recordings on silence"

git push -u origin feat/audio-segmentation
# open a PR on GitHub
```

1. One branch = one task. Keep PRs small, a few hundred lines at most.
2. CI (ruff + pytest) has to pass before merging.
3. At least one other person reviews the PR.
4. We merge with **Squash and merge**, then delete the branch.
5. If `main` moved while you were working: `git pull --rebase origin main`.

### Branch names

`<type>/<short-description>`, lowercase, words separated by `-`:

`feat/whisper-embeddings`, `fix/resampling-rate`, `docs/common-voice-card`, `exp/clap-baseline`

### Commit messages

[Conventional Commits](https://www.conventionalcommits.org/), imperative mood:

```text
feat: add mel spectrogram extraction
fix: handle stereo files in loader
docs: add LibriSpeech dataset card
test: cover empty transcript case
refactor: move audio loading to io module
exp: compare CLAP and Whisper encoder on retrieval
chore: bump ruff
```

## Code style

Most of this is enforced by `ruff` (config in `pyproject.toml`) and runs automatically on commit via `pre-commit`. Fix with `ruff check --fix . && ruff format .`.

### Naming

Standard Python ([PEP 8](https://peps.python.org/pep-0008/)):

| What | Style | Example |
|---|---|---|
| functions, variables, modules | `snake_case` | `load_audio`, `sample_rate`, `audio_io.py` |
| classes | `PascalCase` | `AudioDataset` |
| constants | `UPPER_SNAKE_CASE` | `DEFAULT_SAMPLE_RATE = 16_000` |
| private helpers | leading `_` | `_pad_to_length` |

No `camelCase` in Python. Names should say what something is — `waveform`, not `x` or `data2`.

### Functions

Every public function has type hints for all arguments and the return value, plus a docstring in [Google style](https://google.github.io/styleguide/pyguide.html#383-functions-and-methods):

```python
from pathlib import Path

import numpy as np


def load_audio(path: Path, target_sr: int = 16_000, mono: bool = True) -> np.ndarray:
    """Load an audio file and resample it.

    Args:
        path: Path to the audio file (wav, flac, mp3).
        target_sr: Sample rate to resample to, in Hz.
        mono: If True, average channels into one.

    Returns:
        Waveform as float32 array with shape (samples,) if mono,
        otherwise (channels, samples).

    Raises:
        FileNotFoundError: If the file does not exist.
    """
```

Comments explain *why*, not *what* — the code already says what.

### Other rules

- Paths, model names and hyperparameters go in arguments or config, never hardcoded (no `/Users/someone/...`).
- Use `pathlib.Path`, not string paths.
- Use `logging`, not `print`, in `src/`.
- Set and record random seeds for anything that affects results.
- Code must run on CPU. If something needs a GPU, say so in the docstring.
- New dependencies: add to `pyproject.toml` and mention why in the PR.

## Tests

Tests live in `tests/`, files named `test_<module>.py`. Anything reusable — data loading, preprocessing, metrics — needs a test. Use small synthetic inputs (e.g. a generated sine wave), never real datasets.

## Notebooks

Fine for exploration. Once code is reused, move it to `src/`. Outputs are stripped automatically on commit, so notebooks stay diffable.

## Data

- Never commit audio, model weights or datasets — `data/` is gitignored.
- Before using a dataset, check its license and add a card in `docs/datasets/` (copy `_template.md`).
- Don't drop samples silently. If preprocessing filters something out, log how many and why.
- Write up experiments in `docs/experiments/`, including the ones that didn't work.
