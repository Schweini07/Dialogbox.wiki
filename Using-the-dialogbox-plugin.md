# Using the dialogbox plugin
You have two ways for to show a dialogbox with text:
* Writing Text in the editor
* Using Code

We'll first look into option 1.

## Writing Text in the Editor

> Note: In version 0.1 this option does not work!

First look into the inspector and search the Text property:

![](https://i.imgur.com/KGjkdZ5.png)

Now click on it and a tab shows up were you can set the size of the array. I set it to 2:
![](https://i.imgur.com/PFkL02r.png)

Now click on the Pencil next to the each of the tabs with the [null] text and click on String. Now can write text.

![](https://i.imgur.com/77LNu9I.png)

Do the same with the other tabs and run the scene... perfection!

## Using Code
If you want to use code, simply write `$[path_to_dialogbox].show_text(["Hi", "Surprisingly, this is text!"])`.
`[path_to_dialogbox]` is here of course, the path to your Dialogbox.
Run the scene and voilà! It works.

Example:

![](https://i.imgur.com/4tTcLYN.png)