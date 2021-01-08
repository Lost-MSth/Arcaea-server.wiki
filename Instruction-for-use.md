# Server
## Run
1. Put the folder anywhere in the computer and open **setting.ini**. Set HOST to the local IP address and PORT to the port previously set in the redirection section of Charles (80 or 81 or 8080 is recommended). Be careful of port conflicts.
2. Open Charles and configure it correctly.
3. Click **run.bat** to run. Please do not click on the interface, in order to avoid the server stuck because of entering the selected state. (Press Enter to cancel the selection)  

It is no need to care about other information in the CMD window. If there is **Running on ...... (Press CTRL+C to quit)**, the server runs successfully.

## Initialize database
In the **database** folder, you can find a py file, which is the database initialization program. If you need to delete all user data, you can delete **arcaea_database.db** and then run **database_initialize.py**.

## About song database
The **arcsong.db** in **database** folder is the song database, and you can change it via a sqlite operating software like **sqlite3**. You also can use other softwares which have GUI.  
The **sqlite3.exe** is in the **tools** folder.

### How to do it via sqlite3
1. Make the exe file in the **database** folder, and run it.  
2. Use `.open arcsong.db` to open the database at first.
3. Use `insert into songs(sid,name_en,rating_pst,rating_prs,rating_ftr,rating_byn) values('goodtek','GOODTEK (Arcaea Edit)',40,65,93,98);` to add the song which is not in the database. (GOODTEK is already in the database, you know.)

> **sid** means the unique name to show what the song is. (Use '' or "" to show it is a text value.)  
>  
> **rating_(pst/prs/ftr/byn)** means the define number(chart const) of the song. (pst=past prs=present ftr=future byn=beyond)  
> The value is ten times of the chart const. (For example, 98 means it is 9.8 and if the song doesn't have a beyond chart, the value should be -1.)
>  
> **name_en** is not important and you can fill it at random, but you must fill it or there will be an error. (Use '' or "" to show it is a text value.)
> 
> Only the define number(chart const) and sid of the song is neccessary. You don't need to add other information. (The song database is from another github repository, so it has many things the server doesn't care.)

