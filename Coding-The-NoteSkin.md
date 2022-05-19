# _Note_
Read this Tutorial **CAREFULLY** also download VSCode or other Programing Languages to make coding easier, also also if you don't how the functions or commands go here [Psych Wiki](https://github.com/ShadowMario/FNF-PsychEngine/wiki/Lua-Script-API). And organized your code also also also **CHECK YOUR SPELLING WHEN CODING** it will not works with that read the Tutorial.

# 8.0 NoteSkin 
Scroll down until you see a table that says NoteName and NoteNameDAD now add `'preview4'` and `'previewDAD4'`.

<img width="658" alt="Screen Shot 2022-05-06 at 11 47 38 PM" src="https://user-images.githubusercontent.com/101881784/167167589-1a1e697c-e4c3-4bd3-815e-0b59f2af02ea.png">

also if you're adding a note make sure a number is higher after that number. Scroll down again slowly until you see the NoteText and NoteTextDAD. Type the NoteName and copy this `sn..'` Example: `sn..'NoteName'`

<img width="515" alt="Screen Shot 2022-05-19 at 5 43 42 PM" src="https://user-images.githubusercontent.com/101881784/169264522-28eca4ee-b02e-4f9d-8915-00054bc9f8ee.png">

Now go to `function onReset` a look the `n` string and replace a high number. Again if you'r adding a NoteSkin make sure it should be higher by counting the preview in the table and add +1 of the number. 

<img width="162" alt="Screen Shot 2022-05-07 at 12 04 13 AM" src="https://user-images.githubusercontent.com/101881784/167170268-48d532fc-77a1-4fa4-b33d-5c79bf549109.png">

This is the last part, go to the NoteAssets and NoteAssetsDAD and add the name of the NoteSkin. And the SplashAssets and SplashAssetsDAD just add `'noteSplashes'` since we don't have NoteSplashes (and also i haven't done the code of the NoteSplashes)

<img width="714" alt="Screen Shot 2022-05-19 at 5 44 06 PM" src="https://user-images.githubusercontent.com/101881784/169264880-8ec3fc9d-777b-4428-a1b9-ef587166309e.png">

# 8.0 PixelSkin
Its basically the same as before just go to the Pixel tables and add this

<img width="715" alt="Screen Shot 2022-05-19 at 5 48 38 PM" src="https://user-images.githubusercontent.com/101881784/169265277-12b59f53-86a4-4461-a0e6-17c80b3a5438.png">

As I said before if you're adding a note make sure a number is higher after that number. Now go to the PixelText tables and add the name of it.

<img width="444" alt="Screen Shot 2022-05-19 at 5 49 34 PM" src="https://user-images.githubusercontent.com/101881784/169265451-db88e3c2-6d70-43a9-be2e-25dc367f609f.png">

Go to `function onReset` and do the same thing as said before.

<img width="162" alt="Screen Shot 2022-05-07 at 10 27 07 PM" src="https://user-images.githubusercontent.com/101881784/167258935-b29d7eca-2ab2-40a4-9f4f-34713a808a1b.png">

Lastly get the Pixel NoteSkin name. Once again we don't have a custom NoteSplash so we set it to default. 

<img width="643" alt="Screen Shot 2022-05-19 at 5 51 05 PM" src="https://user-images.githubusercontent.com/101881784/169265753-a1e8123b-b36d-4d8e-b4e8-903e7293aab1.png">

# 7.5 NoteSkin
## Creating the NoteSkins code
Scroll down until you see the **Note Preview Section** now copy this code it will create the image

-- BF Section --
```
    makeLuaSprite('preview4', 'noteseen/HD notes', PreX, PreY)
    setObjectCamera('preview4', 'camHUD')
    scaleObject('preview4', 0.5, 0.5)
    addLuaSprite('preview4', true)
```
-- DAD Section --
```
    makeLuaSprite('previewDAD4', 'noteseen/HD notes', PreX, PreDADY)
    setObjectCamera('previewDAD4', 'camHUD')
    scaleObject('previewDAD4', 0.5, 0.5)
    addLuaSprite('previewDAD4', true)
```
Also I I've mentioned on the (Note) Please organized your code so you wont be confused I i've to warn you two time for this also it should look like this

***

<img width="1040" alt="Screen Shot 2022-04-24 at 6 00 01 PM" src="https://user-images.githubusercontent.com/101881784/164971114-6b68231f-b4cb-412e-ae55-3e3dbfed5981.png">

***

Now go to the **Visibility Section** and copy this code. Very simple code and makes this invisible the HD Notes Preview.
```
    setProperty('preview4.visible', false)
