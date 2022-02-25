# Command line options

Command line options are case insensitive. Quotes should not be used to surround options that expect arguments. Numeric arguments that evaluate to zero will often apply a default value. Options are parsed by searching the entire command line string, with each option being independent from the others (i.e. <code><b>-debug</b>complete</code> will also apply `-debug` due to this behavior).

## Options

|Option            |Description|
|:-----------------|:----------|
|`-nosound`        |Mutes all sound and music (except for movies). Functionally disables the following in-game options:<br>`SFX Volume`<br>`Music: ON`<br>`Sound Effects: ON`|
|`-insistOnCD`     |Requires a CD installation (searches for `CDROM:\Data\cd.key`). Due to bugs, this ends up preventing the game from running at all.|
|`-nm`             |*"**N**o texture **m**anagement"*, Disables texture management. Automatically applied if Lego.cfg `TextureUsage*2 <= Free Video Memory`.|
|`-ftm`            |*"**F**orce **t**exture **m**anagement"*, Forces the video card to use all available texture memory and disables in-game dynamic lighting (except for walls). Prevents `-nm` (*"**N**o texture **m**anagement"*) from being automatically applied (but has no effect when `-nm` option is used).|
|`-fvf`            |*"**F**orce **v**ertex **f**og"*, Creates a gradual fog effect while in eye view or shoulder view. (normally "Table" fog is used in place of this setting).|
|`-best`           |*"**Best** fit"*, Skips showing the Mode Selection dialog and automatically chooses the last driver/device, and first screen mode in list.|
|`-window`         |Launches in windowed mode when used with the `-best` option.|
|`-debug`          |Adds the following screen resolutions to the Mode Selection dialog:<br>`800x600 (16 bit)`<br>`1024x768 (16 bit)`|
|`-debugcomplete`  |Enables the following debug keys: (automatically applies `-debug` option)<br><kbd>LCtrl</kbd>+<kbd>D</kbd> "Instantly fails the level."<br><kbd>LCtrl</kbd>+<kbd>S</kbd> "Instantly completes the level."<br><kbd>RCtrl</kbd>+<kbd>S</kbd> "Instantly fails the level with reason, too many crystals stolen."<br><kbd>O</kbd> "Decreases oxygen level." (while held)<br>Note these are also enabled by `AllowDebugKeys` or the `-programmer` option.|
|`-dualmouse`      |Enables separate detection of left and right mouse button presses.|
|`-testercall`     |Lists the Lego.cfg level name next to the real name in the Level Select screen (i.e. "`Driller Night! (Level01)`"), (also applies `-programmer 2` when not specified).|
|`-testlevels`     |Unlocks all levels in Level Select screen (unlocks will not persist in save games).|
|`-cleansaves`     |Wipes all save files.|
|`-showversion`    |Displays the game's version number (V.0.121) in the bottom-right corner of the main menu, level select, and pause menu.|
|`-reduceanimation`|Do not load or play 3D animations with `!` prefix in Lego.cfg (menu rock wipe transition, would support Chief animations if not for a bug).|
|`-reduceflics`    |Do not load or play Overlay/Reward 2D animations with `!` prefix in Lego.cfg.|
|`-reduceimages`   |Do not load or show Bubble/Pointer/Reward 2D images with `!` prefix in Lego.cfg.|
|`-reducepromeshes`|Do not load or render 3D parts with `!` prefix in \*.ae activity files, and do not load high-detail wall meshes. Functionally disables the following in-game options:<br>`Wall Detail: HIGH`|
|`-reducesamples`  |Do not load or play samples with `!` prefix in Lego.cfg.|
|<code>-programmer&nbsp;\[mode\]</code>|Programmer level (defaults to `1` when mode is unspecified or `0`). Enables additional debug features. Higher levels have more drastic effects on game functions. See [Programmer modes](#programmer-modes) for more info.|
|<code>-startlevel&nbsp;&lt;name&gt;</code>|Launches the game directly into a level when Front End is disabled (must use Lego.cfg name format: "Levels::levelName", i.e. "Levels::Level01" for *"Driller Night!"*).|
|<code>-fpslock&nbsp;&lt;rate&gt;</code>|Lock "frame rate", game update loop will always be given the same elapsed time delta (does not affect *rate* of game updates, making the game unplayably fast on modern machines)<br>Value is specified as an integer "frames per second" (where the normal frame rate is considered 25 frames per second).|
|<code>-flags&nbsp;&lt;bitflags&gt;</code>|Enable experimental features that were likely still being tested when the game was due for release. See [Experimental flags](#experimental-flags) for more info.|


<!-- Only one flag remains<br>`32768` "Block fade transitions (0x8000)" (block textures will transition into their new state, only seems to work correctly with `-ftm`, otherwise the transition is delayed and then immediately changes when done)<br>Because no other flags exist, it's easier to specify <code>-flags&nbsp;99999</code> (which includes the above flag in the number).-->


### Shortcut options

Shortcuts created during LRR installation use the following command line options: <sup>\[needs verification\]</sup>

|Shortcut|Options|
|:-------|:-----|
|*(autorun)*|`-best`|
|LEGO Rock Raiders - Enhanced|`-best`|
|LEGO Rock Raiders - Standard|`-best -reducesamples -reduceanimation -reducepromeshes -reduceflics -reduceimages`|

**Note:** Command line options for *(autorun)* are read from the `AutorunParameters` registry value.


### CLGen additional options

The program `CLGen.exe` is used to change the set of additional command line arguments added when running *any* instance of LRR. The following choices are provided as a selection for the user's graphics card.

|Item    |Additional Options|
|:-------|:-----|
|Default |` `   |
|Voodoo2 |`-ftm`|
|Savage3D|`-fvf`|

**Note:** Command line options assigned with `CLGen.exe` are read from the `StandardParameters` registry value.


***


## Programmer modes

Effects of various levels specified by the `-programmer` and `-testercall` options.

Numbers with <code>&ge;</code> will **also** be applied at higher levels. Numbers with <code>=</code> will **only** be applied at this level.

<!-- &#8209; = non-breaking dash -->

|Level        |Name|Description|
|:------------|:---|:----------|
|   =&nbsp;`0`|Off|The `-showversion` option will be properly displayed.|
|&ge;&nbsp;`1`|Basic|Allows skipping intro videos and enables debug keys. Overrides the following Lego.cfg properties:<br>`ShowDebugToolTips TRUE`<br>`AllowDebugKeys TRUE`<br>`AllowEditMode TRUE`|
|&ge;&nbsp;`2`|Quick gameplay|Disables certain non-NERPs failure conditions(?), and preserves game speed in eye view and shoulder view. Unlocks all levels in similar fashion to `-testlevels`.|
|&ge;&nbsp;`3`|No front end|Disable Front End screens, menus, and intro videos. Overrides the following Lego.cfg properties:<br>`DontPlayAvis TRUE`<br>`FrontEnd FALSE`|
|&ge;&nbsp;`4`|No mission|Disables mission start/end briefing, and prevents level failure.|
|&ge;&nbsp;`5`|No&nbsp;auto&#8209;speed|Landslides and other danger events will never reset the game speed. Functionally disables the following in-game options:<br>`Automatic Game Speed: ON`|
|  =&nbsp;`10`|Batch level testing|Immediately ends a level once started, and performs proper memory cleanup on shutdown.<br>**Full effect:** *Loads and tests all levels one after the other. Then performs a full shutdown with proper memory cleanup.*|
|  =&nbsp;`11`|Forget on restart|Clears object recall list when restarting a mission.|


<!--#### About disable front end


**Note:** When the Front End is disable, the game will -->

**Insight:** Programmer modes that disable the Front End are intended to be used with the debug key: <kbd>L</kbd> *"Instantly exits to the level results screen."*, which allows the debugger to quickly cycle to the desired level based on their order of appearance.



## Experimental flags

Optional features that can be enabled with the `-flags` command line argument. Only one remaining flag exists in the release build.

|Flag   |Name|Description|
|:------|:---|:----------|
|`32768`|Block&nbsp;fade|Bock textures will fade-transition into their new state when changed (except roof textures).<br>Only works as intended when used with the `-ftm` (*"**F**orce **t**exture **m**anagement"*) option, otherwise the change is immediate but delayed until the end of the transition time.|

**Tip:** Because no other flags exist, it's easier to remember and specify <code>-flags&nbsp;99999</code> (which includes the above flag in the number).



***


## See also

### External links

* [RRUKB: Command-line parameters](https://kb.rockraidersunited.com/Command-line_parameters#LEGO_Rock_Raiders)
* [RRUKB: Debug mode](https://kb.rockraidersunited.com/Debug_mode)