# Download the developer files.
First download the developer files from the [Developers releases](https://github.com/CMakerA/WiSync/releases/tag/Developer) branch. Choose the one that is for your device.
After downloading both files, run first `install_dependencies`. And it will download all the dependencies automatically.
**Note that you need to download manually git.**

# Clone the repo
**You need to download git to run any of the first two methods.**
## Method 1
Run the `clone` file that you downloaded in the previous section.
## Method 2
Run `git clone http://github.com/CMakerA/WiSync.git`, and wait for the download.
## Method 3 (No git)
Go to the [Repository](https://github.com/CMakerA/WiSync/releases/tag/Developer), and click the green _"Clone or Download"_ button, on the dropdown, press _"Download ZIP"_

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