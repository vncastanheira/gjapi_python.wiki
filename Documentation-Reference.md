# Main Class
`class py_gjapi.GameJoltTrophy(username, user_token, game_id, private_key)`

  The class requires four essential parameters: user name, user token, game ID and private code. Check the API documentation on Game Jolt’s website to see what those parameters they are. In this code, I used the same names on the site. If you read it, you can understand what’s going on here.
  
  Note that username and user token can be changed later, but the game id and the private key must be defined first, as they won’t change.

------
## Methods
`addAchieved(trophy_id)`
  
  Sets a winning trophy for the user. If the parameters are valid, returns True. Otherwise, it returns False.

`addScores(score, sort, table_id=None, extra_data='', guest=False, guestname='')`
  
  This method adds a score to the player or guest. score is a string value describing the score value. sort is the actual score value, a number value. But can be a string too. For table_id, check the fetchScores method. extra_data is a string value with any data you would like to store. It doesn’t appear on the site. If you want to store a score for a guest instead of the user, you: > set True to ‘guest’ parameter. > set a string value with the name of the guest on ‘guestname’

`authenticateUser()`

  Authenticate a user defined in the object variable. The purpose of this method is to check if the user’s credential (name and token) are valid. Then, you’re safe to call the other methods Return a boolean type value.

`changeUserToken(user_token)`

  Changes the user token contained on the object Used for changing, setting and/or fixing authentications

`changeUsername(username)`

  Changes the username contained on the object Used for changing, setting and/or fixing authentications

`closeSession()`

  Closes the active section. Return a boolean value: True if a session closed with sucess, False otherwise.

`fetchData(key, user_info_only=False)`

  Return the data stored. The key variable is the identification value for the particular data you want to retrieve. If you want to return data only for the user stored in the object, the last argument is set to True. Returns a dictionary containing the data.

`fetchScores(limit=10, table_id=None, user_info_only=False)`

  The limit argument is set to 10 by default, but can’t be more than 100. If you pass a higher number, the method will automatically set to the maximum size. table_id if for returning scores for a specific table. If no arguments are passed (None), it will return all the tables avaliable. If user_info_only is set to True, only scores for the player stored on the object will be returned.

`fetchTrophy(achieved=None, trophy=None)`

  The ‘trophy’ argument receives a list of one or more ID of trophies to be returned. It ignores the ‘achieved’ argument, so pass a ‘None’ value to it. where you pass the desired number between the braces, separating each trophy ID with commas. If ‘achieved’ is: > set to True, only the achieved trophies will be returned > set to False, only trophies that the user hasn’t achieved yet will be returned > set to None (no argument is passed), then all trophies will be retrieved

`fetchUserInfo()`

  Fetches the infos of a user as a dictionary type. ATTENTION: it returns a dictionary type value with the key users, containing the user being fetched. Right now it only fetches the user stored in the object, but can retrive a list of users. This is not available now, will be implemented later.

`getDataKeys()`

  Return all the keys avaliable. The return type is a dictionary object with a list of dictionaries. Each of those dictionaries contains a key with the name key and contain it’s value. Exemple: {‘keys’: [{‘key’: ‘1’}, {‘key’: ‘2’}, ...], ‘success’: ‘true’ }

`openSession()`

  Opens a game session for a particular user. Allows you to tell Game Jolt that a user is playing your game. You must ping the session (pingSession method) to keep it active and you must close it when you’re done with it. Note that you can only have one open session at a time. If you try to open a new session while one is running, the system will close out your current session before opening a new one. Return a boolean value: True if a session opened with sucess, False otherwise.

`pingSession(active=True)`

  Pings an open session to tell the system that it’s still active. If the session hasn’t been pinged within 120 seconds, the system will close the session and you will have to open another one. It’s recommended that you ping every 30 seconds or so to keep the system from cleaning up your session. You can also let the system know whether the player is in an “active” or “idle” state within your game through this call. To do this, you pass an argument to the active variable. If it is set to True, then the player state will be set to active. If False, it will be set to idle. Return a boolean value: True if a session pinged with sucess, False otherwise.

`removeData(key)`

  Remove a data with the given key. key is the data identification. Return a boolean value: True if the data was removed with sucess, False otherwise.

`scoreTable()`
  
  Returns the tables containing the high scores for the game.

`setSignatureAndgetJSONResponse(URL)`

  Generates a signature from the url and returns the same address, with the signature added to it. All singatures are generated with md5, but can be modified below. This is the only function that generates the signature, so changing the encoding to SHA1 or other format will affect all URL requests.

`storeData(key, data, user_info_only=False)`

  Set a data to be stored. The key argument is to define the identifier of the data. The data argument is the data itself, of string type. If you wish to pass the data only for this stored in the object, the last argument is set to True. Return a boolean value: True if the data was stored with sucess, False otherwise.

