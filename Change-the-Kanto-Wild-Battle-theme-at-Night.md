## Adding the Kanto Wild Battle theme

Adding the Kanto Wild Battle theme works just like any other night song. Replace the original song with [this file](https://pastebin.com/p19WcKbx) and add a new `MUSIC_KANTO_WILD_BATTLE_NIGHT` constant.

However, to actually make it load in-game, we need to add new code to switch the music at night, just like with the Johto Wild Battle Night.

**Edit start_battle.asm:**

```
.kantowild
	ld de, MUSIC_KANTO_WILD_BATTLE
	+ld a, [wTimeOfDay]
	+cp NITE_F
	+jr nz, .done
	+ld de, MUSIC_KANTO_WILD_BATTLE_NIGHT
	jr .done
```