4. If you want to do other things with the datebase, you can refer to any websites or books which teach you sql language.  
Here is some useful command.  
Delete one: `delete from songs where sid='goodtek';`  
Change one: `update songs set rating_byn=100 where sid='goodtek';`  
Find one: `select * from songs where sid='goodtek';`  
Find all (It's better not to use it.): `select * from songs;`  

> You may need to remember what you add to the database, because if there is an update of the song database, you need to add it again.
> In v1.2 and later version, you can use the administration webpage to update and change it.


## About world mode
Since v1.3, world mode will be available. Here is the way to customize maps.  
The map data is in **database/map**, saving in **json** format. You can modify them with a text editor, but pay attention to the format.
### Map parameters
Here we introduce the function of each parameter in the JSON file.
#### map_id
Map name, should be unique, and it is recommended to use a combination of lowercase letters and underscores.

#### is_beyond
Is it a beyond map?

#### beyond_health
The total percentage of a beyond map

#### character_affinity
Only for the beyond map, it means character fit with affinity_multiplier. Here should be the list of character IDs.

#### affinity_multiplier
Only for the beyond map, it means the degree of character fit with character_affinity. Here should be a list of progress multiples of corresponding characters.

#### chapter
The chapter. 0 is the event chapter, 1 is the first chapter, and so on. In particular, 1001 is beyond challenge chapter.

#### available_from
The starting time of the available map, which is the UNIX timestamp.

#### available_to
The end time of the available map, which is the UNIX timestamp.

#### is_repeatable
Is the map allowed to crawling repeatedly?

#### require_id
The premise of entering a map.

#### require_type
The type of the premise of entering a map.

#### require_value
The number of the premise of entering a map.

#### is_legacy
Is it a legacy map?

#### stamina_cost
Stamina you spend each time. It doesn't really work.

#### coordinate
Location coordinates in the chapter.

#### step_count
Total steps.

#### custom_bg
Background picture.

#### curr_position
The current step position. Set it to 0. It doesn't really work.

#### curr_capture
The current step progress. Set it to 0. It doesn't really work.

#### is_locked
Is the map unlocked? Set it to false. It doesn't really work.

#### steps
Information of all steps. This is the most important part.

##### position
Step position, starting from 0, must be continuous.

##### capture
Progress required to crawl a step.

##### items
The step rewards, including **fragment**, **world_song**, **core**. Only fragments are useful for the local server.

##### step_type
The step type, including **plusstamina**, **randomsong**, **speedlimit**.

##### plus_stamina_value
When there is plusstamina in step_type, this represents the number of increased stamina. It doesn't really work.

##### speed_limit_value
When there is speedlimit in step_type, this represents the maximum allowable speed, which is 10 times of the actual value.

##### restrict_type
The restrict type of the step, including **song_id**, **pack_id**. The randomsong needs pack_id.

##### restrict_id
The restricts. It should be the song ID or song pack ID. The whole song package is **base**.

##### restrict_ids
The restricts. It should be some song IDs or song pack IDs, which is a list of strings.

## About song download
Since v1.4, you can download songs.  
For those songs that need to be downloaded, you can provide files from the local server. Of course, you can add fanmade charts and other songs.  
Put the required files into the folder named song SID, and then put it into the **database/songs** folder. There is a reference file in the folder, which is a short chart of the past difficulty of the song dement.  
Arcaea will only download the files which are missing.

### Chart file
It must be <b>*.aff</b>. The number in the front represents difficulty. 0 to 3 represent past to beyond.

### Song file
It much be **base.ogg**. Remember to convert your file format.

# Cilent
## Run
1. Make sure that the server starts first and that all configurations are correct. It may be due to the program design of the Arcaea. If the connection is not correct, the Arcaea will automatically switch the connection mode, ignoring the proxy and connect to the official API. (Restart Arcaea to solve it)
2. When the mobile phone and the server are in the same local area network, configure the mobile agent correctly, open the Arcaea, and the offline interface will appear for the first time. At this time, it is OK to register the account. (Enter email at will, which will not be recorded.)  

If the connection is successful, some information should appear in the CMD window of server.

## Data synchronization
- The server supports data synchronization and does not check the data. It is fully allowed to download data from the official server and upload it to the local server.
- The background website allows cloud saves to be covered to best_score table. Note that the upload will directly cover the best score sheet and there is no recent30 data, so the updated PTT will be inaccurate.
- Data download is also supported, but please do not synchronize the data to the official server. In case of banning your account, we are not responsible.

# Webpage
V1.2 version adds a management web page, you can carry out some auxiliary operations. The web address is http:// IP : PORT /web (For example, the server port is 80 and the IP address is 192.168.1.2, so the webpage is http://192.168.1.2:80/web.）
## Login
The default account is admin and the password is admin.

## Abort game part
### Single player score
Enter Username or Usercode to find all the best scores of the player.

### Single player ptt
Enter Username or Usercode to find the player information, including best30 and recent30 data.

### All players
Here you can directly see the basic information of all players.

### All songs
Here you can directly see the SIDs and English names of all songs, as well as the chart const for each difficulty.

### All characters
Here you can see the ID, name, skills, and values of all the characters directly.

### All items
Here you can see the ID, type, availability, price, original price and discount period of all purchase items.

### All presents
Here you can directly see the ID, expiration time, description and items of all presents.

### All redeem codes
Here you can directly see redeem codes, type, items and users who use the redeem code.

### Single song chart tops
After entering the partial SID of the song and selecting the difficulty, you can query the leaderboard indistinctly. (For example, the SID of BADTEK is badtek, and if you enter bad, you can find it.)

## Abort system part
### Update databases
Here you can synchronize the old version of the database to the new version of the database and refresh the list of characters owned by players.  
Uploadable files: arcaea_database.db & arcsong.db  
Data that does not exist in the new database will be added and the existing duplicate data will also be changed.  
Updated tables include best_score, friend, recent30, user, user_world, user_item, user_save, login, present, user_present, item, redeem, user_redeem.
> If you register first, recent30 will add a new user. Now if you update the database, recent30 of this user will not be synchronized.

### Change user password
Here you can modify the user's password. Note that the password length is 8 to 20 digits, and there is no background check. If you enter a password that cannot be entered by the client, you may not be able to log in.

### Ban the user
Here you can ban specific users, or delete all the scores of a user, including best_score and recent30, as well as recentdata, but not cloud saves.  
Changing the user's password can unseal the user.

### Update user saves
Here you can synchronize the game cloud saves to best_score table. Please remember that it is an overlay action, so scores will not be compared.

### Change the songs
Here you can add or delete the song which you give a specified SID to the database. The chart const is a floating point number, such as 9.8. If there is no certain chart of some difficulty, please fill in -1 instead.

### Change the characters
Here you can modify the character skills and values to the database, and update the characters owned by users.

### Change the items
Here, you can modify the purchase items to the database. For a single song, the discount is invalid; for a song pack, the availability is invalid.

### Change user information
Here you can change user's memories.

### Change user purchase information
Here you can modify the whole purchase information of users.

### Change the presents
Here you can add or delete the present.  
The ID is the unique identification of the present; the description is the information displayed in the login interface, which should not be too long; the expiration time will limit the distribution of the present, and the expired reward will not be distributed; the items is the content of the present, including memories or fragments and some other things. Here, only memories and fragments are allowed to be added, and other contents will not be processed. In addition, it should be noted that although you can fill in more than one item, the client only displays the first item. For the reward added by background, that is, the priority of memories is higher than that of fragments.

### Deliver the presents
Here you can deliver a present to the player individually or in batches. The present can be received only once when the players log in.

### Change the redeem codes
Redeem codes can be added or deleted here. There are two types of redeem codes, which can only be used once or each user can use once.  
When the redeem codes are randomly generated, the length is fixed at 10 bits, and the specified generation length is 10-20 bits.  
The amount of random generation should not be too many, otherwise the background query interface is likely to get stuck.