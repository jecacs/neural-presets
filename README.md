# Neural DSP Guitar Presets

Seven guitar tones inspired by Mastodon, Pantera and Pink Floyd. I dialed them in on my **Carvin DC800 with EMG pickups** using Archetype Nolly X and Archetype Misha Mansoor X.

[**Download all presets (ZIP)**](https://github.com/jecacs/neural-presets/archive/refs/heads/main.zip) · [How to import](#how-to-import)

## Pick a tone

You only need the plugin listed for your preset. All presets use built-in cabinets and effects, so you can play them without external impulse responses or a DAW.

| Artist | Song | Plugin | Preset | Sound |
| --- | --- | --- | --- | --- |
| Mastodon | The Last Baron | Nolly X | [The Last Baron - Outro Solo](Mastodon/nolly/The%20Last%20Baron/The%20Last%20Baron%20-%20Outro%20Solo.xml) | Bright lead with pronounced upper mids, long sustain and reverb |
| Pantera | Domination | Nolly X | [Domination Rhythm](Pantera/nolly/Domination/Domination%20Rhythm.xml) | Dry rhythm for the intro riff |
| Pantera | 10's | Nolly X | [10's Solo](Pantera/nolly/10%27s/10%27s%20Solo.xml) | Lead with 343 ms delay and reverb |
| Pantera | Cowboys From Hell | Nolly X | [CFH - Solo](Pantera/nolly/Cowboys%20From%20Hell/CFH%20-%20Solo.xml) | Lead with 285 ms delay and reverb |
| Pantera | Cowboys From Hell | Nolly X | [CFH - Solo Dry](Pantera/nolly/Cowboys%20From%20Hell/CFH%20-%20Solo%20Dry.xml) | Alternate EQ, delay and reverb off |
| Pantera | Cowboys From Hell | Misha Mansoor X | [CFH - Solo Misha](Pantera/mansur/Cowboys%20From%20Hell/CFH%20-%20Solo%20Misha.xml) | Lead with 285 ms delay and reverb |
| Pink Floyd | Time | Misha Mansoor X | [Time Solo](Pink%20Floyd/mansur/Time/Time%20Solo.xml) | Sustained lead with 312 ms delay and room ambience |

## How to import

1. Download and unzip the collection. Open the folder for the artist, plugin and song. The `mansur` folder is for Misha Mansoor X and `nolly` is for Nolly X.
2. Open the matching standalone app or load the plugin in your DAW.
3. In the preset menu, choose **⋮ → Import** and select the `.xml` file. Look for its name under **User**.

To download one preset, follow its link in the table and choose **Download raw file** on GitHub. The files use Neural DSP's native binary format despite the `.xml` extension.

## Dial it in

If your pickups have a different output level, play the same phrase a few times and adjust **Input** before touching the amp gain. Listen for the attack of the pick and how a held note fades.

- **Time Solo** starts at −3 dB input. Try a short phrase followed by a rest to hear where the repeats sit.
- **CFH - Solo Dry** has its own gain, EQ and output settings. Start with your listening level low and match the volume when comparing it with **CFH - Solo**.

For bulk installation on macOS and file verification, see [AGENTS.md](AGENTS.md).
