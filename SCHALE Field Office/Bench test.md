---
cssclasses: [ba-wide, ba-roster]
tags: [equipment, signal-team]
---
## Reference signal

Listen for two distinct notes. The second begins half a second after the first.

![[Waveform.png]]

![[Reference chime.wav]]

| Cue | Start | Frequency | Operator |
| --- | ---: | ---: | --- |
| Ready | 0.00 s | 660 Hz | [[Aris]] |
| Depart | 0.50 s | 880 Hz | [[Shiroko]] |

## Decoder

```javascript
// Convert sample positions to elapsed seconds.
function elapsed(sample, sampleRate = 22050) {
  return sample / sampleRate;
}
```

Compare the [[Cue sheet.pdf|printable cue sheet]] with the [[Signal trace.mp4|timing animation]]. The **Equipment** folder also holds the timing data, decoder source, raw samples, and zipped handoff. Return to the [[Field briefing]] to check off the test.
