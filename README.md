# ai-mv-audition

**Same still. Same prompt. Same lyrics. Seven AI models, one take each. Who actually followed the script?**

I made a music video with Veo and Lyria. Then I handed the exact same script to five other models and watched what they did with it. Not "which one looks best" — just: I asked for specific things, so did I get them?

It's an audition, not a benchmark. One take each, no scores, no ranking. A second take could go differently.

[![The four video takes playing side by side](assets/side-by-side.gif)](assets/side-by-side.mp4)

## The takes

### Video

Press play. Kling and Vidu come with sound they added themselves.

<table>
<tr>
<th width="25%">Veo 3.1 Fast</th>
<th width="25%">PixVerse V6</th>
<th width="25%">Kling 4.0</th>
<th width="25%">Vidu Q4 Preview</th>
</tr>
<tr>
<td><video src="https://github.com/user-attachments/assets/b4748537-00c3-408a-93a2-ecb6b707e430" controls></video></td>
<td><video src="https://github.com/user-attachments/assets/b523670a-d853-4426-b63a-b9cdfa92b6de" controls></video></td>
<td><video src="https://github.com/user-attachments/assets/b6b304a2-dc1d-4af0-b5c6-891adbc24be6" controls></video></td>
<td><video src="https://github.com/user-attachments/assets/2108df3b-9277-482a-80f6-a35f8941505e" controls></video></td>
</tr>
<tr>
<td align="center">camera locked, but she stops shouting in the last second and one hand lets go</td>
<td align="center">shouts to the end, but the camera wobbles</td>
<td align="center">camera locked, but she stops shouting in the last second</td>
<td align="center">shouts to the end, but the camera creeps in</td>
</tr>
<tr>
<td align="center">paid API</td>
<td align="center">free plan</td>
<td align="center">free plan</td>
<td align="center">free plan</td>
</tr>
</table>

### Music

Press play. The purple shape is the song's own waveform. The shaded band is where the script says "go quiet".

<table>
<tr>
<th width="50%">Lyria 3 Pro</th>
<th width="50%">Stable Audio 3</th>
</tr>
<tr>
<td><video src="https://github.com/user-attachments/assets/ff8cba92-6dd0-4f8b-bd11-7991505d9f78" controls></video></td>
<td><video src="https://github.com/user-attachments/assets/f796fefa-3f91-4241-ae13-16afdc66c779" controls></video></td>
</tr>
<tr>
<td align="center">goes quiet in the band. The only one that does</td>
<td align="center">stays loud straight through</td>
</tr>
<tr>
<th>Eleven Music, take 1</th>
<th>Eleven Music, take 2</th>
</tr>
<tr>
<td><video src="https://github.com/user-attachments/assets/26ab96ca-f46d-49dd-b089-cb363c584c0a" controls></video></td>
<td><video src="https://github.com/user-attachments/assets/6d58be66-f63d-4989-9e27-b51782622a3b" controls></video></td>
</tr>
<tr>
<td align="center">stays loud. First 30 seconds only, <a href="https://elevenlabs.io/music/songs/XOFuDIbUsZihXs47OOb8">full song here</a></td>
<td align="center">stays loud. First 30 seconds only, <a href="https://elevenlabs.io/music/songs/UvA3QKExADo4EXN4F1Yc">full song here</a></td>
</tr>
</table>

## The script

Everyone got the same material, from a music video called "Dead Serious".

<table>
<tr>
<td width="200"><img src="prompts/still.png" width="180" alt="The still: a singer on a bedroom floor under ultraviolet light, shouting into a microphone"></td>
<td>

**Video** — this still as the first frame, plus a [744-character prompt](prompts/video-prompt.txt). What it asks for:

- she keeps shouting: "her mouth stays wide open and working"
- "Her hands stay on the microphone where they are"
- "The camera is fixed and does not move"
- "Nothing new appears in the frame"

**Music** — one prompt with [28 lines of lyrics](prompts/lyrics.txt). What it asks for:

- 75 seconds, no longer
- 170 BPM
- drums and bass drop out from 0:17 to 0:29

