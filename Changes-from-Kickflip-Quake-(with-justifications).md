# Justifications for each change to the game.

It is highly unlikely that *anyone* has spent as much time in this mod as I have, as such, I feel like I understand well what makes this mod great. I will not fundamentally be changing what makes Kickflip Quake what it is, because in my opinion it's already fantastic. It's not an alternative to THPS, it's entirely a freestyle mod which encourages creativity over score. The score is still useless for this reason. Below are my justifications to each change in the source code, separated by versions.

## v1.1

### Removed the loss of stamina entirely.

Stamina has no reason to exist in this mod, it's an annoying feature that gets in the way of some tricks while not affecting others. You are unlikely to notice it in most tricks, and in the tricks where you do notice it, they become impossible without opening a multiplayer server and dropping an ammo bag. It's also annoying to move in general with stamina, as going up stair cases becomes a puzzle game. This mechanic sucks.

### Removed the loss of health when failing a trick or falling from height.

This also rarely comes into play, and is annoying. Your actual rate of healing is unaffected, you will still take normal damage from normal sources (ex. you will still take damage in lava and from being shot.) and will regenerate at the mod's intended rate. This also makes going up stairs easier.

### Changed trick names to match their IRL counterparts.

There's no shot anyone is upset with this change.

### Removed the credits message that displayed anytime a level was loaded. Credits to Squirt have been moved to the Help message (viewed by pressing F1.)

This mod is over two decades old at this point, and credits to Squirt remain in the game via the Help command. The issue is how long this message was on screen, you would have to wait it out every time a level was loaded. I did not like this, and I don't know anyone that did. I don't imagine Squirt still cares, wherever he is.

### Changed the Help message to credit Squirt and provide instructions on how to rebind keys.

Exactly what's written on the tin, the Help menu is now a bit more fleshed out. It was very annoying to learn how to bind keys before, that should no longer be the case.

### You no longer instantly die in water, slime, or lava.

You still take damage from slime and lava, water is still a bit odd to move in. I didn't see a reason for this to exist honestly.

### Removed the penalty for not looking in the direction you're moving when landing.

This is the most drastic change in my opinion. I believe it to be good though, it unlocks an interesting new piece of tech and makes certain tricks a bit more viable. It's also nice to not accidentally trigger this half the time.

### Removed both celebration sounds and both music tracks from the game.

You will generally be playing your own music when messing about with this mod, and the celebration sounds were annoying. The music is also very low quality, and may land me in copyright trouble. I don't want to deal with either of these issues, especially when I personally never listen to the music.

## v1.2 (Rise and Grind)

### Grind speed has been buffed from 280 to 320. Along with this, dynamic grind speed now exists if going faster than 320 units per second.

Very radical change but I think it's a good one. Makes high speed tricks viable without feeling awful, grinding no longer feels absurdly slow when compared to just walking. This feeling has also been slightly alleviated by the introduction of feather falling. More on that below.

### When going up a rail or going straight, fall speed is set to -120 (Less than half of the original Kickflip Quake's fall speed). When going down a rail or going faster than the default speed, fall speed is set to -280.

This is kinda complicated to explain, so I'll try and simplify it. When going uphill on a rail, your skate speed is decreased due to "gravity". Gravity doesn't exist in Kickflip Quake however, instead, your player is given a Z velocity of -280 to slow you down. This feels horrible, though. It's absurdly slow and makes tricks involving upwards slopes a nightmare to preform. Simply changing it to -120 though creates a new problem, in that going downhill is affected by the exact same Z velocity change. Changing it to -120 makes going downhill also feel bad, because you do not gain nearly the amount of speed you'd hope for. The solution is pretty simple, dynamically change the Z velocity change based on whether or not you're going uphill or downhill. Going straight also had the issue of falloffs feeling horrible. Despite going the same speed as regularly skating, you'd fall twice as fast as normal. This sucks. Now, going uphill and straight forward set you to roughly the same falling speed as just falling off a platform. Going downhill gives you a faster fall speed, because it feels better.

### It's no longer possible to fail a grind due to a lack of speed.

No value change made this feel good, be it an increase or decrease. I realized the issue wasn't that the punishment was too harsh, it's that there was a punishment for going "too slow". Just going up slopes was a dice roll, and that was horrible. Getting rid of it was the only solution I found that wasn't bad, and believe me, I tried everything.

