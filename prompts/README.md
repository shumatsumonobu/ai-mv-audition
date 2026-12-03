# prompts

What the models were given. Results are in the [main README](../README.md).

| File | What it is | Given to |
|---|---|---|
| [still.png](still.png) | The first frame, 768 × 1376. AI-generated | all four video models |
| [video-prompt.txt](video-prompt.txt) | The video prompt, 744 characters | all four video models |
| [music-prompt.txt](music-prompt.txt) | The full music prompt with the lyrics, 6,795 characters | Lyria 3 Pro, together with a reference image of the scenes |
| [music-prompt-short.txt](music-prompt-short.txt) | The music prompt shortened to 3,644 characters, with the same lyrics | Eleven Music and Stable Audio 3 |
| [lyrics.txt](lyrics.txt) | The lyrics on their own, 28 lines | nothing directly; both music prompts contain them |

- The short prompt exists because the ElevenLabs prompt box takes at most 4,000 characters
- Left out of the short prompt: sentences that depend on the reference image, the descriptions of each scene picture, sentences that restate an earlier one, and the lists of rhyme words. The lyrics are unchanged
- The full prompt still says "the attached image". That image is not in this repository
