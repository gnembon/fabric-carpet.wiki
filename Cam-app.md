Since [Carpet 1.4 release for 1.16](https://github.com/gnembon/fabric-carpet/releases), the command to switch between spectator and survival mode (`commandCameraMode`, aka `/s` and `/c`) has been [removed in favour](https://discord.com/channels/211786369951989762/573613501164159016/710168639315247149) of the vanilla gamemode switcher and a Scarpet app (by gnembon). The app is called [cam.sc](https://github.com/gnembon/scarpet/blob/master/programs/survival/cam.sc), and once loaded, you can just type `/cam` to toggle between gamemodes. If "cam" is too long for you, just rename the file to whatever command you want. Maybe `/c`, like the old command?

## Quick install
### Carpet 1.4.38 and above
Download the app by running the command `/script download survival/cam.sc` to automatically download the script from the app store to your world. If you then want to customize the app as [described below](##Customizing), go into `.minecraft/saves/[worldname]/scripts/` and open `cam.sc`with any text editor of your liking.

### Carpet 1.4.37 and below
To get the app, go to [cam's entry in the scarpet repo](https://github.com/gnembon/scarpet/blob/master/programs/survival/cam.sc), click the `raw` button on the right and then `Right click > Save as...`. Then place the app in your world's scripts folder (located at `.minecraft/saves/[worldname]/scripts/`). For the command to always be available in the world, make sure to set the rule `scriptsAutoload` to `true` (with `/carpet setDefault scriptsAutoload true`)

## Customizing
The main advantage of the Scarpet script over the old carpet rule is that the app is fully customizable. By default, it functions as a "fair camera mode", meaning it can't be used to escape death or danger. However, it can be customized to suit your needs: you can remove checks or add your own! Find them below:

<!-- For anyone editing this table, I recommend using https://www.tablesgenerator.com/markdown_tables (do File > Paste table data) -->

| Feature          | Description                                                                                                  | How to disable                                                                                   |
|------------------|--------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| Survival Timeout | The time it will make the player wait before changing their gamemode to spectator. It's 3 seconds by default | In line 8, set `global_survival_timeout=0` (or any other number if you want a different timeout) |
| On Ground Check  | Makes sure that the player is on the ground (not falling) before changing their gamemode                     | Comment (add `//` at the begining) or remove line 13                                             |
| Air check        | Makes sure that the player isn't underwater, drowning or suffocating before changing their gamemode          | Comment or remove line 14 (you can also change the minimum air needed, 300 is all bubbles)       |
| Burning check    | Makes sure that the player isn't burning before changing their gamemode                                      | Comment or remove line 15                                                                        |
| Restore location | Returns the player to the location where they got into spectator when going back to survival                 | See below for a detailed explanation                                                             |

Another of the main features of this app is that the player is placed back at its original location (also preserving motion, angles and potion effects!) when switching back to survival. That feature is not intended to be disabled, but you can do so by commenting or removing lines 126 and 128 (this way you will still preserve the potion effects you had). Doing this, you can use camera mode to travel, if for some reason you want that old & cheaty behaviour. _Note that those line numbers may change in the future, this was written for [this version](https://github.com/gnembon/scarpet/blob/c92037bec09a579a446e2db464df7018aec04272/programs/survival/cam.sc#L126)._

Once you've configured the app the way you like it, save it in your world, and (re)load the app with `/script load cam`. Now you're good to go!

For a more detailed guide on how to install Scarpet apps, you can follow [this one](https://github.com/gnembon/fabric-carpet/wiki/Installing-carpet-scripts-in-your-world). Make sure to enable the `scriptsAutoload` rule, so the app is always loaded and the command always available.

Liking the cam app? You can find other cool apps in the [Scarpet repo](https://github.com/gnembon/scarpet), check them out!

Do you want to contribute to the cam app? You can, it's open source! Feel free to make a PR to the [Scarpet repo](https://github.com/gnembon/scarpet) to suggest your code to it! If you do so, please also edit the line numbers in this page so people don't get lost!