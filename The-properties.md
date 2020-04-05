# The properties

The Dialogbox plugin contains many propertys to make it as customizable as a self made Dialogbox.
![The inspector with the Dialogbox properties](https://i.imgur.com/m1t0asQ.png)

Let's begin!

<h2>Properties</h2>

### visible characters
If set true, the characters (letters) show up with the speed determined trough the speed property

### Character Speed
Determines how fast the characters (letters) will show up. The smaller the number the faster the text will be.

### Play Sound
If set true, the sound will play after every character that showed up

### Use Input Trigger
If set true, after the end of every dialog, the plugin waits for the input_trigger

### Text
An Array. Can be used in the editor but is not recommended, it works better with code: show_text(["Hi", "how", "are", "you?"])

### Input Trigger
The action which is used to confirm the next dialog (must be picked from the InputMap)

### Text Margin 
Is used to determine the vertical position of the textbox (textbox = the text)

### Textbox Size
The size of the text (not the font size, but the size of the whole text)

### Sound
Is only played when use_visible_characters and play_sound is true; Plays after after every character

### Font
The font of the text

### Use Character Frame
If set true, there will be a frame where you can set character expressions on the right side of the dialogbox

### Frame Textures
Here you can set the textures of the character frame, more about that in the page: Character Expressions