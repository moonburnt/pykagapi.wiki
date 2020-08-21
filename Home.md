## About this library

Pykagapi is python library that communicates with kag's restful api and returns requested data in native python's format. You dont need to translate received data from json - its already supplied as python's dictionaries, lists or strings. And you dont need to know anything about networking - its all already done for you. Just relax and casually write your utilities

## Usage Examples:

Getting link to Vamist's forum avatar:
```python
import pykagapi

api = pykagapi.KAG_API()
print(api.get_player_avatar("Vamist"))
```

Showing the minimap image of selected server:
```python
from pykagapi import KAG_API
from PIL import Image
from io import BytesIO

api = KAG_API()
f = api.get_server_minimap("167.86.69.53", 50302)
imagefile = Image.open(BytesIO(f))
imagefile.show()
```