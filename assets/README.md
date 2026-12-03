# assets

Files made for the [main README](../README.md) from the clips in `video/` and the songs in `music/`. All of them were made with [FFmpeg](https://ffmpeg.org).

| File | What it is | Made from |
|---|---|---|
| [frames.png](frames.png) | Five moments from each clip (0, 0.8, 1.6, 2.4, 3.2 s), cropped to the face and hands | the four clips in `video/` |
| [side-by-side.mp4](side-by-side.mp4) | The four clips playing at the same time, with what happened written under each. 1280 × 720, 8 s (the 4 seconds twice), no sound | the four clips in `video/` |
| [side-by-side.gif](side-by-side.gif) | The same thing as a GIF, 960 × 540 at 12 frames per second, shown at the top of the main README | side-by-side.mp4 |
| `card-*.mp4` | A card for each song: its name, its waveform, a line that follows playback, and the song as the audio track | the song in `music/` |
| [social-preview.png](social-preview.png) | The image shown when the repository link is shared, 1280 × 640: the same moment (3.2 s) from each clip | the four clips in `video/` |

How they were made

- **Frame comparison** — one frame every 0.8 s; each frame cropped to 70% of the width and 60% of the height, starting 10% in from the top left; five frames per row
- **Side by side** — each clip cut to its first 4 s, scaled to 320 × 568 and placed in a row. No audio, so that sound from different models is not mixed
- **Cards** — 960 × 540 at 15 frames per second. The waveform is `showwavespic` on the mono mix with a square-root scale, so quiet parts stay visible. The shaded band covers 0:17 to 0:29, the section the prompt asks to be quiet. The audio is re-encoded to AAC at 192 kbps
- **Eleven Music cards** — the same, using the first 29.8 s of each share export. A longer export only repeats those seconds

The players in the main README are the four clips from `video/` and the four cards from here, uploaded to GitHub as attachments, because GitHub only shows a player for attached videos. They are the same files as the ones in this repository (same size and length).

The cards are for looking and listening. The measurements in the main README were taken from the original files, not from these.
