# This page documents how to edit the config for your dashboard.
## How to edit config
To edit your config, press the settings icon at the bottom of your dashboard. A settings dialog is displayed showing all the config for all your dashboard.

### Widgets
Each widget shares more or less the same base config:
* Title
* Colour
* Text Colour
* Title Colour
* Repeat Rate
* Repeat Time
* API Key
* Sleep Times
Depending on the widget, there may be more or less config options.

Some config values require a certain format. For example, the colour setting must be a hexadecimal colour code, which is a `#` followed by six numbers or letters. You can go [here](https://www.google.com/search?q=colour+picker&oq=colour+picker&aqs=chrome..69i57j0l7.1237j0j7&sourceid=chrome&ie=UTF-8) to pick a colour and get a value.

Here's a list of acceptable values for different config types:
* `Title`: Anything you like
* Any setting containing `Colour`: `#` followed by six digits or numbers
* `Repeat Rate`: A number
* `Repeat Time`: One of `seconds`, `minutes`, `hours`, `days`
* `Time`: `HH:mm` for example `6:30pm` would be `18:30`
* `Date`: `dd-mm-yyyy` for example `24/03/2020` would `24-03-2020`
* `Latitude / Longitude`: Latitude followed by longitude for example `53.318218,-1.638367` (this is used for config like the Journey Planner widget, for the `Start Point`, `End Point` and any journey `Stops`

* Any values under `Endpoints` should not be changed as it will cause your dashboard to stop working.