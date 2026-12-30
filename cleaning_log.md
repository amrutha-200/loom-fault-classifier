# Dataset Cleaning Log

Rules applied in the order specified in field-notes.md.

- wav/lv_0225.wav: Ignored; no CSV row exists.
- LV-0223: WAV file missing
- LV-0224: WAV file missing
- LV-0219: Exact duplicate WAV; earlier recording kept
- LV-0221: Exact duplicate WAV; earlier recording kept
- LV-0220: Exact duplicate WAV; earlier recording kept
- LV-0222: Exact duplicate WAV; earlier recording kept
- LV-0217: Exact duplicate WAV; earlier recording kept
- LV-0218: Exact duplicate WAV; earlier recording kept
- LV-0006: No technician condition; reserved for prediction
- LV-0008: No technician condition; reserved for prediction
- LV-0052: No technician condition; reserved for prediction
- LV-0058: No technician condition; reserved for prediction
- LV-0104: No technician condition; reserved for prediction
- LV-0180: No technician condition; reserved for prediction
- LV-0009: Disconnected sensor; standard deviation below 0.01 g
- LV-0141: Disconnected sensor; standard deviation below 0.01 g
- LV-0166: Disconnected sensor; standard deviation below 0.01 g
- LV-0184: Disconnected sensor; standard deviation below 0.01 g
- LV-0046: Sensor saturation: 3 or more consecutive limit samples
- LV-0076: Sensor saturation: 3 or more consecutive limit samples
- LV-0121: Sensor saturation: 3 or more consecutive limit samples
- LV-0136: Sensor saturation: 3 or more consecutive limit samples
- LV-0176: Sensor saturation: 3 or more consecutive limit samples

## Summary
- Original CSV rows: 224
- Unlisted WAV files: 1
- Missing labels reserved for prediction: 6
- Final clean labelled recordings: 201
- Dropped CSV recordings: 23
