# Advanced.ini

If this file doesn't exist in main directory, default values will be used.

While editing, please terminate Spectabis process.

## [Renderer]
> timelineFramerate=60

Controls the framerate of all animations. Higher values will eliminate animation stuttering, but will increase resource usage. 
If you have a high refresh rate monitor, I'd increase this value to the refresh-rate.

> BitmapScalingMode=BitmapScalingMode.LowQuality

Fant, Linear, NearestNeighbor, LowQuality, HighQuality, Unspecified

Controls the image quality of loaded game covers. Different values might increase memory usage.

## [Directories]
> pluginDir=C:\some\directory\to\plugin\folder

Specify PCSX2 plugin folder. Execlude the last "\"


## [Input]
> EnableXinput=false

For debugging purposes. XInput is implemented, but doesn't respond to any inputs yet.
