Welcome to the obamenu wiki!

Obamenu is the grandfather of creating menus on Openbox.

However, overtime it has languished at version 1.1.7, with no active development. In truth, there has been very little need for development of this little script - yet time has not been kind.

Standards have changed, and the once icon-filled menu has languished. This version will now include the default icons if the other icons are not found.

As .desktop files are also used to control interaction with MIME types, obamenu ends up installing several copies of the same icon. This version attempts to remove such duplicates (with varying success)

It also includes better support for programs that require complex starting paramaters, like GIMP 2.10, which is a flatpack piece of software so wouldn't start using the old obamenu. This has been fixed by a re-working of the process used to create menu items.

This version is still under development, but the Master branch is stable and eminently usable.

## Changes Since 1.1.7

* Fixed missing icons (Icons are now pulled from the default icon pack for unfound icons in most cases)
* Fixed program duplicates (Programs were occasionally showing up as duplicates due to the way in which .desktop files are used to deal with MIME types)
* Fixed missing parameters not being passed to a program, meaning it would fail to start (Eg. Flatpack software such as GIMP 2.10 now starts)
* Added the "Applications" menu for any program that does not have a listed category, so nothing is lost. 
* Configuration is now to be found in ~/.config/openbox/obamenu.ini making configuration much easier for non-technical people. 
* Support for Flatpack software included. 

# Towards Version 2.0

There are a lot of changes that still need to be done to this small script to make it a bit more user-friendly. A lot of the old hacks for obamenu still work, and should be applied to the obamenu.ini file instead. However, if you are needing to use a hack, please instead open a bug on our bugtracker, so that we can ensure that these things are turned into settings, or fixed. 

#ToDo

Here is a list of items already on our todo list for the next version of Obamenu
* More icon configuration
* Adding the possibility of icon removal
* Localisation (adding different languages to the menu)
* Sub-menu sorting alphabetically
* a 'Default' menu that starts whatever 'default' application has been set for things like Web Browser, Email, and terminal and the like. 

#WishList

Here are some of the things that we would like to see in Obamenu in the future

* An (automatic?) favourites menu
* Font/colour/background style
