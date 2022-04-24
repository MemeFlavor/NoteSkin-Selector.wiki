# Note
Read this Tutorial **CAREFULLY** also download VSCode or other Programing Languages to make coding easier, also if you don't how the functions or commands go here [Psych Wiki](https://github.com/ShadowMario/FNF-PsychEngine/wiki/Lua-Script-API). And organized your code also **CHECK YOUR SPELLING WHEN CODING** it will not works with that read the Tutorial.

# The Tutorial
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

<img width="1040" alt="Screen Shot 2022-04-24 at 6 00 01 PM" src="https://user-images.githubusercontent.com/101881784/164971114-6b68231f-b4cb-412e-ae55-3e3dbfed5981.png">

Now go to the **Visibility Section** and copy this code. Very simple code and makes this invisible the HD Notes Preview.
```
    setProperty('preview4.visible', false)
```
```
    setProperty('previewDAD4.visible', false)
```
<img width="1039" alt="Screen Shot 2022-04-24 at 6 04 27 PM" src="https://user-images.githubusercontent.com/101881784/164971263-b3877862-23ba-44ae-88eb-e8fc6f197c85.png">

If you done that go **Pixel Note Section** on the `if getPropertyFromClass('flixel.FlxG', 'keys.justPressed.P') then` and the `elseif getPropertyFromClass('flixel.FlxG', 'keys.justPressed.K') and Answer == semifalse then` also the `if Answer == true then` copy it again to make invisible on Pixel Mode 

<img width="1040" alt="Screen Shot 2022-04-24 at 6 11 07 PM" src="https://user-images.githubusercontent.com/101881784/164971534-dd66227c-62e2-4068-bbb5-83d1fd3f382d.png">

<img width="1040" alt="Screen Shot 2022-04-24 at 6 12 13 PM" src="https://user-images.githubusercontent.com/101881784/164971576-a3a2e950-5b4a-4d70-81e8-a0dde8dbabd6.png">

<img width="1040" alt="Screen Shot 2022-04-24 at 6 14 47 PM" src="https://user-images.githubusercontent.com/101881784/164971663-2beb6f23-f671-425d-99e6-4c4961dc6080.png">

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

<img width="1040" alt="Screen Shot 2022-04-24 at 5 47 11 PM" src="https://user-images.githubusercontent.com/101881784/164970554-de0a172d-675e-4a96-b6e7-00f52ab142c9.png">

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
<img width="1040" alt="Screen Shot 2022-04-24 at 5 50 48 PM" src="https://user-images.githubusercontent.com/101881784/164970719-ae550418-94ec-4e51-933f-994e09e649b9.png">

# Preview Table

# PixelSkin
Coming soon