# Mood to Music

Python scripts for detecting emotions from text or images and using an emotion
to request music recommendations from Spotify.

## Repository layout

```text
src/      Emotion-detection and music-recommendation scripts
LICENSE   Project license
```

## Setup

Use Python 3 and install the libraries used by the scripts:

```bash
python -m pip install spotipy transformers pillow
```

The Spotify recommender requires a Spotify developer application. Set its
credentials before running the recommender:

```bash
export SPOTIFY_CLIENT_ID="your-client-id"
export SPOTIFY_CLIENT_SECRET="your-client-secret"
export SPOTIFY_REDIRECT_URI="https://localhost:8888/callback"
```

Configure the same redirect URI in the Spotify developer dashboard. The
recommender is in `src/Music_recommender.py`; the emotion-detection scripts
are in `src/`.