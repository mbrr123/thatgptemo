# AIR Assistance

Voice emotion detection for call-centre audio. AIR listens to the caller's voice (no speech-to-text) and estimates whether they sound calm, agitated or upset, so a human agent can step in when a call is going badly.

## How it works

1. **Audio front end** (`air.audio`): reads a WAV file or microphone, runs voice activity detection, and extracts standard eGeMAPS acoustic features with openSMILE over a short sliding window.
2. **Emotion classifier** (`air.emote`): a gradient-boosted classifier maps the features to one of four states (calm, agitated, subdued distress, uncertain) with a confidence score.
3. **Trend** (`air.forecast`): an exponentially weighted moving average smooths the distress score over the last few seconds.
4. **Escalation rules** (`air.safety`): simple thresholds in `config/safety.yaml` decide whether to continue, slow down, or hand the call to a human.
5. **Responses** (`air.hamilton`): picks a canned agent response allowed by the rules.

See [docs/architecture.md](docs/architecture.md) for details.

## Install

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e ".[audio,dev]"
```

Python 3.10 or newer.

## Run

```bash
python -m air.audio path/to/call.wav --realtime   # print features once per second
python -m air.audio --mic                          # live microphone
```

## Tests

```bash
pytest -m "not slow"
```

## Project layout

```
config/        YAML settings for the audio front end and escalation thresholds
src/air/       Python package
tests/         pytest suite
data/          local audio (not committed)
docs/          architecture and setup notes
```

## Team

Team ThatGPT.
