# CodeState.hx setup guide
Install the class and other files [here](https://github.com/SquidBowl/SquidBowls-Realm-of-Guides/tree/main/classes/codestate) (28kb)

Contrary to what you might think, this is not a state where you can code. Rather, it's a recreation of Hotline 024's passcode menu. This script is NOT exclusive to Psych Engine but might need to be edited just a tad bit to be used, but nothing major.

1. Drag and drop the ``CodeState.hx`` into the respective folder. (If using Psych 0.7.x, be sure to put ``package.states`` at the top line)

![](https://github.com/SquidBowl/SquidBowls-Realm-of-Guides/blob/main/images/codestateguide/insidestates.PNG)

2. Put the images folder titled ``code`` into your mods images folder. In Psych Engine's case, that'd be ``assets/shared/images/``.

![](https://github.com/SquidBowl/SquidBowls-Realm-of-Guides/blob/main/images/codestateguide/insideshared.PNG)

3. Make a custom code by editing the update function! By default, there is one code, ``2934``. You can put your code in there, and make it run a function, by default it's ``loadCode();``. Edit the function, or add your own by copying and pasting, so that when enter/accept is pressed when it equals a certain code, the function is ran!

4. Now, we need a way to open the state. Assuming you don't have a button already set up, let's put the code below into our ``override function update(elapsed:Float)`` in ``MainMenuState.hx``
```
if (FlxG.keys.justPressed.C) {
    MusicBeatState.switchState(new CodeState());
}
```

5. Now, to make it play a song. By default entering a code takes you back to ``MainMenuState``. This varies among engines, but here's an example of how to do it in Psych.
```
PlayState.storyPlaylist = 'songnametoload';
PlayState.isStoryMode = false;
PlayState.SONG = Song.loadFromJson(PlayState.storyPlaylist[0].toLowerCase() + '-hard', PlayState.storyPlaylist[0].toLowerCase());
PlayState.campaignScore = 0;
PlayState.campaignMisses = 0;
LoadingState.loadAndSwitchState(new PlayState(), true);
FreeplayState.destroyFreeplayVocals();
```

IF YOU USE OR EDIT THIS IN ANY WAY, CREDIT ME! Or else I will turn you into a goomba...