The lyrics end like this:

> Dead serious. Go laugh.<br>
> Voice cracks. I don't take it back.

</td>
</tr>
</table>

## Who followed the script

### Video

| The script says | Veo 3.1 Fast | PixVerse V6 | Kling 4.0 | Vidu Q4 Preview |
|---|---|---|---|---|
| Keep shouting | stops at about 2.8 s | yes, to the end | stops at about 2.8 s | yes, to the end |
| Hands stay on the mic | one lets go after about 3 s | yes | yes | yes |
| Camera doesn't move | yes (0 to 1 px) | no, the wall wobbles by up to 8 px | yes (0 px) | no, the wall slides 27 px by the end |
| Nothing new in the frame | yes | yes | yes | yes |

Here's the same five moments from each clip, cropped to the face and hands. Watch the right-hand column.

![The same five moments from each clip, one row per model](assets/frames.png)

- Nobody nailed all four. PixVerse and Vidu kept her shouting but let the camera move. Veo and Kling locked the camera but ran out of shout
- The camera row is measured, not eyeballed: I tracked two patches of the back wall against the first frame, with each clip scaled to 360 × 640. In the Vidu clip the wall slides steadily upward, about 4% of the frame height by the end, which is what a slow push-in looks like. In the PixVerse clip it wobbles back and forth
- From 3.0 s on, Veo drops her head with the mouth closed. Kling keeps the mic at her lips with the mouth nearly closed
- Nobody asked for sound. Kling added a voice and Vidu added one shouted syllable on repeat, and I couldn't find a switch to turn it off in either app
- The mouth and hands rows I read off each clip at 6 frames per second, by eye. Played at normal speed, none of the three free-plan clips had motion that looked wrong to me

### Music

| The script says | Lyria 3 Pro | Eleven Music, take 1 | Eleven Music, take 2 | Stable Audio 3 |
|---|---|---|---|---|
| 75 seconds | 73.7 s | 75.0 s | 75.0 s | 75.1 s |
| 170 BPM | 172.02 | 169.95 | 169.99 | 170.00 |
| Go quiet from 0:17 to 0:29 | yes, 7.5 dB down | no | no | no |

- Length and tempo: everyone basically got it. All four songs land within about 2 BPM
- The quiet section is where they split. Lyria pulls the drums and bass like the script says. The other three keep going at full volume. You can see it on the cards above: Lyria's waveform gets thin inside the band, the others don't
- Take 2 from Eleven Music goes silent for its last 3 seconds, from 1:12
- **The prompts weren't identical, and that matters.** ElevenLabs caps the prompt box at 4,000 characters, so ElevenLabs and Stable Audio got a shortened prompt (same lyrics). Lyria got the full one plus a reference image, which isn't in this repo. So the gap could be the model, or it could be the shorter prompt. This record can't tell you which
- What I thought, as one listener: Lyria is my favourite, with the fullest beat. Eleven Music isn't bad, and take 2 grew on me the second time; its beat is mostly a bass-like sound. Stable Audio has vocals, but they're quiet, and I found the quality poor

## What the free plans actually give you

Five of the seven were made on free plans, in the web apps. Here's what you get without paying.

| | PixVerse | Kling | Vidu | ElevenLabs | Stable Audio |
|---|---|---|---|---|---|
| Makes it | yes | yes | yes | yes | yes |
| Lets you download it | yes | yes | yes | no | yes |
| Watermark | top right | bottom right | bottom right | not applicable | not applicable |
| Sound you didn't ask for | none, once switched off | a voice | a shout | not applicable | not applicable |
| Cost of this take | 30 credits | 40 credits | 0 credits, one-time 1080p trial | 2,250 credits for two songs | 4 credits |

Watch the defaults. Leave them alone and they eat your credits.

| Service | Out of the box | What I used |
|---|---|---|
| PixVerse | audio and multi-shot on, 38 credits | both off, 30 credits |
| Kling | reference mode, 5 s, 50 credits | keyframe mode, 4 s, 40 credits |
| Vidu | reference to video, 16:9, 8 s | image to video, 4 s |
| ElevenLabs | two songs per run | left as it was, which is why there are two takes |
| Stable Audio | four takes of 30 s, 16 credits | one take of 75 s, 4 credits |

