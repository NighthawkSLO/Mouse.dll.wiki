### Options

* **`MouseButton`** sets the mouse button to track.
    * Valid options are `Left` (default), `Right` and `Middle`

* The plugin executes bangs when a mouse event happens. There are currently five action types:
    * **`ClickAction`** and **`ReleaseAction`** get executed when a mouse button is pressed or released.
    * **`HoldAction`** gets executed when a mouse button is held for a delay
        * **`HoldDelay`** delay in miliseconds for the action - default `300`
    * **`MoveAction`** gets executed when a the mouse moves.
    * **`DragAction`** gets executed when a mouse button is pressed and the mouse moves.

* All actions substitute temporary variables `$MouseX$` and `$MouseY$` with the mouse coordinates
    * **`RelativeToSkin`** can be set to `0` to make the monitor's top-left corner the `0,0` coordinate, instead of the skin's top-left corner.


#### Example skin
```ini
[Rainmeter]
Update=-1
BackgroundMode=2
SolidColor=000000

[mSlider]
Measure=Plugin
Plugin=Slider.dll
MouseButton=Left
ClickAction=[!SetOption Text Text "$mouseX$, $mouseY$"][!UpdateMeter Text][!Redraw]
DragAction=[!SetOption Text Text "$mouseX$, $mouseY$"][!UpdateMeter Text][!Redraw]
ReleaseAction=[!SetOption Text Text "$mouseX$, $mouseY$"][!UpdateMeter Text][!SetOption Text2 Text "not holding"][!UpdateMeter Text2][!Redraw]
HoldAction=[!SetOption Text2 Text "holding"][!UpdateMeter Text2][!Redraw]
HoldDelay=300
RelativeToSkin=1
DynamicVariables=1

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

[Text2]
Meter=STRING
MeterStyle=Text
Y=R
FontSize=8
Text=not holding
```
[download](https://github.com/NighthawkSLO/Slider.dll/raw/master/Skin/SliderExample_2.2.1.38.rmskin)