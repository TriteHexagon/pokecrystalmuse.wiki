In DPPt and SuMo/USUM, the music for certain areas of the overworld changes during the night, helping with the immersion in the game. In the original GSC, the only music that changes during the night is the Johto Wild Battle theme, to a slower and "less aggressive" theme. In this tutorial, we'll extrapolate the changes applied to that single music to ever overworld theme in the game, and implementing a system that changes the music automatically during the night.

As a bonus, we'll also implement a night version of the Kanto Wild Battle theme using the same concept.

## Contents

1. [Understanding how the Johto Wild Battle night version is programmed](#1-Understanding-how-the-Johto-Wild-Battle-night-version-is-programmed)
2. [Adding a new Night version](#2-)
3. [(Optional)Adding softer drumkits](#3-Adding-softer-drumkits)
4. [Adding the code that switches the music at night](#4-)
5. [Adding the rest of the music](#5-)

## Understanding how the Johto Wild Battle night version is programmed
You can skip this section, since knowing about how the original night song is programmed isn't essential to the rest of the tutorial. But if you're curious about how the original night song is programmed or the music engine in general, this is a good way to get started.

If you open the `johtowildbattlenight.asm` file, which contains this particular music, you'll immediately notice the file, at only 29 lines long, is way too small to contain the entire song. This is because, unlike the night versions in the later gens, this night music reuses almost the entire code of the regular daytime version. The file pretty much only contains the header defining the different channels (in this case, the Noise channel isn't used) and almost immediately calls the main loop of the daytime version for each channel (as defined by the last command in each channel, `sound_loop`). In short, the differences between **the daytime and night version isn't the notes themselves, but the way they are played**. Here are the main differences between the two versions:

* **Tempo:** The tempo of the song, as defined by the `tempo` command, is higher in the Night version (107 as opposed to 104). Note that the `tempo` command works in reverse to BPM: the higher it is, the slower the song plays.

* **Duty Cycle:** The duty cycle of Channel 2 (which carries the melody) is always 3 (corresponds to 75%) in the Daytime version, but is changed to 2 (corresponds to 50%) for the main loop of the Night version. This gives a softer feel to the music.

* **Channel 3 Waveform:** Unlike Channels 1 and 2, the third channel is programmable and can produce different waveforms from the usual "pulse" from the other two channels. The Gen 2 games use 10 different waveforms for their music, can be found in the `wave_samples.asm` file; some of these are close to a sine wave, making them very "soft", while others are much "sharper". The Night version of the Johto Wild Battle switches the wave sample 4 (which is relatively sharp) for wave sample 1, which is much softer.

## Adding a new Night version

To start off, we'll add the night version of New Bark Town into the game. [Here's a link to the file containing the original song, plus the night version at the bottom](https://pastebin.com/XjgQCb8i). Adding a new night version music to the game works exactly the same way as adding any other new song; [there's already a tutorial for that](https://github.com/pret/pokecrystal/wiki/Add-a-new-music-song), and the process here is mostly the same.

There's a slight caveat though: Instead of adding the night version in a separate file like explained in section 4 of the other tutorial, **you need to replace the entire original song with this new file**. There are two reasons for this: first, since the night version reutilizes much of the same code as the daytime version, both separate files would need to be in the same section, otherwise the game wouldn't compile (if you noticed, both versions of the Johto Wild Battle are in the same section in the `audio.asm` file, although they are in separate files); second, the code of the original song was altered, essentially creating more subroutines that can be called as needed by the new night version. But don't worry, the original song will play in exactly the same way as before. Name the new music constant `NEW_BARK_TOWN_NIGHT`.

However, if you try to compile the game, you'll get this error: `make: section ... is too large`. The reason for this is because the music sections are very well compacted, which makes it difficult to add even a couple of new bytes corresponding to the new songs without overfilling a bank. A way to solve this is moving the altered song to a brand new section:

```
SECTION "Songs 2", ROMX

...
INCLUDE "audio/music/dancinghall.asm"
INCLUDE "audio/music/contestresults.asm"
INCLUDE "audio/music/goldenrodcity.asm"
INCLUDE "audio/music/azaleatown.asm"
-INCLUDE "audio/music/newbarktown.asm"
INCLUDE "audio/music/route30.asm"
INCLUDE "audio/music/route29.asm"
INCLUDE "audio/music/route42.asm"
INCLUDE "audio/music/cherrygrovecity.asm"

...

+SECTION "Altered Songs", ROMX
+INCLUDE "audio/music/newbarktown.asm"
```
Now it should work, and the new night version should be in the game! You can use it like any other song in the game, for example adding it to a specific map in New Bark Town. But the objective is to play this version only during the night, and in all maps that play the New Bark Town song.

## Adding the code that switches the music at night

The way we are going to make the game switch the music at night is by "hijacking" the code that loads the music into the ram. But first, we need a way to tell the game what are the "pairs" of songs we want to switch between. We are going to do that through a table.

First, create **home/audionighttable.asm**:

```
+NightMusicTable:
+night_music: MACRO
+	db \1, \2
+ENDM
+	night_music MUSIC_NEW_BARK_TOWN,    MUSIC_NEW_BARK_TOWN_NIGHT
+	db -1 ; end
```
Then include it in **home.asm**
```
INCLUDE "home/sprite_anims.asm"
INCLUDE "home/audio.asm"
+INCLUDE "home/audionighttable.asm"
INCLUDE "home/mobile.asm"
```
This file contains a table with two constants on each row: the first column has the daytime version of a song, and the second column contains the nighttime version of the same song.

On its own, this table doesn't do anything. We need the code to *actually* change the music when it's nighttime. For that, we'll create a new function.

Edit **home/map.asm**, adding this code at the end (thanks to ISSOtm for helping me with this code):
```
+ChangeMusicIfNight::
+	ld a, [wTimeOfDay]
+  	cp NITE_F
+	ret nz
+	ld hl, NightMusicTable
+.loop
+    ld a, [hli]
+    cp -1
+    ret z
+    cp c
+    ld a, [hli]
+    jr nz, .loop
+    ld c, a
+    ret
```
What this function does is first see if the time of day is night; if not, we return to where we were before. If the time of day is nigh, the table we created earlier is loaded and the constants in the first column are sequentially compared to the constant in `c` until the end of the table. If there's a match, `c` is updated with the constant on the same row and the second column of the table.

Now, we just need to do a small edit on the same **home/map.asm** file to actually call this function:

```
GetMapMusic::
	push hl
	push bc
	ld de, MAP_MUSIC
	call GetMapField
+	call ChangeMusicIfNight
	ld a, c
	cp MUSIC_MAHOGANY_MART
```
And that's it! The night version of New Bark Town should now play during the night whenever that particular song is loaded!
However, there's still a little edit we need to do to fix a small oversight you might not even notice:

Edit **home/audio.asm**

## Adding softer drumkits

## Adding the rest of the music

