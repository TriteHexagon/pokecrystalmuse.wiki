In DPPt and SuMo/USUM, the music for certain areas of the overworld changes during the night, helping with the immersion in the game. In the original GSC, the only music that changes during the night is the Johto Wild Battle theme, to a slower and "less aggressive" theme. In this tutorial, we'll extrapolate the changes applied to that single music to ever overworld theme in the game, and implementing a system that changes the music automatically during the night.

As a bonus, we'll also implement a night version of the Kanto Wild Battle theme using the same concept.

## Contents

1. [Understanding how the Johto Wild Battle night version is programmed](#1-Understanding-how-the-Johto-Wild-Battle-night-version-is-programmed)
2. [Adding a new Night version](#2-)
3. [Adding softer drumkits]
4. [Adding the code that switches the music at night](#3-)
5. [Adding the rest of the music]

## Understanding how the Johto Wild Battle night version is programmed
You can skip this section, since knowing about how the original night song is programmed isn't essential to the rest of the tutorial. But if you're curious about how the original night song is programmed or the music engine in general, this is a good way to get started.

If you open the `johtowildbattlenight.asm` file, which contains this particular music, you'll immediately notice the file, at only 29 lines long, is way too small to contain the entire song. This is because, unlike the night versions in the later gens, this night music reuses almost the entire code of the regular daytime version. Here's the entire code for the Johto Wild Battle Night music:

```
Music_JohtoWildBattleNight:
	channel_count 3
	channel 1, Music_JohtoWildBattleNight_Ch1
	channel 2, Music_JohtoWildBattleNight_Ch2
	channel 3, Music_JohtoWildBattleNight_Ch3

Music_JohtoWildBattleNight_Ch1:
	tempo 107
	volume 7, 7
	duty_cycle 3
	pitch_offset 2
	vibrato 16, 2, 5
	sound_loop 0, Music_JohtoWildBattle_Ch1.body

Music_JohtoWildBattleNight_Ch2:
	duty_cycle 3
	vibrato 32, 3, 6
	pitch_offset 1
	sound_call Music_JohtoWildBattle_Ch2.sub1
	note_type 12, 12, 2
	octave 4
	note G_, 6
	pitch_offset 1
	duty_cycle 2
	sound_loop 0, Music_JohtoWildBattle_Ch2.body

Music_JohtoWildBattleNight_Ch3:
	note_type 12, 1, 1
	sound_loop 0, Music_JohtoWildBattle_Ch3.body
```
As you can see, the file pretty much only contains the header defining the different channels (in this case, the Noise channel isn't used) and almost immediately calls the main loop of the daytime version for each channel (as defined by the last command in each channel, `sound_loop`). In short, the differences between **the daytime and night version isn't the notes themselves, but the way they are played**. Here are all the differences between the two versions:

* **Tempo:** The tempo of the song, as defined by the `tempo` command, is 107 (about 179 BPM) in the Night version, as opposed to 104 (about 185 BPM) in the Daytime version, a difference of 6 BPM.

* **Duty Cycle:** The duty cycle of Pulse 2 (which carries the melody) is always 3 (corresponds to 75%) in the Daytime version, but is changed to 2 (corresponds to 50%) for the main loop of the Night version. This gives it a softer feel.

* **Wave:**

## Adding a new Night version

## Adding the code that switches the music at night

## Adding the rest of the music

