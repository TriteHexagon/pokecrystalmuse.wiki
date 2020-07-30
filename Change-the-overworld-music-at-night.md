In DPPt and SuMo/USUM, the music for certain areas of the overworld changes during the night, helping with the immersion in the game. In the original GSC, the only music that changes during the night is the Johto Wild Battle theme, to a slower and "less aggressive" theme. In this tutorial, we'll extrapolate the changes applied to that single music to ever overworld theme in the game, and implementing a system that changes the music automatically during the night.

As a bonus, we'll also implement a night version of the Kanto Wild Battle theme using the same concept.

## Contents

1. [Understanding how the Johto Wild Battle night version is programmed](#1-Understanding-how-the-Johto-Wild-Battle-night-version-is-programmed)
2. [Adding a new Night version](#2-)
3. [(Optional)Adding softer drumkits]
4. [Adding the code that switches the music at night](#3-)
5. [Adding the rest of the music]

## Understanding how the Johto Wild Battle night version is programmed
You can skip this section, since knowing about how the original night song is programmed isn't essential to the rest of the tutorial. But if you're curious about how the original night song is programmed or the music engine in general, this is a good way to get started.

If you open the `johtowildbattlenight.asm` file, which contains this particular music, you'll immediately notice the file, at only 29 lines long, is way too small to contain the entire song. This is because, unlike the night versions in the later gens, this night music reuses almost the entire code of the regular daytime version. The file pretty much only contains the header defining the different channels (in this case, the Noise channel isn't used) and almost immediately calls the main loop of the daytime version for each channel (as defined by the last command in each channel, `sound_loop`). In short, the differences between **the daytime and night version isn't the notes themselves, but the way they are played**. Here are the main differences between the two versions:

* **Tempo:** The tempo of the song, as defined by the `tempo` command, is higher in the Night version (107 as opposed to 104). Note that the `tempo` command works in reverse to BPM: the higher it is, the slower the song plays.

* **Duty Cycle:** The duty cycle of Channel 2 (which carries the melody) is always 3 (corresponds to 75%) in the Daytime version, but is changed to 2 (corresponds to 50%) for the main loop of the Night version. This gives a softer feel to the music.

* **Channel 3 Waveform:** Unlike Channels 1 and 2, the third channel is programmable and can produce different waveforms from the usual "pulse" from the other two channels. The Gen 2 games use 10 different waveforms for their music, can be found in the `wave_samples.asm` file; some of these are close to a sine wave, making them very "soft", while others are much "sharper". The Night version of the Johto Wild Battle switches the wave sample 4 (which is relatively sharp) for wave sample 1, which is much softer.

## Adding a new Night version

## Adding the code that switches the music at night

## Adding the rest of the music