### Why Eleven Music is only 30 seconds here

The free plan has no song download, so the full songs aren't in this repo. The app does give free users two things, and I used both.

- **A public page per song.** The full 75 seconds plays there, no account needed
- **A "share as video" export.** Its audio is the first 30 seconds of the song. I exported four times and got videos of 29.9, 29.9, 59.9 and 89.9 seconds; the longer ones just loop the same 30 seconds. The exports are in `music/` as [take 1](music/eleven-music-v2-take1-share-export.mp4) and [take 2](music/eleven-music-v2-take2-share-export.mp4)

The two `first-30s.mp3` files are the audio from those exports, cut to 30 seconds and re-encoded with FFmpeg from AAC at 129 kbps.

## The numbers

### Video

| | Veo 3.1 Fast | PixVerse V6 | Kling 4.0 | Vidu Q4 Preview |
|---|---|---|---|---|
| **How it was made** | | | | |
| Service | Vertex AI | pixverse.ai | kling.ai | vidu.com |
| Plan | paid API | free | free | free |
| Made on | 2026-11-21 | 2026-11-30 | 2026-11-30 | 2026-11-30 |
| Mode | image to video | image to video | keyframes, still as start frame | image to video |
| Settings | 720p, 4 s, 9:16 | 540P, 5 s | 720p, 4 s, auto ratio | 1080p, 4 s |
| Cost | $0.40 | 30 credits | 40 credits | 0 credits (one-time 1080p trial) |
| **What came out** | | | | |
| Size | 720 × 1280 | 576 × 1024 | 716 × 1280 | 1076 × 1928 |
| Length | 4.00 s | 5.04 s | 4.04 s | 4.04 s |
| Codec, bitrate | H.264, 2.5 Mbps | H.264, 1.8 Mbps | H.264, 6.9 Mbps | H.265, 3.2 Mbps |
| Watermark | none | top right, changes shape | bottom right | bottom right |
| Audio | none | none (switched off) | added; no off switch found | added; no off switch found |

- The PixVerse clip is 5 s because that's what the app was set to. The other three were set to 4 s
- The PixVerse watermark changes from text to a logo mark between about 1.8 and 3.5 s
- The clips differ in resolution, so I didn't compare fine detail

### Music

| | Lyria 3 Pro | Eleven Music (Music v2) | Stable Audio 3 |
|---|---|---|---|
| **How it was made** | | | |
| Service | Vertex AI | elevenlabs.io | stableaudio.com |
| Plan | paid API | free | free |
| Made on | 2026-11-21 | 2026-11-29 | 2026-11-30 |
| Prompt | [6,795 characters](prompts/music-prompt.txt) and one reference image | [3,644 characters](prompts/music-prompt-short.txt) | [3,644 characters](prompts/music-prompt-short.txt) |
| Settings | prompt and image only | length 1:15, two songs per run | length 75 s, one take |
| Cost | $0.08 | 2,250 credits for both takes | 4 credits |
| **What came out** | | | |
| File | [mp3](music/lyria-3-pro.mp3) | first 30 s: [take 1](music/eleven-music-v2-take1-first-30s.mp3), [take 2](music/eleven-music-v2-take2-first-30s.mp3) | [mp3](music/stable-audio-3.mp3), 320 kbps |
| **Mean level by section** | | | |
| 0:00–0:06, intro | −29.6 dB | −20.5 and −17.9 dB | −21.1 dB |
| 0:06–0:17, full beat | −13.5 dB | −14.3 and −13.2 dB | −14.5 dB |
| 0:17–0:29, the quiet section | −21.0 dB | −12.4 and −12.9 dB | −12.8 dB |
| 0:29–0:50, beat returns | −13.4 dB | −12.3 and −12.4 dB | −14.4 dB |
| 0:50–end, final section | −12.9 dB | −11.7 and −13.3 dB | −14.1 dB |