```
```
    setProperty('previewDAD4.visible', false)
```
***

<img width="1039" alt="Screen Shot 2022-04-24 at 6 04 27 PM" src="https://user-images.githubusercontent.com/101881784/164971263-b3877862-23ba-44ae-88eb-e8fc6f197c85.png">

***

If you done that go **Pixel Note Section** on the `if getPropertyFromClass('flixel.FlxG', 'keys.justPressed.P') then` and the `elseif getPropertyFromClass('flixel.FlxG', 'keys.justPressed.K') and Answer == semifalse then` also the `if Answer == true then` copy it again to make invisible on Pixel Mode 

***

<img width="1040" alt="Screen Shot 2022-04-24 at 6 11 07 PM" src="https://user-images.githubusercontent.com/101881784/164971534-dd66227c-62e2-4068-bbb5-83d1fd3f382d.png">

<img width="1040" alt="Screen Shot 2022-04-24 at 6 12 13 PM" src="https://user-images.githubusercontent.com/101881784/164971576-a3a2e950-5b4a-4d70-81e8-a0dde8dbabd6.png">

<img width="1040" alt="Screen Shot 2022-04-24 at 6 14 47 PM" src="https://user-images.githubusercontent.com/101881784/164971663-2beb6f23-f671-425d-99e6-4c4961dc6080.png">

***

## Adding the NoteSkins Strums And Texture
Open the NoteSkin Selector.lua file now don't do anything stupid or it might break the code just follow this. Go to **Note Skins Section** and copy both of this code. Before you copy the code there different section of the code now if you see `if getPropertyFromGroup('notes', i, 'mustPress') then` place the BF section there and if you see `elseif not getPropertyFromGroup('notes', i, 'mustPress') then` place the DAD section there. 

Why? because the `if getPropertyFromGroup('notes', i, 'mustPress') then` code only works at BF Notes because you are hitting it and the `elseif not getPropertyFromGroup('notes', i, 'mustPress') then` only works in DAD section

-- BF Section --
```
                if NoteskinBF == 4 then
                    setPropertyFromGroup('notes', i, 'texture', 'noteskin/HDNOTE_assets');   
                    setPropertyFromGroup('notes', i, 'noteSplashTexture', 'noteSplashes');
                end 
```
-- DAD section --
```
                if NoteskinDAD == 4 then
                    setPropertyFromGroup('notes', i, 'texture', 'noteskin/HDNOTE_assets');   
                    setPropertyFromGroup('notes', i, 'noteSplashTexture', 'noteSplashes');
                end  
```

If you done this the code should look like this 

***

<img width="1040" alt="Screen Shot 2022-04-24 at 5 47 11 PM" src="https://user-images.githubusercontent.com/101881784/164970554-de0a172d-675e-4a96-b6e7-00f52ab142c9.png">

***

Now go to **Note Strums Section** and copy this again 
```
            if NoteskinBF == 4 then
                setPropertyFromGroup('playerStrums', i, 'texture', 'noteskin/HDNOTE_assets');   
            end
```
```
            if NoteskinDAD == 4 then
                setPropertyFromGroup('opponentStrums', i, 'texture', 'noteskin/HDNOTE_assets');   
            end
```

***

<img width="1040" alt="Screen Shot 2022-04-24 at 5 50 48 PM" src="https://user-images.githubusercontent.com/101881784/164970719-ae550418-94ec-4e51-933f-994e09e649b9.png">

***

## Preview Table

Now go to the bottom section until you see the `Previews` now look at the funny numbers before editing it copy this. The line of this code `setProperty('preview4.visible', false)` and copy it on the **BF Section** not the **DAD Section** if it's `setProperty('previewDAD4.visible', false)` you can put it. Also put it above the `setTextString('Note', "NoteSkin: Normal")`. Now if you put it in, change the numbers if i dunno how to explain here how it look like.

-- BF Section --
```
    [4] = function()
        setTextString('Note', "NoteSkin: HD")

        setProperty('preview0.visible', false)
        setProperty('preview1.visible', false)
        setProperty('preview2.visible', false)
        setProperty('preview3.visible', false)
        setProperty('preview4.visible', true)
    end, 
