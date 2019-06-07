Three goals of my fork:
1. User hears the name of a letter when pressing the key for that letter
2. User hears the name of a number after pressing the key for that number
3. User can change case (uppercase, lowercase) while playing the game

Similar project: http://mahdif.github.io/alphabets-game/ (live app) https://github.com/MahdiF/alphabets-game (github repo)
* alphabets-game implements all three of the above features
* In contrast to bambam, it lacks the following:
  * Random positioning of character
  * Changing colors
  * Pictures for non-alphanumeric keypresses (instead of a picture, it gives a chime sound and displays the typographic symbol for the keypress)

(Personal note: I did this before, and created a handful of versions of the code: bambam-0.1, -0.2, -0.3, up to 0.6.  It was very satisfying; however, I lost the code.  Now I am trying to recreate what I had before, but do it online so I cannot lose it again.)

## Hear letter sounds
* Create sound files 
  * Option A: record self, spouse, children
  * Option B: [find](https://www.google.com/search?q=sound+files+for+each+letter+of+alphabet) FLOSS-friendly file (think wikimedia)
    * https://evolution.voxeo.com/library/audio/prompts/alphabet/index.jsp : Short audio files; not as clear as I'd like
    * https://freesound.org/people/tim.kahn/packs/4371/ female voice, clear with trailing silence. Q: licensing?
* Add sound files to repository
* Update licensing information (if necessary)
* Q: Would it be better to load sound files during initalization, or to wait until a sound file is requested the first time, and then go grab it?  
  * A: The former seems much simpler, and the added startup time should be minimal, so I'll go with that.
* Look at code that calls up sound files for keypresses
  * Modify this code so that letters regex:[A-Za-z] play the corresponding sound file
  * Keep it simple: name the sound files a.ogg, b.ogg, c.ogg, etc; then requesting the necessary file is as simple as
~~~~
 playletter(letter l) {
   playsound(l+".ogg");
 }
~~~~
* BONUS: "Big A" when in upper case, "little a" when in lower case
  * Double Bonus: "Big" and "little" audio is optional (command-line switch) (Feature creep!)


## Hear number sounds

## Change case
