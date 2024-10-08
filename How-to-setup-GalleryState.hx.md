# GalleryState.hx setup guide
Install the class and other files [here](https://github.com/SquidBowl/SquidBowls-Realm-of-Guides/tree/main/classes/gallery) (76kb)

Welcome to using the ``GalleryState.hx`` (Commonly known as a "Class").
Assuming you're a newbie at Haxe, here's a step-by-step guide on how to set this baby up.

1. Put the provided ``GalleryState.hx`` inside of the ``source`` folder. By default, we're putting in ``sources/states/``. If you happen to put it in a different folder, change the ``package;`` at the top to either just ``package;`` (assuming it's just in the source folder), or change it to ``package states;`` if you're putting it in the states folder inside the source folder!

![](https://github.com/SquidBowl/SquidBowls-Realm-of-Guides/blob/main/images/galleryguide/insidestates.PNG)

2. Drag and drop the ``gallery`` folder you should've unzipped, and put it into wherever you store your images. For example, since the Gallery is built on base Psych 0.7.3, we'll be putting it in ``assets/shared/images/``

![](https://github.com/SquidBowl/SquidBowls-Realm-of-Guides/blob/main/images/galleryguide/insidegalleryfolder.PNG)

3. Now, edit the ``gallery.json`` inside the ``gallery`` folder to your liking. This is how we add more images to the gallery and edit the details for the specific image.

![](https://github.com/SquidBowl/SquidBowls-Realm-of-Guides/blob/main/images/galleryguide/insidejson.PNG)

4. Now, we need a way to open the state. Assuming you don't have a button already set up, let's put the code below into our 
``override function update(elapsed:Float)`` in MainMenuState.hx

```
if (FlxG.keys.justPressed.O) {
    MusicBeatState.switchState(new GalleryState());
}
```

5. Now compile, and press "O" in the main menu. You should now have your gallery open.
_____________________________________
## Finished Example

This is an example image for what can be done if you change up the assets inside.
![](https://github.com/SquidBowl/SquidBowls-Realm-of-Guides/blob/main/images/galleryguide/example%20image.jpg)




