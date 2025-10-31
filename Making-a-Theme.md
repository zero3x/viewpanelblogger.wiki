# So, you want to make a theme?

## Introduction

Theme making changes every version with the addition of new functions and the removeal of old ones. The most radical change was that of 2.4 where everything on 2.3 was basically rewritten. Now though we try not to remove functions but add to them so that themes that were made for earlier versions will still work with the latest release - they may look a bit odd but they'll work where it matters.

To find out what theme functions are compatible with the version your making the theme for please check our function database.

## Required File Name

Your theme file must be called theme.php and be placed diretly in the .zip file. It should look like this:

MyDesktopEnviroment/theme.zip/theme.php

## Required Variables

At the top of your theme file you must include two variables which define the theme name and theme author. Here they are:

<?php $themename = "THEMENAME HERE"; $themeauthor = "THEMEAUTHOR HERE"; ?>

TBot will scan for these on theme upload and will reject themes that do not have them. View Panel 2.6+ itself as well.

## Required Functions

Your theme must include at least one theme function in theme.php. TBot will scan for at least one and if it doesn't find one it will reject the theme.