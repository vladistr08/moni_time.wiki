# kivy start

## use \<Widget>\: properties (font_size)

**hello2.py**
```python
from kivy.app import App

class Hello2App(App):
    pass

if __name__ == "__main__":
    Hello2App().run()
```

**hello2.kv**
```yaml
#:kivy 1.0

<Widget>:
    font_size: '50sp'

BoxLayout:
    orientation: 'vertical'
    padding: 10
    spacing: 5
    Button:
        text: 'Hello, Zuza!'
        # font_size: '60sp'

    Button:
        text: 'Hello, Pusha!'

    Button:
        text: 'Hello, Veta!'
```

## Start with big window:

`python hello2.py --size=1000x400`

## Use demo

`kivy-examples/demo/kivycatalog`