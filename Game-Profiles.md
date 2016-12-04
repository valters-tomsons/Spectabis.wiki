In this page, I'll explain how game profiles work and how Spectabis deals with them.

# Game Profile Structure

A game profile is a folder inside _/resources/configs/_.
Name of this folder is the title which will be loaded in Spectabis. So game titles cannot include characters which windows doesn't support for file names.

This folder includes PCSX2 config (.ini) files, a boxart image and spectabis.ini file

# Profile Files
**PCSX2 ini** files are existing files, which are copied from pcsx2 directory or user documents folder.

**Spectabis.ini** controls options that are not part of PCSX2 config files. In this case, it's game's iso file directory and command-line arguments, which Spectabis uses to launch PCSX2.
http://wiki.pcsx2.net/index.php/Command-line_support

**art.jpg** is the box art image which will be loaded in Spectabis.

# Spectabis implementation
First, Spectabis looks for all folders inside _/resources/configs/_. Then it checks, if the folder contains an image file _(art.jpg)_ and _spectabis.ini_.
If these files are found, spectabis creates a tile (single image inside a wrappanel) using the art file and sets the tag to title of the game (name of the folder).

When spectabis wants to do anything with these files or launch a game, it simply checks the tag of clicked image and does the magic.

# Notes

It's no rocket science, but it's simple enough for these profiles to be highly-portable and easily editable by hand. If you're making a similar frontend, I'd suggest using something like this. Maybe I'd use an .xml file instead of .ini.

Only limitation I've found so far is that you can't use certain characters for game titles.