# Mood to Music

A Python project combining emotion-detection scripts with a music-recommendation script.

## Project layout

```text
Music_recommender.py             Music recommendation logic
combined_emotion_detection.py   Combined emotion-detection workflow
emotion_detection_image.py      Image-based emotion detection
emotion_detection_text.py       Text-based emotion detection
LICENSE                          Project license
```

## Getting started

The repository does not include a dependency manifest. Review the imports and configuration in the scripts, install the required packages in a Python environment, and make any required model or data assets available before running them.

Run a script from the repository root, for example:

```bash
python Music_recommender.py
```

The emotion-detection scripts are separate entry points; inspect their input requirements before use. Keep local datasets, model weights, and credentials out of commits unless their terms permit redistribution.