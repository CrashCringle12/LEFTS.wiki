# ** THIS PAGE WILL BE UPDATED **

We will be using the SM5, specifically v5.1.0-b2 (this might be -b3 by the time UPS comes around. I will let everyone know). You can download this version at https://github.com/stepmania/stepmania/releases/tag/v5.1.0-b2. Instructions for installing on macOS can be found [HERE](https://github.com/dguzek/Simply-Love-SM5/wiki/Installing-StepMania-5.1-beta-on-macOS).
We will be using the latest Simply Love (v5.1.12 at the time of writing); however, there are some tweaks that have been made to better gear it for the public cab experience. Those tweaks can be found here [tweaks](https://github.com/CrashCringle12/Simply-Love-SM5/wiki/Features). The theme is otherwise functionally identical to upstream found [HERE] (https://github.com/Simply-Love/Simply-Love-SM5)
Some of the noteskins available on the machine can can be found here on this repo.
 
If you'd like to configure your copy of SM5.1.0-b2 to be like the machine that will be used during the U.P.S. 5 tournament, you will need to set some values in your Preferences.ini file. The path of your Preferences.ini file depends on what operating system (Windows, macOS, Linux) you are using. More instructions can be found here https://github.com/stepmania/stepmania/wiki/Manually-Changing-Preferenceslocation

Relevant Preferences.ini Values:

    AllowExtraStage=0
    AllowW1=Everywhere
    BGBrightness=1.000000
    BackgroundFitMode=CoverDistort
    CurrentGame=dance
    DisplayAspectRatio=1.777778
    DisplayHeight=1080
    DisplayWidth=1920
    GlobalOffsetSeconds=-0.012000
    InputDebounceTime=0.050000
    LifeDifficultyScale=1.000000
    PadStickSeconds=0.000000
    PercentageScoring=1
    QuirksMode=1
    RandomBackgroundMode=Off
    ShowLyrics=0
    TimingWindowScale=1.000000
    VideoRenderers=opengl
    VisualDelaySeconds=0.000000

If you are intending to run SM5.1.0-b2 on an arcade machine, you may also want to set:

    ArcadeOptionsNavigation=1
    OnlyDedicatedMenuButtons=1

Additionally, if you are writing Lua for your simfile, setting the following values will help you debug your work. You can toggle the error display, flush the log, and perform other useful scripting/debugging tasks from the Themer Menu. You can toggle into the Themer Menu by holding F3 and tapping F6. Each time thereafter, just hold F3 to bring up an overlay of available options:

    IgnoredDialogs=
    ShowThemeErrors=1
 
Finally, some settings that are specific to the Simply Love theme we'll be using are best set through the theme's UI, under Simply Love Options:

    Preferred Style: None
    Default Game Mode: Casual
    TimingWindowAdd: 0.0015
    Allow Players To Fail Set: No
    Number of Continues Allowed: 1
    MusicWheel Style: IIDX
    MusicWheel Scroll Speed: Plaid
    Allow Screen Select Profile: No
    Allow Screen Select Color: No
    Allow Screen Eval Summary: Yes
    Allow Screen Name Entry: Yes
    Allow Screen Game Over: Yes
    Allow Solo: No
    Visual Theme: Arrows
    Rainbow Mode: True

# Tips for Simfile Authors
## Dan made up this pretty sweet Lua guide for SM5 and you should check it out if you plan on working with any this kind of stuff.
- - - - - - - - - - - - - - - - - - - - -