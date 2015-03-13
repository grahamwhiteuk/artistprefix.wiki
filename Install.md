# Introduction
This documentation explains how to install this plugin into Rhythmbox and activate the plugin after installation.

# User Installation
These instructions allow you to install this plugin for each user separately. If you don't have root access to your installation then you must use these as you cannot perform a system installation. Unless you're installing for many users on the same system it's generally a good idea to follow these instructions anyway. If you're not sure then do a User Installation rather than a System Installation.

You can use your graphical interface to perform the installation but command line instructions are included below too:

* Create the plugins directory if it does not exist
   
    `mkdir -p ~/.gnome2/rhythmbox/plugins`

* Remove the old version of this plugin if one exists

    `rm -rf ~/.gnome2/rhythmbox/plugins/artistprefix`

* Unpack the code into the plugins directory (replace X with the version number)

    `tar -zxvf artistprefix-X.tar.gz`

# System Installation (for experts)
These instructions allow you to install this plugin for all users on your system. You require root access to use this installation method so this is considered an expert installation.

* Locate your Rhythmbox plugins directory (typically /usr/lib/rhythmbox/plugins)
* Unpack the code into this directory

# Activation and Configuration
Start Rhythmbox then go to the Edit menu and select Plugins. Find the Artist Prefix plugin in your list of plugins and tick the box to enable the plugin.

Select the Configure button after activating the plugin to begin setting up the plugin. The plugin will not operate until it has been configured. For more information about configuring the plugin see [Configure](https://github.com/grahamwhiteuk/artistprefix/wiki/Configure).