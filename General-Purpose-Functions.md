*This entry contains info regarding general-purpose functions - stuff like api information or game's info. Its unlikely that you'd want to use these, but who knows?*

### General-purpose functions:

**get_api_info()** - returns dictionary with general info about kag's api. 
Example output: 
`{'admins': 'shadlington [shadlington@thd.vg], flieslikeabrick [flieslikeabrick@thd.vg], furai [furai@thd.vg]', 'statusMessage': "Welcome to the KAG API.  This is under heavy development and is not yet intended for public use/consumption.  As features are completed, documentation will be available at https://wiki.kag2d.com/.  Contact any of the admins in the 'admins' list with any questions.", 'version': 'V1'}`

**get_game_info()** - returns dictionary with general info about the game.
Example output:
`{'description': 'KAG is a 2D cooperative war game played with up to 32 players. Play as Knight, Archer or Builder in a large medieval world with physics allowing the construction (and destruction!) of medieval fortresses.', 'developer': 'THD', 'gameID': 1, 'name': "King Arthur's Gold", 'nameFinalised': True, 'nameURL': 'kag'}`

**get_ip()** - returns string with your IP. I honestly have no idea why did they include this, but thats a thing and it exists.
Example output:
`8.8.8.8`