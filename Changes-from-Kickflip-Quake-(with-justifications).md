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

## v1.2

### Grind speed has been buffed from 280 to 320. Along with this, dynamic grind speed now exists if going faster than 320 units per second.

Very radical change but I think it's a good one. Makes high speed tricks viable without feeling awful, grinding no longer feels absurdly slow when compared to just walking. This feeling has also been slightly alleviated by the introduction of feather falling. More on that below.

### When going up a rail or going straight, fall speed is set to -120 (Less than half of the original Kickflip Quake's fall speed). When going down a rail or going faster than the default speed, fall speed is set to -280.

This is kinda complicated to explain, so I'll try and simplify it. When going uphill on a rail, your skate speed is decreased due to "gravity". Gravity doesn't exist in Kickflip Quake however, instead, your player is given a Z velocity of -280 to slow you down. This feels horrible, though. It's absurdly slow and makes tricks involving upwards slopes a nightmare to preform. Simply changing it to -120 though creates a new problem, in that going downhill is affected by the exact same Z velocity change. Changing it to -120 makes going downhill also feel bad, because you do not gain nearly the amount of speed you'd hope for. The solution is pretty simple, dynamically change the Z velocity change based on whether or not you're going uphill or downhill. Going straight also had the issue of falloffs feeling horrible. Despite going the same speed as regularly skating, you'd fall twice as fast as normal. This sucks. Now, going uphill and straight forward set you to roughly the same falling speed as just falling off a platform. Going downhill gives you a faster fall speed, because it feels better.

### It's no longer possible to fail a grind due to a lack of speed.

No value change made this feel good, be it an increase or decrease. I realized the issue wasn't that the punishment was too harsh, it's that there was a punishment for going "too slow". Just going up slopes was a dice roll, and that was horrible. Getting rid of it was the only solution I found that wasn't bad, and believe me, I tried everything.

### Exclamation marks do not have a space before them.

I didn't change this in Squirt's comments because they're his comments, I intend to keep them as they are. For everything the player can see though, this looked really dumb. I changed it, there's not a chance any reasonable person has a problem with this. 