## **Database**
This part will show how to do both a new Event in the database and then the new quests so this will apply to everyone

To create a new Event go into the Area section of the Database and create a new row
* ID - The ID of your event
* Type - The location ingame. Blue(Main)/Orange(Event) Button
* Category - ?
* World_ID - ?
* Name - Event Name
* Prev_area_id: The previous area, only really used in Story
* All_clear_bonus_stones - Some sort of bonus when you've cleared all the stages?
* bgm_id - I assume for custom BGM, but everything is NULL
* Area_Icon_id - ?
* Width - The Width
* Height - The Height
* Split - ?
* Layer0 - ?
* Layer1 - ?
* Layer2 - ?
* Layer3 - ?
* Event_Image_Path - Image at the top when hoving over an event
* Banner_Image_Path - Image that acts as the button of the event
* Minibanner_Image_Path - It's a mini banner image, not sure where it gets placed
* Listbutton_Image_Path - ?
* Is_Listbutton_Visible - ?
* Event_Priority - ?
* Announcement_id - ID for the announcement, I won't be using this
* Is_Quest_Num_Visible - ?
* First_Released_At - Release date
* Locked_by - locked date

This is my example of an event, I'll add in information on what you should changed
* 19980206 - Use your own ID, can be anything
* Area::EventArea
* 12
* 1
* Custom Event - Use whatever name you want
* NULL - I don't want it locked behind clearing another event
* NULL
* NULL
* 27
* 1500 - All them have the same Width so use this
* 1800 - All them have the same Height so use this
* 1
* 27
* 1
* 2
* 3
* images/event/eve_header/quest_top_banner_19980206.png - Change the ID at the end to your Event ID
* images/event/eve_banner/quest_list_banner_19980206.png - Change the ID at the end to your Event ID
* images/event/eve_banner/quest_event_banner_19980206.png - Change the ID at the end to your Event ID
* images/home/myp_banner_event_19980206.png - Change the ID at the end to your Event ID
* 1
* 801
* NULL
* 1
* NULL
* NULL

Here is where we will make the neq Quest which everyone will need to do, go to the quest 
* Id - Quest ID, Normall just the EventID + 001, 002 ETC
* Area_ID - The event id you want this quest to be in
* Name - Name of the
* Prev_Quest_Id - The previous quest, example if you finish Boss rush 1 it will unlock Boss rush 2 
* Any_Clear_Bonus_Stones - I think 0 doesn't give a stone on clear and 1 gives a Stone
* All_Clear_Bonus_Stones - Some sort of bonus when you've cleared all the stages?
* Icon_X - ?
* Icon_Y - ?
* Visit_Count_Max - Limited Vists to the Event
* Interval_Reset_Visited_Days - ?
* Can_Ignore_Difficulty_Order - If you can do the harder difficulty without doing the ones before it
* Limitation_Announcement_Master_Id - ?
* Boostable - Can you boost?
* Start_At - When does it start

This is my example of an quest, I'll add in information on what you should changed
* 19980206001 - Your ID + Which Stage, for now this is the first Stage so I added 01
* 19980206 - Your Event ID
* Custom Quest One - Your Name
* NULL
* NULL
* NULL
* 1
* 1
* NULL
* NULL
* 1
* NULL
* 0
* 2015-10-30 00:00:00

Now you need to go into Sugoroku_Maps and add a new line
* ID - The Quest ID + The Difficulty
* Quest_ID - The ID of your quest
* Difficulty - The Difficulty of your Event
* Sugoroku_Bgm_ID - ?
* Battle_Bgm_Id - ?
* Boss_Bgm_Id - ?
* Battle_Background_Id - ?
* Act - The ACT Cost of the Event
* Eventkagi_Num - ?
* User_Exp - ?
* Zeni - ?
* Start_Script_Id - ?
* Finish_Script_Id - ?
* First_Focus_Step - ?
* Dice_Id - ?
* Clear_Count_Max - ?
* Sugoroku_Map_Puzzle_Color_Id - 1
* Is_Cpu_Only - ?
* Danger_Line_Hp - ?

This is my example of an Sugoroku_Maps, I'll add in information on what you should changed
* 199802060015 The Quest ID + The Difficulty
* 19980206001 - The ID of your quest
* 5
* 33
* 6
* 8
* 39
* 0
* 0
* 0
* 0
* 0
* 0
* 22
* 2
* NULL
* 1
* 0
* 40000

## **NEW EVENT + NEW QUESTS**
In this section I will be showing you how to create a new Event with new Quests.
To start, download a copy of the C++ File and get a copy of the latest Database

## **EXISTING EVENT + NEW QUEST**
In this section I will be showing you how to create Quests in a existing event.
To start, download a copy of the C++ File and get a copy of the latest Database

## **CUSTOM FRIENDS**