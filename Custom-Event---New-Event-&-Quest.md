## **Database**
This part will show how to do both a new Event in the database and then the new quests so this will apply to everyone

To create a new Event go into the Area section of the Database and create a new row
* ID - The ID of your event
* Type - The location ingame. Blue(Main)/Orange(Event) Button
* Category - ?
* World_ID - ?
* Name - Event Name
* Prev_area_id: The previous area, only really used in Story
* All_clear_bonus_stones - ?, only really used in Story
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





## **NEW EVENT + NEW QUESTS**
In this section I will be showing you how to create a new Event with new Quests.
To start, download a copy of the C++ File and get a copy of the latest Database

## **EXISTING EVENT + NEW QUEST**
In this section I will be showing you how to create Quests in a existing event.
To start, download a copy of the C++ File and get a copy of the latest Database