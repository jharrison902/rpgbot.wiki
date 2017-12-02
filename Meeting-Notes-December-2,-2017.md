Meeting notes:

Data Structures:

Game
* |-id:str
* |-Title: String
* |-Author: Channel.User
* |-Description: String
* |-Players: List[Player.id:str]
* |-Characters: List[Character.id:str]
* |-Sessions: List[Sessions:Session]
  * |-id:str
  * |-ChatLogs: List[str]
  * |-Notes: List[str]
  * |-Attendance: List[Player.id:str]

Player
* |-id:str
* |-DiscordID:str
* |-DiscordName:str
* |-Character: List[Character.id:str]

Character
* |-id:str
* |-Name:str
* |-Description:str
* |-Features: Dict

TODO's:
Base class to support above datastructures
Repository base class to support above entities
Create services for repository?

Configuration File System:
Folder called /conf/
Load any configuration files in folder.
File extension .conf

Known configuration values:
token: str
tag: str
description: str
contact email: str

