To get started download the tempalte:
https://cdn.discordapp.com/attachments/262408776638791680/710876392719515698/NewEvent.cpp

I will be copying a current quest
Since this is a new Event with a new Quest you will need to add three new entries to the table.

To Start make a new Entry in the Areas table in the database
Most of the stuff doesn't matter and you can just copy the one made by boss rush and edit it (701)
![](https://cdn.discordapp.com/attachments/262408776638791680/710877828228317214/unknown.png)
![](https://cdn.discordapp.com/attachments/262408776638791680/710877979429044274/unknown.png)

Next you make the Quest in the Quests Table
![](https://cdn.discordapp.com/attachments/262408776638791680/710878410444111923/unknown.png)

Next you make a new Entry in the Sugoroku_Maps table in the database, for now we will just copy Boss Rush but we will go into more detail later on.
![](https://cdn.discordapp.com/attachments/262408776638791680/710879255453761626/unknown.png)

Now you have the Database done open the C++ Project you downloaded Earlier and put it in your src file, delete the main and rename your file main and then open it.

For the images I normally host them on Github and enter the raw image URL so I can change it whenever and not have to rebuild the patch
![](https://cdn.discordapp.com/attachments/262408776638791680/710881222590726174/unknown.png)
For an example on what is what these are the images
![](https://cdn.discordapp.com/attachments/262408776638791680/710880712802304060/unknown.png)

In this example these are my images and so I'll put it like this
![](https://cdn.discordapp.com/attachments/262408776638791680/710882429765681343/unknown.png)
![](https://cdn.discordapp.com/attachments/262408776638791680/710882560544342026/unknown.png)

In the "id", put the ID you make for Areas
![](https://cdn.discordapp.com/attachments/262408776638791680/710882687942000650/unknown.png)

In the Quests ID put the ID you put in Quests, for name & description put whatever you want
![](https://cdn.discordapp.com/attachments/262408776638791680/710883024119529472/unknown.png)

Now that is done, for now we will stick with the trident friend built in. (The trident friend will copy your orginal leader while loose loading, so if you use trident it won't copy the leader but the orginal card it went over, this will be fixed when you build the patch and give the patch a higher priority)

Now go to EventInfo, either use the ones I host here (some have edited info you will need to take out) or get them yourself by downloading this and loose loading it. Run the event you want and it will be in Quests
https://discordapp.com/channels/486759973217370112/579777403233107980/694510032728883230

For me I'll copy my AGL 13 I have here.
Copy after "Sign": to after "User" and paste it in to this json_body
![](https://cdn.discordapp.com/attachments/262408776638791680/710884096896925776/unknown.png)

Make Sure the top and bottom look like this, clear out both "friend_character": {} and "user": {}
![](https://cdn.discordapp.com/attachments/262408776638791680/710884334101463140/unknown.png)
![](https://cdn.discordapp.com/attachments/262408776638791680/710884471301341234/unknown.png)

Make sure to change the numbers here to your quest ID
![](https://cdn.discordapp.com/attachments/262408776638791680/710884798993793214/unknown.png)

Now run win-debug-build.bat - this will take a while for the first time but it willbe quick after that


After that has build Loose load the database you made & the .so you find in the Build folder
![](https://cdn.discordapp.com/attachments/262408776638791680/710886407216037988/unknown.png)

When you launch, make sure Trident or Trident Friend is on. Nothing else.
![](https://cdn.discordapp.com/attachments/262408776638791680/710888019657490443/Screenshot_20200515-171125_UD_.png)
![](https://cdn.discordapp.com/attachments/262408776638791680/710888018684280873/Screenshot_20200515-171157_UD_.png)
![](https://cdn.discordapp.com/attachments/262408776638791680/710888017966923776/Screenshot_20200515-171203_UD_.png)
![](https://cdn.discordapp.com/attachments/262408776638791680/710888016910090310/Screenshot_20200515-171210_UD_.png)
![](https://cdn.discordapp.com/attachments/262408776638791680/710888015945531422/Screenshot_20200515-171216_UD_.png)
![](https://cdn.discordapp.com/attachments/262408776638791680/710888015123316856/Screenshot_20200515-171234_UD_.png)
![](https://cdn.discordapp.com/attachments/262408776638791680/710888014225604669/Screenshot_20200515-171258_UD_.png)

Here is the C++ file of what I've just done, I think it would still crash but that's because I haven't removed the 
"drop": {} from the event info
https://cdn.discordapp.com/attachments/262408776638791680/710888303439642654/main.cpp