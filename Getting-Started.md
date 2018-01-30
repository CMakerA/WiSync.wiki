# Clone the repo
Run `git clone http://github.com/CMakerA/WiSync.git`, and wait for the download.

Then, enter the directory
# Start Coding
The most simple code you can write is
```python
from UI import *

window = Window(Vector2(700, 500), "New window", Colors.dark_gray)

window.start()
```
This code just imports all the libraries, in the first line: `from UI import *`

Then, it creates a window, with a size of 700 by 500 `Vector2(700, 500)`, with the title `"New Window"` and with a gray background: `Colors.dark_gray`

Finally, the only thing you have to do is to start up the window. Simply run `window.start()`, and the library will do it all for you