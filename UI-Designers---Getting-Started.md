# Start Coding
The most simple code you can write is
```python
from elements import *
from Dimensions import *
from Color import *

window = Window(Vector2(700, 500), "New window", Colors.dark_gray)

window.start()
```
This code just imports all the libraries, in the first line: `from elements import *`

You also have to import the Dimensions class, to use the Vector2, Size and Position classes.

Then, it creates a window, with a size of 700 by 500 `Vector2(700, 500)`, with the title `"New Window"` and with a gray background: `Colors.dark_gray`

Finally, the only thing you have to do is to start up the window. Simply run `window.start()`, and the library will do it all for you.

# UIElement
To create any element of the UI, the method is the same, but you have to change some parameters on the constructor.

To use it, you have to initialize the class. And add it to a window with:
```python
<window>.add(<element>)
```

# Label
The _Label_ class is a child of the UIElement class. The initializer is: `def __init__(self, position: Position, text: str, text_color: Color = Colors.black, font: Font = Fonts.comic_sans)`.

This is the most simple UIElement, as you only have to specify the position and text of the label, and optionally, the text color and the font.

For example:
```python
label = Label(Position(20, 20), "This is a label")
```

A full window example:
```python
from elements import *
from Dimensions import *
from Color import *

window = Window(Vector2(700, 500), "New window", Colors.dark_gray)

label = Label(Position(20, 20), "This is a label")
window.add(label)

window.start()
```

# Button
The _Button_ class is a child of the UIElement class. The initializer is: `def __init__(self, size: Size, position: Position, text: str, theme: UIThemes, font: Font = Font(Fonts.comic_sans.name, 15))`.

For example:
```python
button = Button(Size(100, 35), Position(20, 20), "New Button", UIThemes.light)
```

A full window example:
```python
from elements import *
from Dimensions import *
from Color import *

window = Window(Vector2(700, 500), "New window", Colors.dark_gray)

button = Button(Size(100, 35), Position(10, 10), "New Button", UIThemes.light)
window.add(button)

window.start()
```

# Textbox
The _Textbox_ class is a child of the UIElement class. The initializer is: `def __init__(self, size: Size, position: Position, text: str, font: Font = None, password_char: str = None)`.

For example:
```python
textbox = TextBox(Size(150, 40), Position(10, 10), "textbox")
```

You can set a custom font in the _font_ parameter.

If you want to use the textbox for a password input, you can specify the _password_char_ element.

A full window example:
```python
from elements import *
from Dimensions import *
from Color import *

window = Window(Vector2(700, 500), "New window", Colors.dark_gray)

button = Button(Size(100, 35), Position(10, 10), "New Button", UIThemes.light)
window.add(button)

window.start()
```

# Panel
The _Panel_ class is a child of the UIElement class. The initializer is: `def __init__(self, position: Position, size: Size, background_color: Color)`.

The initializer of this class is pretty simple, it's like creating a rectangle, but it has an extra. You can add elements to it.

To use the self defined colors, you need to import the `Color` library. You can do it with:
```python
from Color import *
```

For example:
```python
panel = Panel(Size(300, 130), Position(10, 10), Colors.red)
```

A full window example:
```python
from elements import *
from Dimensions import *
from Color import *

window = Window(Vector2(700, 500), "New window", Colors.dark_gray)

panel = Panel(Size(300, 130), Position(10, 10), Colors.red)

button = Button(Size(100, 35), Position(10, 10), "New Button", UIThemes.light)
panel.add(button)

window.add(panel)

window.start()
```