*This entry contains info regarding player-related functions - stuff that display info about player's bans, last time they were online and so on. Keep in mind that some of these functions are private. Meaning that you can only get some info for your own account (or at least unless you are admin) and only after supplying your in-game login and password*

### Player-related functions:

**get_player_overall_info(nickname)** - returns dictionary with overall available public player's info. "nickname" is, well, nickname of person that you are looking for.
Example output: 
`{'playerBanFlags': {'all': [], 'current': []}, 'playerExtra': {'discord_user_id': '0'}, 'playerInfo': {'active': True, 'banExpiration': None, 'banReason': None, 'banned': False, 'base_heads': True, 'gold': True, 'gold_storm': False, 'gold_trenchrun': True, 'old_gold': True, 'regUnixTime': 13132106322, 'registered': '2014-09-02 23:36:02', 'role': 1, 'username': 'example'}, 'playerStatus': {'action': 2, 'lastUpdate': '2011-14-30 05:45:22', 'server': {}}}`

**get_player_info(nickname)** - returns dictionary with main player's info.
Example output:
`{'active': True, 'banExpiration': None, 'banReason': None, 'banned': False, 'base_heads': True, 'gold': True, 'gold_storm': False, 'gold_trenchrun': True, 'old_gold': True, 'regUnixTime': 1315005322, 'registered': '2011-09-07 23:32:08', 'role': 1, 'username': 'example'}`

**get_player_private_info(login, password)** - returns pretty much the same as above, but with additional fields. "login" and "password" are, well, your login and password.
Example output:
`{'active': True, 'banExpiration': None, 'banReason': None, 'banned': False, 'base_heads': True, 'gold': True, 'gold_storm': False, 'gold_trenchrun': False, 'old_gold': True, 'receiveEmails': True, 'regUnixTime': 1434263253, 'registered': '2015-06-11 17:24:13', 'role': 0, 'termsAccepted': True, 'username': 'example'}`

**get_player_private_forum_info(login, password)** - returns dictionary with info regarding forum shenanigans.
Example output:
`{'active': True, 'banExpiration': None, 'banReason': None, 'banned': False, 'email': 'bot@example.com', 'gold': True, 'gold_storm': False, 'gold_trenchrun': False, 'role': 0, 'userID': 127001, 'username': 'example'}`

