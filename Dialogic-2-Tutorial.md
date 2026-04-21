Dialogic 2 is a plugin that works via a seperate tab in the godot editor
<img width="530" height="64" alt="image" src="https://github.com/user-attachments/assets/3a648073-800e-446d-9343-54fdebce57ea" />

When you have clicked on this the Plugin should open up a new tab for you
<img width="1908" height="1011" alt="image" src="https://github.com/user-attachments/assets/2baf251f-b443-4287-9b9c-42796550ecaf" />

Here you can change different parts of the dialogue, the most important ones for you should be "Timeline", "Variables" and "Settings". You can see them at the top of the tab.
When writing dialogue the place where you start is the Timeline tab. Here you can make and edit timelines, timelines are saved in the timelines folder, there you can find an example timeline that shows a basic timeline structure. It is important that when you make a new timeline, you save it there with the naming convention "name_timeline". When you want to use if statements in your timelines you can add variables in the variables tab. If you make a variable that is dependent on gameplay please notify the engineering team, so that they can implement the variable into the game. Timelines are default wise English when making translations you go to the settings tab and click on "translations"
<img width="1191" height="519" alt="image" src="https://github.com/user-attachments/assets/815e789d-1693-40c7-81d0-e7db2322de80" />
Before and after editing the translations, you have to click on "Update CSV Files" and "Collect Translations". This is very important for it to work!!!
<img width="1191" height="519" alt="image" src="https://github.com/user-attachments/assets/c23a8e2f-6c46-4ba1-925e-3abf2edadb42" />
When you have clicked it the first time it will have generated a csv file for your timeline, this csv file is saved in the "timelines/translations" folder. You can edit this with any text editing software. When editing this you can see at the top of the file "keys,en" there you will add the key for your new language by seperating it from the en with a comma (e.g. "key,en,de"), it is important that you do not leave any blank spaces inbetween as they will also be registered, you need to do this for every new translation file!! After you did this you can now add a translation for every text by putting a comma after the first text, it is a good idea to always do this in quotation marks, as these make it so that a comma can be put into the text. 

This should be everything basic you need to know, if you have any more questions ask the engineering team or you can look it up on the official documentation.

Dialogic 2 Documentation:
https://docs.dialogic.pro/introduction.html