```
-- DAD Section --
```
    [9] = function()
        setTextString('NoteDAD', "NoteSkin: HD")

        setProperty('previewDAD0.visible', false)
        setProperty('previewDAD1.visible', false)
        setProperty('previewDAD2.visible', false)
        setProperty('previewDAD3.visible', false)
        setProperty('previewDAD4.visible', true)
    end, 
```

***

<img width="1040" alt="Screen Shot 2022-04-24 at 6 58 12 PM" src="https://user-images.githubusercontent.com/101881784/164973166-a80a8ea4-a248-4c8e-bea9-a755253801a7.png">

<img width="1040" alt="Screen Shot 2022-04-24 at 6 59 14 PM" src="https://user-images.githubusercontent.com/101881784/164973216-bfa0a6ba-70b1-4e69-bbb8-d11de3018e15.png">

***

## Coding the Selection
I hope you understand that section above it anyways scroll up until you see `if Activate == true and Answer == false then` now copy this. Before you copying the code remove `end` and also above the code replace `NoteskinBF = 0;` or `NoteskinDAD = 0;` with **4** also the Preview you edited replace the numbers on the **BF Section** to 1-5 and the **DAD Section** with 6-10 and it should look like this

-- BF Section --
```
        elseif NoteskinBF == 4 and getPropertyFromClass('flixel.FlxG', 'keys.justPressed.T') then  
            NoteskinBF = 0;
            Previews[5]()

            playSound('scrollMenu', 0.5, false)
        end   
```
-- DAD Section --
```
        elseif NoteskinDAD == 4 and getPropertyFromClass('flixel.FlxG', 'keys.justPressed.F') then  
            NoteskinDAD = 0;
            Previews[10]()

            playSound('scrollMenu', 0.5, false)
        end
```

***

<img width="1040" alt="Screen Shot 2022-04-24 at 7 09 53 PM" src="https://user-images.githubusercontent.com/101881784/164973588-0579fbd0-00ae-4542-8121-fa251e3fd12f.png">

<img width="1039" alt="Screen Shot 2022-04-24 at 7 10 24 PM" src="https://user-images.githubusercontent.com/101881784/164973603-c3097de5-1d85-4408-8eba-f356b5e4cadd.png">

***

Also go to below the **BF Section** and **DAD Section** and add both of this 

`or NoteskinBF == 4 ` and `or NoteskinDAD == 4 ` since were not adding a custom NoteSplashes we add the normal Splashes

***

<img width="512" alt="Screen Shot 2022-04-24 at 7 16 04 PM" src="https://user-images.githubusercontent.com/101881784/164973793-a987832a-7d24-412f-a522-5f1fb2809886.png">

<img width="471" alt="Screen Shot 2022-04-24 at 7 16 13 PM" src="https://user-images.githubusercontent.com/101881784/164973795-2dae5924-6442-4866-ba75-b1de8e719c45.png">

***


## Precaching and Removing 
Now the last part, lets do precaching first scroll up until you see **Precaching Section** and copy this, for performance
```
    precacheImage('noteskin/HDNOTE_assets')
```
```
    precacheImage('noteseen/HD notes')
```

***

<img width="342" alt="Screen Shot 2022-04-24 at 7 19 10 PM" src="https://user-images.githubusercontent.com/101881784/164973899-60e1d655-f24c-4e9f-b2c6-4c194414595f.png">

***

Now then scroll down until you see `if curBeat == 4 then` copy this
```
        removeLuaSprite('preview4', true);
```
```
        removeLuaSprite('preview4DAD', true);
```

<img width="338" alt="Screen Shot 2022-04-24 at 7 21 46 PM" src="https://user-images.githubusercontent.com/101881784/164973991-76bd0df0-941a-4704-8a29-d9a36f9f7011.png">

## Final Result
Now you've finish this tutorial the final product will look like this

***

<img width="1440" alt="Screen Shot 2022-04-24 at 7 23 17 PM" src="https://user-images.githubusercontent.com/101881784/164974071-c40a3577-67ee-4372-ad28-d4ceb9a70bb1.png">

<img width="1440" alt="Screen Shot 2022-04-24 at 7 24 10 PM" src="https://user-images.githubusercontent.com/101881784/164974074-1313e380-284c-4152-91ea-27b68b5705a7.png">

***

Also here's the script of the tutorial, if you got something wrong or whatever :trollface:

[NoteSkin Selector (Note)](https://github.com/Meme1079/NoteSkin-Selector/files/8552693/NoteSkin.Selector.Note.lua.zip)

# PixelSkin
Coming soon