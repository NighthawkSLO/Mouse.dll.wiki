### Options

* The plugin executes bangs when a mouse event happens. There are currently three action types:
    * **`ClickAction`** and **`ReleaseAction`** get executed when the left mouse button is pressed or released.
    * **`DragAction`** gets executed when the left mouse button is pressed and the mouse moves.

* All actions substitute temporary variables `$MouseX$` and `$MouseY$` with the mouse coordinates
    * **`RelativeToSkin`** can be set to `0` to make the monitor's top-left corner the `0,0` coordinate, instead of the skin's top-left corner.

* These bangs are called irregardless of what the skin `Update` is set to, removing the need for a fast update to provide accurate values.


#### Example skin
```ini
[Rainmeter]
Update=-1
BackgroundMode=2
SolidColor=000000

[mSlider]
Measure=Plugin
Plugin=Slider.dll
ClickAction=[!SetOption Text Text "$mouseX$, $mouseY$"][!UpdateMeter Text][!Redraw]
DragAction=[!SetOption Text Text "$mouseX$, $mouseY$"][!UpdateMeter Text][!Redraw]
ReleaseAction=[!SetOption Text Text "$mouseX$, $mouseY$"][!UpdateMeter Text][!Redraw]
RelativeToSkin=1

[Text]
Meter=STRING
X=50
Y=20
W=100
H=40
FontFace=Consolas
AntiAlias=1
StringAlign=CenterCenter
FontColor=FFFFFF
Text=0, 0
```