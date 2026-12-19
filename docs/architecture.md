# Architecture

```
microphone / WAV
      |
  air.audio  --Observation-->  air.emote  --EmoteState-->  air.safety  --SafetyDecision-->  air.hamilton
```

All messages between modules are pydantic models in `src/air/contracts.py`.

## Audio front end

- 16 kHz mono input, held in a 30 s ring buffer.
- Silero VAD (with an energy-based fallback) marks speech frames.
- Every second, eGeMAPS functionals are computed over the last 5 s of speech.
- Quality checks flag clipping, low SNR and too little speech; low-quality windows are skipped.
- A per-call running mean is subtracted from the features so different voices are comparable.

## Emotion classifier

A LightGBM model trained on public acted-emotion datasets (CREMA-D, RAVDESS). It outputs one of four states plus a distress score between 0 and 1.

## Trend

An exponentially weighted moving average of the distress score, reported at 5, 15 and 30 second horizons for display.

## Escalation rules

Fixed thresholds from `config/safety.yaml`:

| Condition | Action |
|---|---|
| Distress score above the de-escalate threshold | Slow down and empathise |
| Distress score above the handoff threshold for several seconds | Hand off to a human |
| Audio missing or unreliable for too long | Hand off to a human |
| Otherwise | Continue |

## Responses

`air.hamilton` chooses a response from a fixed list, restricted to the actions the escalation rules allow.