### Exclamation marks do not have a space before them.

I didn't change this in Squirt's comments because they're his comments, I intend to keep them as they are. For everything the player can see though, this looked really dumb. I changed it, there's not a chance any reasonable person has a problem with this. 

## v1.3 (Runes, Powerups, and Funnies!)

### Reworked the Autoexec.cfg to contain more tweaks and appropriate labels

I had to add unto the Autoexec in order to account for my addition of the Backside 360 keybind. While at this, I decided to change other things as well. I'll go over these individually.

**Skate Binds**

I will later justify my reasoning for rebinding the Backside 360 to a single key rather than a combo, but it had to be added to this part of the config to work. While working in this section, it was only logical to add labels listing what trick was being bound. I also added an even more clear warning to not enable the addbot bind.

**Tweaks I use**

I added labels to the two existing Tweaks settings just to explain them a bit more. We also added 3 more Tweaks: viewsize, gl_font, and gl_cshiftpercent. Viewsize is to allow players to disable or enable the hud, gl_font is there to change the font, and gl_cshiftpercent will disable all filters. All of these are to make the default KFQuake experience far less annoying to set up. 

**Skate Aliases**

The user should quite literally never need to alter these, so I added more exclamation points. trick4 impulses needed to be added in order for the single keybind Backside 360 to work, so we added that as well.

### Adds a prettier menu font by default

The default Quake menu font is fine, but I personally always change it. So we added it by default, it can still be changed at any time in the Autoexec.cfg.

### Massively reworks the Github README file

The goal of this was to align the README with the current goal of KFQuake, as we've moved past simple QoL features to relatively meaningful additions and reworks of mechanics. Along with that, we cleaned up some text and added Preferences to the Keybinds sections. To go line by line explaining every change would be rather wasteful, they all align with these 2 beliefs.

### Restores runes and keys, allowing the game to be finished without cheating (with the exception of the maze of pain)

I have been trying to fix this since the inception of KFQuake itself, and we finally did it! The Maze of Pain is still broken due to requiring damage being dealt to the altars, and there is no way for the player to do that in Kickflip Quake. But this means every other level in Kickflip Quake can be done, no cheats required.

### Properly removes failing a trick by landing in the wrong direction due to a rare glitch

We did this before, but a glitch made it rarely reoccur in a mostly unpredictable fashion. I justified this already, so we don't need to do it again.

### Properly removes stamina (regenerating stamina still exists, just in case the player manages to delete shotgun shells

The player no longer consumes stamina during anything, and nothing costs stamina anymore. I'll probably remove the regeneration later, but I'll see how I feel about it later.

### Adds special abilities to all 3 powerups

This is just fun! Powerups are boring in the original Kickflip Quake since you cannot deal damage and living longer is mostly irrelevant in the context of the mod. I gave the abilities depending on the rarity of the powerup. Quad being the most common powerup completely unlocks air strafing, no tech required. Penta adds a vertical boost upwards when doing any tricks, the height being determined by the trick. Invis will completely remove all ways of failing a trick. Do a trick too close to the ground, fall off of a rail, take fall damage, nothing will put you in a stun state. It's pretty cool, the Acrophobia map with all 3 is pretty fun to fly around in.

### By default, the game will disable all cshift filters

With the addition of abilities to powerups and the mod no longer killing you in all liquids, I think cshift filters are annoying to constantly deal with. You can re-enable these, idk why you would though.

### The Backside 360 has been rebound to 1 key rather than a combo of 2 keys

There is a longstanding and annoying glitch in Kickflip Quake which occurs when multiple impulse commands are done in a short window. Because the Backside 360 used to require two impulse commands, this limit would constantly be reached. This usually meant the trick1 key would be held down and meant anything which implemented a Backside 360 incurred more risk than reasonable. This key can also be held down to do a basic grind > a Backside 360. There are no advantages to this trick being a combo rather than a single key.

### Adds an impulse command for Pentagram of Protection and Ring of Shadows, due to a lack of one in vanilla Quake

`impulse 255` gives the player Quad. There is no equivalent of this for Pentagram or Ring, so I added one. You can do `impulse 254` to give yourself Pentagram, or `impulse 253` to give yourself Ring. Considering there are now abilities implemented in the Powerups, I think this only makes sense. This should be in vanilla Quake, and I'm unsure why it's not.