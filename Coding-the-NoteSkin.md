# _Note_
Read this Tutorial **CAREFULLY** also download VSCode or other Programing Languages to make coding easier, also also if you don't how the functions or commands go here [Psych Wiki](https://github.com/ShadowMario/FNF-PsychEngine/wiki/Lua-Script-API). And organized your code also also also **CHECK YOUR SPELLING WHEN CODING** it will not work, with that read the Tutorial.

# Video
https://youtu.be/YV61CsTjFd4?t=194

# NoteSkin 
Now open go to `NoteSkin Selector.lua` and open it. Scroll down to `NoteAssets` and `NoteAssetsDAD` and add you're NoteSkin name 

<img width="922" alt="Screen Shot 2022-07-11 at 8 20 14 PM" src="https://user-images.githubusercontent.com/101881784/178262882-aa3889cb-80a7-430f-816a-dad9190c3c00.png">

Example: `ns..'Example_Assets'`

***

Scroll up until you see `NoteText` and `NoteTextDAD` and add the name you want

<img width="673" alt="Screen Shot 2022-07-11 at 8 06 32 PM" src="https://user-images.githubusercontent.com/101881784/178260469-6279b5ff-dee7-4a43-8ef6-8d2cc157242e.png">

Example: `sn..'Example'`

***

Go to `function onReset()` and you will see on top of it `Nor` short for `Normal`. Count the NoteSkin in `NoteAssets` and `1+` it

<img width="177" alt="Screen Shot 2022-07-11 at 8 11 37 PM" src="https://user-images.githubusercontent.com/101881784/178261370-9b458cc6-44e8-4dc8-a6d3-685a885bcd99.png">

Example:

```lua
local Nor = 5 -- Number of NoteSkin in Normal [Wrong]
local Nor = 6 -- +1 it (Right)
```
***

# PixelSkin
It's the same as before, go to `PixelAssets` and `PixelAssetsDAD` add you're NoteSkin name 

<img width="893" alt="Screen Shot 2022-07-11 at 8 19 09 PM" src="https://user-images.githubusercontent.com/101881784/178262585-1a123216-7f5a-41c3-bf86-ca35179d483e.png">

Example: `ns..'ExamplePixel_Assets'`

***

Go to `PixelText` and `PixelTextDAD` and add the name you want

<img width="694" alt="Screen Shot 2022-07-11 at 8 22 01 PM" src="https://user-images.githubusercontent.com/101881784/178263197-2f0cfb06-b3b9-472b-9d33-f697c2494ef9.png">

Example: `sn..'Example but Pixel'`

***

Lastly go to `function onReset()` on `Pix` short for `Pixel`. Count the NoteSkin in `PixelAssets` and `1+` it

Example:

```lua
local Pix = 5 -- Number of NoteSkin in Pixel [Wrong]
local Pix = 6 -- +1 it (Right)
```

