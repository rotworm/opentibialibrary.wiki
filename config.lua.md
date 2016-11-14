# config.lua
## The configuration file for Open Tibia Servers

    datadir = "data/" 
*Data directory location.*
*The server directory, usually you don't need to change it.*

    map = "data/world/test.otbm" 
*Map location.*
*The map file, change only if you need to set a new map in a server.*

    mapkind = "OTBM" 
*mapkind, options: OTBM for binary map, XML for OTX map.*
*The map style, only change it if your map its not the OTBM type (but usually is).*

    mapstore = "data/world/test-mapstore.xml" 
*Map store location (for XML only).*
*The things that you configure in the map, for example: the bed, itens that the npc sells... only change it if the map was changed as well.*

    housestore = "data/world/test-housestore.xml" 
*House store location (for XML only).*
*Houses, only change it if the map was changed as well.*

    banIdentifier = "data/bans.xml" 
*Bans storage (for XML only).*
*Directory of the banished accounts, usually you don't need to change it.*

    servername = "Bubble" 
*Server name.*
*The name of the server.*

    location = "USA" 
*Server location.*
*Server country.*
 
    ip = "auto"
*Server ip (auto or your ip).*
*The IP that the server listens on.*

    port = "7171"
*Server port.*
*The port that the server listens on (the majority of times 7171 but can be 7272.*

    url = "http://rotworm.servegame.com:8090" 
*Server url*
*The website/wiki/forum of the server.*

    ownername = "Rotworm" 
*Server owner name.*
*The name of the creators or hosters of the server.*

    owneremail = "rotworm@hotmail.com" 
*Server owner email.*
*The email of the creators or hosters of the server (not required).*

    worldtype = "pvp" 
*World type or the server style (pvp/no-pvp/pvp-enforced).*

    exhausted = 200 
*Exhausted time in ms (1000 = 1 second).*
*The time that a character will be exausted after the use of some weapon or spell (the default its a good value to keep).*

    exhaustedheal = 200 
*Exhausted time in ms for non-aggressive spells (1000 = 1 second).*

    exhaustedadd = 200 
*How many ms to add if the player is already exhausted and tries to cast a spell (1000 = 1 second).*

    pzlocked = 30*1000 
*How long does the player has to stay out of fight to get pz unlocked in ms (1000 = 1 second).*

    houserentperiod = "weekly"
*House rent period (daily/weekly/monthly).*

    motd = "Welcome to the Rotworm Server. More information access rotworm.github.io."
    motdnum = "1" 
*motd is the message box that you sometimes get before you choose characters.*
*motdnum is how many times the message will appear.*

    loginmsg = "Welcome to the new trend, we have new spells, new monsters and weapons. More information access rotworm.github.io."
*Login message.*
*The white message when you log in.*

    logintries = 0 
*How many logins attempts until ip is temporary disabled (set to 0 to disable).*
*Usually you don't need to change it, but you can if you will.*

    retrytimeout = 60*1000
*How long the retry timeout until a new login can be made (without disabling the ip).*

    logintimeout = 0
*How long the player need to wait until the ip is allowed again.*

    allowclones = 0 
*Allow clones (multiple logins of the same char), options: 0 (no), 1 (yes).*
*The famous MC permission.*

    maxplayers = "100"
*Max number of players allowed.*

    sql_type = "mysql" 
*SQL type, options: mysql, sqlite.*
*Just mess with it if you have a SQL Server.*

    sql_host = "localhost"
    sql_user = "root"
    sql_pass = ""
    sql_db = "otserv"
*MySQL part (ignore if you are using SQLite)*

    sqlite_db = "db.s3db"
*SQLite part (ignore if you are using MySQL)*

# Basic Configuration

    worldname = "Rotworm"
*World name (shows in the character list).*

    autosave = 15 
*Time to save the server (auto-save) (default = 5)*

    capsystem = "no"
*Do you want to enable cap system? (yes or no)*

    kicktime = 5 
*Anti-afk - maximum idle time to kick player (1 = 1min).*
*The amount of time a player can be away from the keyboard in minutes.*

    maxsummons = 2 
*How many summons player can have.*
*When you increase this number, you can get more lag in your server.*

    maxdepotitems = 1000 
*Maximum items in depot.*

    learnspells = "no" 
*Learn spells (yes/no)*
*Buy spells? (yes or no).*

    freepremium = "yes" 
*You want everbody to be premium? (yes or no)*

    removeammunation = "no" 
*Remove ammunation? (bolts/arrows)*
*Enable infinite ammunation (yes or no).*

    removerunecharges = "no" 
*Enable infinite runes (yes or no).*
*Remove rune charges? (sd/hmm/gfb)*

    itemhotkeys = "yes" 
*Use item hotkeys? (yes/no)*
*Use itens in the hotkeys (yes or no).*

    battlewindowplayers = "yes"
*Shoot through battle window on players? (yes or no)*

    accountmanager = "yes" 
*Use account manager? (yes/no)*
*Put no if you already have a account system in your server's website.*

    -- summon follows master everywhere
    summonsfollow = "yes" *(yes or no)*

    outfitchange = "yes" 
*Allow outfit change.*
*Its a good idea to not allow this option when you have a pvp-enforced server.*

    feetdamage = "yes"
*Damage to players with the same feet.*

    guildsystem = "ingame"
*Guild system type (SQL only)(ingame/online), online guild system requires the latest Swelia AAC.*

    # Multipliers

    expmul = 10000
*Experience multiplier (how much faster you got exp from monsters).*

    expmulpvp = 10000
*Experience multiplier for pvp-enforced (how much faster you got exp from players).*

    lootmul = 25
*Monster lootrating (how much faster you get items from monsters).*

    skillmul = 100000
*skill multiplier (another multiplier in data/vocations.xml).*

    manamul = 10000
*Manaspent multiplier (another multiplier in data/vocations.xml).*

    spawnmul = 1
*How many monsters spawn at a time in 1 spawn.*

    houseprice = 5000
*Price for each SQM when buying a house.*

    houselevel = 250
*Level to buy a house.*

    maxdeathentries = 10
*Maximum death entries per player.*

    messagebuffer = 9999999999 
*Max message buffer (default = 4), how fast you get muted.*
*How many repeated messages you can say.*

    minactioninterval = 200
*Minimum action interval (default = 200).*

    protectionlimit = 1000 
*Protection for those under this level.*
*Its a good idea to keep people under the level 8 protected.*

    criticaldamage = {"0", "0"}
*Critical damage and chance {chance, extra damage percent}.*

# Skull System Configuration

    whitetime = 15
*Time to lose a white skull (1 = 1 minute).*

    fragtime = 1*60
*Time to lose one frag (1 = 1 minute).*

    banunjust = 6 
*Ban unjust, how many frags you need to get banned (1 = 1 frag).*

    redunjust = 3
*Red skull unjust, how many frags you need to get a red skull (1 = 1 frag).*

    bantime = 24*1
* Bantime, for how long the player is banned (1 = 1 hour).*

# GM Access Rights

*There are times when its not required to change this part of the configuration here but in some commands file in your server.*

    accesshouse = 3
*Access to walk into houses and open house doors.*

    accessenter = 1
*Access to login without waiting in the queue or when server is closed.*

    accessprotect = 3
*Access to ignore damage, exhaustion, cap limit and be ignored by monsters.*

    accesstalk = 1
*Access to broadcast messages and talk in colors (#c blabla - in public channels).*

    accessremote = 3
*Access to move distant items from/to distant locations.*

    accesslook = 2
*Access to see id and position of the item you are looking at.*