The Eleven Music figures here and above were measured on the full 75-second audio as the app plays it, not on the 30-second files in this repo.

## How I checked

- **Mouth and hands** — each clip sampled at 6 frames per second with FFmpeg, read by eye
- **Camera** — each clip scaled to 360 × 640 and sampled at 4 frames per second; two patches of the back wall matched against the first frame by sliding them until the difference is smallest. The figure is the largest shift found
- **The frame comparison image** — one frame every 0.8 s
- **Tempo** — [Beat This!](https://github.com/CPJKU/beat_this) 1.1.0 for the beats; BPM from the mean interval between beats, leaving out places where a beat was missed
- **Level by section** — FFmpeg `volumedetect`, `mean_volume`
- **Size, length, codec, bitrate** — `ffprobe`

Prompt box limits I ran into: 4,000 characters on ElevenLabs, 5,000 on PixVerse.

**If you try this yourself**

- Probably the same — whether a free plan makes it, whether you can download it, where the watermark sits, the output size
- Probably different — the picture and the sound themselves, how long she keeps shouting, whether the camera moves, the sound Kling and Vidu add, how long you wait in the queue, how many free credits you get that day

**What I didn't check**

- How many of the lyric lines each song actually sings. That needs a transcript of every song against the lyrics
- A second take. One take says what happened once, not how often a model follows the script
- Picture quality at matching resolution
- The paid plans of the five services, and their APIs
- What decides the length of the Eleven Music video export

## Terms

Everything here is shared for non-commercial purposes. I read each service's terms on 2026-11-30. This is my reading, not legal advice.

| Files | Made with | What the terms say about free-plan output |
|---|---|---|
| video/pixverse-v6.mp4 | PixVerse | Non-commercial use; sharing to other platforms is allowed ([terms](https://pixverse.ai/en/terms-of-service), 4.1 and 4.3) |
| video/kling-4.0.mp4 | Kling AI | Commercial use needs written permission; asks for the brand and logo label when distributing ([terms](https://kling.ai/docs/user-policy), 4.5 and 4.6) |
| video/vidu-q4-preview.mp4 | Vidu | Personal, non-commercial use; watermarks must not be removed or hidden ([terms](https://www.vidu.com/terms), 3.4 and 5.3) |
| music/stable-audio-3.mp3 | Stable Audio | Free-plan tracks may be distributed, including as standalone tracks ([licensing page](https://kb.stability.ai/knowledge-base/stable-audio-commerical-and-usage-licensing)) |
| music/eleven-music-v2-* | Eleven Music | Attribution is required when distributing (these files were created with Eleven Music); the free plan has no song download ([Eleven Music terms](https://elevenlabs.io/eleven-music-model-specific-terms)) |
| video/veo-3.1-fast.mp4, music/lyria-3-pro.mp3, prompts/still.png | Veo, Lyria and Gemini image generation on Vertex AI | Made through the paid API |

- Watermarks are left as they came
- Several files carry the AI-content labels their services embed: C2PA content credentials, and an `AIGC` tag in the Kling and Vidu files. They are left in place
- The person in the still is AI-generated and is not a real person

## Directory layout

```
ai-mv-audition/
├─ README.md
├─ CLAUDE.md   rules for working in this repository (Japanese)
├─ LICENSE
├─ prompts/    what the models were given: still, video prompt, music prompts, lyrics
├─ video/      the four clips, as downloaded
├─ music/      the songs, as downloaded or exported
└─ assets/     made for this README: frame comparison, song cards, social preview
```

Each folder has a short README that says what every file is and how I got it.

## Author

週末ものづくり部 — [@shumatsumonobu](https://x.com/shumatsumonobu)

## License

MIT — see [LICENSE](LICENSE)

- MIT covers the text of this README and `assets/frames.png`
- The clips and songs are outputs of the services named above, and their use follows each service's terms ([Terms](#terms))
- The still, the prompts and the lyrics in `prompts/` are my own material from the music video "Dead Serious", and are not under MIT
