*Some functions that have no use, because they are like for in-game shenanigans or something. I only implemented them coz they are in api and they works*

**api.get_token(login, password)** - generates token that disappears in like 30 seconds or something. Used by game itself to connect to servers. 
Example output:
`21439h0140fnf0e-09414`

**api.verify_token(username, token)**. Verifies if "token" from function above belongs to account of supplied "username" or not. Returns True if token is valid or False otherwise. Again - its used by game itself, I found no use for this call outside of it. 
Example output:
`True` (I mean - what else did you expect?)