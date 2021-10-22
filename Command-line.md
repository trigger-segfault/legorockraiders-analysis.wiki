# Command line options

Command line options are case insensitive. Quotes should not be used to surround options that expect arguments. Numeric arguments that evaluate to zero will often apply a default value. Options are parsed by searching the entire command line string, with each option being independent from the others (i.e. <code><b>-debug</b>complete</code> will also apply `-debug` due to this behavior).

|Option|Description|
|:-----|:----------|
|`-nosound`|Disable all sound and music (cannot be changed by in-game options)|
|`-insistOnCD`|Require a CD installation, but this generally ends up preventing the game from running at all|
|`-nm`|*"**N**o texture **m**anagement"*, Disable texture management (automatically applied without option if Lego.cfg `TextureUsage*2 <= Free Video Memory`)|
|`-ftm`|*"**F**orce **t**exture **m**anagement"*, Force texture management (prevents `-nm` from being automatically applied, but has no effect when `-nm` option is used)|
|`-fvf`|*"**F**orce **v**ertex **f**og"*, Creates a gradual fog effect while in eye view or shoulder view (normally "Table" fog is used in place of this setting)|
|`-best`|*"Best fit"*, Skip showing the Mode Selection dialog and choose last driver/device in list, and first screen mode in list|
|`-window`|Launch in windowed mode **only** when used with `-best` option|
|`-debug`|Allow higher screen resolutions/debug functions|
|`-debugcomplete`|Enables extra debug keys (automatically applies `-debug` option)<br><kbd>D</kbd> "Instantly fails the current level."<br><kbd>S</kbd> "Instantly completes the current level."<br><kbd>RCtrl</kbd>+<kbd>S</kbd> "Instantly fails the current level with reason, too many crystals stolen."<br><kbd>O</kbd> "Decreases oxygen level." (hold effect)|
|`-dualmouse`|Enables separate detection of left and right mouse button presses.|
|`-testercall`|Alternative to `-testlevels` with unknown differences in behavior (applies `-programmer 2` when not specified)|
|`-testlevels`|Unlock all levels in Level Select screens (does not affect save game data)|
|`-cleansaves`|Wipes the save files|
|`-showversion`|Displays the game's version number (V.0.121) in the bottom-right corner of the main menu, level select, and pause menu|
|`-reduceanimation`|Do not load or play 3D animations with `!` prefix in Lego.cfg (menu rock wipe transition, would support Chief animations if not for a bug).|
|`-reduceflics`|Do not load or play Overlay/Reward 2D animations with `!` prefix in Lego.cfg|
|`-reduceimages`|Do not load or show Bubble/Pointer/Reward 2D images with `!` prefix in Lego.cfg|
|`-reducepromeshes`|Do not load or render 3D **... todo ...** with `!` prefix in Lego.cfg|
|`-reducesamples`|Do not load or play Samples with `!` prefix in Lego.cfg|
|<code>-programmer&nbsp;\[mode\]</code>|Programmer level (defaults to `1` when mode is unspecified or `0`). Enables additional debug features. Higher levels have more drastic effects on game functions.<br>`1` "Basic" (allows skipping intro videos)<br>`2` "Tester call" (disables **non-NERPs** failure conditions and preserves game speed in eye view and shoulder view)<br>`3` "No front end" (also disables intro videos)<br>`4` (unknown)<br>`5` "Disable auto-game speed" (landslides and such will never reset the game speed to 100%)<br>`10` "Batch level testing" (**exact number**, immediately loads and test all levels one after the other, then performs a full shutdown with proper memory cleanup)<br>`11` "Forget OL on Restart" (**exact number**, clears object recall when restarting a mission)|
|<code>-startlevel&nbsp;&lt;name&gt;</code>|Startup level when Front End is disabled (must use Lego.cfg name format: "Levels::levelName", i.e. "Levels::Level01" for *"Driller Night!"*)|
|<code>-fpslock&nbsp;&lt;frames&gt;</code>|Lock "frame rate", game update loop will always be given the same elapsed time delta (does not affect *rate* of game updates, making the game unplayably fast on modern machines)<br>Value is specified as an integer "frames per second" (where the normal frame rate is considered 25 frames per second)|
|<code>-flags&nbsp;&lt;bitflags&gt;</code>|Enables experimental feature flags. Only one flag remains<br>`32768` "Block fade transitions (0x8000)" (block textures will transition into their new state, only seems to work correctly with `-ftm`, otherwise the transition is delayed and then immediately changes when done)<br>Because no other flags exist, it's easier to specify <code>-flags&nbsp;99999</code> (which includes the above flag in the number)|

## See also

### External links

* [RRUKB: Command-line parameters](https://kb.rockraidersunited.com/Command-line_parameters#LEGO_Rock_Raiders)