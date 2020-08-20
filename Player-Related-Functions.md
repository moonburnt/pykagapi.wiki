*This entry contains info regarding player-related functions - stuff that display info about player's bans, last time they were online and so on. Keep in mind that some of these functions are private. Meaning that you can only get some info for your own account (or at least unless you are admin) and only after supplying your in-game login and password*

### Player-related functions:

**get_player_overall_info(nickname)** - returns dictionary with overall available public player's info. Basically every other non-private functions below return different parts of its content. "nickname" is, well, nickname of person that you are looking for.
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

**get_player_status(nickname)** - returns dictionary with info regarding when did last time that player was online and on which server.
Example output:
`{'action': 2, 'lastUpdate': '2020-08-20 02:33:15', 'server': {'serverIPv4Address': '127.0.0.1', 'serverIPv6Address': None, 'serverPort': '10000'}}`

**get_player_banflags(nickname)** - returns dictionary with player's previous and current in-game bans. 
Example output:
`{'all': [], 'current': []}`

**get_player_avatar(nickname, size)** - returns str with link to player's forum avatar. "Size" argument is optional - if not shipped, will look for medium-sized pfp.
Example output:
`https://forum.thd.vg/data/avatars/m/14/14584.jpg`

**get_player_avatars(nickname)** - returns dictionary with player's forum pfps in all available sizes - small, medium and large.
Example output:
`{'large': 'https://forum.kag2d.com/data/avatars/l/14/14584.jpg', 'medium': 'https://forum.kag2d.com/data/avatars/m/14/14584.jpg', 'small': 'https://forum.kag2d.com/data/avatars/s/14/14584.jpg'}`