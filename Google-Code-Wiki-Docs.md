This is just a copy/paste of the github wiki for now, combined into one page. Yeah, sorry for the horrific length. All of this content is attributed to: Sercan Arslan <arslanserc@gmail.com> 

+ [Introduction](#Introduction)
+ [Extensions in tc-ext-tools](#Extensions in tc-ext-tools)
+ [Source File Name](#Source File Name)
+ [Auto Change Log in tc-ext-tools](#Auto Change Log in tc-ext-tools)
+ [Setting application icons in tc-ext-tools](#Setting application icons in tc-ext-tools)
+ [Patches in tc-ext-tools](#Patches in tc-ext-tools)
+ [VCS Support in tc-ext-tools](#VCS Support in tc-ext-tools)


# Introduction #
tc-ext-tools is a package build system developed for Tiny Core Linux. The main aim of the project is to create a high level, easy and fast package maintenance system for Tiny Core Linux. 
## Design Concepts ##
+ Divide and conquer
       + The package building process is step by step. 
+ Fast packaging
       + A new package can be created in just a few minutes. 
+ Easy package maintenance
       + Updating a package is a simple task of editing just a few lines. 
+ Each package has a source
       + The package source is an archive file or a VCS (Version Control System, i.e svn or git) repository.
       + Multiple source packages are also supported via custom defined build rules. 
+ A package has extensions
       + We refer to a package as the parent of its extensions. 
+ Host the packages at an online vcs repository.
       + Track and save the changes applied to packages with a version control system (svn). 
+ Support for Tiny Core Linux specific features (tce.installed, wbar icon etc.)
       + Add wbar icon or install script without worrying about permissions and ownerships. 
+ Error handling
       + The packager can sort out the problem by tracking the error messages. 

## Installation ##
Check out the latest source code from the svn repository and follow the instructions in INSTALL file.

    svn checkout http://tc-ext-tools.googlecode.com/svn/trunk tc-ext-tools
    cd tc-ext-tools
    cp config.sample .config
    ./install.sh

## Usage ##

### Hello World ###

It is easy to build a package

    svn checkout http://tc-ext-tools.googlecode.com/svn/packages/libdvbpsi
    cd libdvbpsi
    buildit

### Creating a new package ###

+ First add the package with addit

        addit --package=<package> --version=<version> --extensions="extension1 extension2 ..."

    _Hint:_ version can be a number, "svn" or "git".

+ Then edit the files in the package root directory by using your favorite file manager and text editor. 

+ Most important variables that you need to specify in the common file are SOURCE, and BUILD_DEPENDS. You also need to define configure, compile, install, and rules functions in the package build file. 

    _Note:_ The rules function is placed in the build file to give complete control to the user for defining the package build rules.

    _Hint:_ SOURCE can be the direct link to a tarball or the url of an svn or git repository.

+ Then you can execute buildit in the package root directory to build the package with the rules defined in the build file.

        buildit

+ When creating a package for the first time you better advance step by step.

        buildit --clean|--load|--download|--convert|--unpack|--patch|--configure|--compile|--install|--split|--strip|--create|--generate|--check|--test|--package|--encrypt|--print|--help

+ There is also custom build function support which can be used for defining custom build rules.

        buildit --custom <function>

    _Hint:_ You need to define build_\<function\> in the package build file.

+ If you want to see configure, compile, install output messages.

        buildit --print configure|compile|install

+ If an error occurs or you want to see low level messages.

        buildit --print message

### See other available packages for more usage examples ###
    svn checkout http://tc-ext-tools.googlecode.com/svn/packages/ tc-ext-tools/packages

## tc-ext-tools shell environment ##

The shell environment is designed to make your life easier by implementing special shell functions such as changing parent's directory to a package's root directory, searching in the package, listing the contents of a package or even browsing and editing the package files.

_Note:_ A reboot or relogin is required for tc-ext-tools shell functions to be available for the first time installation.

### update-tet-database ###

Create a database from the packages located in the packages directory.

    update-tet-database

### tetls ###

List the contents of a package

    tetls <package>

_Hint:_ If <package> is left blank, tetls lists all available packages.

### tetcd ###

Change directory to a package's root

    tetcd <package>

_Hint:_ If <package> is left blank, tetcd changes directory to the packages directory.

###tetfind###

Find files in the package

    tetfind <package> <file>

_Hint:_ If no argument is given, tetfind finds all the files in the packages directory. If only <file> is left blank, tetfind finds all the files in the package.

###teted###

Edit the files of a package

    teted <package> <file>

_Hint:_ If <file> is left blank, teted lists all the files in the package and asks you which one to edit. If a file name is specified it searches for the files with the name in the package, and if more than one file is found with the same name it asks you which one to edit. If the search matches only one file it opens the file for you to edit.

###tetbrowse###

Browse the package in your file manager

    tetbrowse <package>

_Hint:_ If the package is not specified, tetbrowse opens the tc-ext-tools packages directory.

###tetinfo###

Show info about the package

    tetinfo <package>

_Hint:_ You must specify the package name.

###tetwww###

Open the package site in your web browser

    tetwww <package>

_Hint:_ You must specify the package name. 

---
# Extensions in tc-ext-tools #

In package root file system extensions are located under the extensions directory. Any extension that has the **install** file will be treated as an extension to be created.

## Package files list ##

The list of all files in the package. It is located under the package root extensions directory. Use this list to prepare extension install files.

    extensions/list

## Extension files to edit ##

    common
    dep
    install
    tce.installed

###common###

By default extensions are named after the directory names in package root extensions folder. If you wish to change the name then set **NAME** in the extension's **common** file

    NAME=EXTENSION_NAME

Also you can override extension info variables in extension's **common** file such as DESCRIPTION, COMMENTS etc.

tc-ext-tools automatically append strings to specific extensions' description such as -dev, -locale, -doc however you can always override these varibles using extension's **common** file

###dep###

This is the dependecies list of the extension. Remember you can comment out any line with the # operator.

###install###

This is one of the best features of tc-ext-tools. Just like in a debian package you can set this file similarly to install files which will go into your extension.

To exclude files or directories use x- operator

    path/to/include
    x-path/to/exclude

See the package files list under the extensions directory

###tce.installed###

This is the script that is executed when the extension is loaded. Don't worry about permissions they will be set by tc-ext-tools. 

---
# Source File Name #

Name of a source file is determined simply by cutting the variable with "##*/".

    SOURCE="http://download.videolan.org/pub/videolan/vlc/2.0.3/vlc-2.0.3.tar.xz"

In this case source file name would be vlc-2.0.3.tar.xz but in some cases the link is redirection so you need to define source file name explicitly by using "->" operator such as in this example given below.

    SOURCE="http://minidlna.cvs.sourceforge.net/viewvc/minidlna/?view=tar->$PACKAGE-$VERSION.tar.gz"

---
# Auto Change Log in tc-ext-tools #

It is the CHANGELOG variable in package **common** or extension **common** file which have the highest priority. So you can still suppress this auto change-log feature by setting this variable in one of the common files.

Priority order of files: extension info from repo < package common < extension common

So any variable that is defined in package common will override the one from info.

If you want to use auto change-log feature then simply delete CHANGELOG or equalize CHANGELOG="---" (recommended) or CHANGELOG=""

---
# Setting application icons in tc-ext-tools #

To set a wbar icon for any extension set ICON in extension's **common** file (create one if it does not exist)

    ICON=/full/path/to/icon

If the desktop file name is not same as the extension and/or it is not located in `share/applications` then you must set DESKTOP also

    DESKTOP=/full/path/to/desktop

---
# Patches in tc-ext-tools #

Any patch placed under `src/patches` directory will be applied by patchit.

If you need patches to be applied in an order then put a file called **series** in the patches directory and add the patch files in the order you want them to be applied. 

---
# VCS Support in tc-ext-tools #

Version Control Systems (VCS) supported by tc-ext-tools

##svn##

Set SOURCE in package common

    SOURCE="svn::REPOSITORY_URL"

Example:

    SOURCE="svn::http://tc-ext-tools.googlecode.com/svn/trunk/"

The download tool will check out the head revision however if you wish an older revision set SVN_FLAGS

    SVN_FLAGS="-r<REV>"

##git##

Set SOURCE in package common

    SOURCE="git::REPOSITORY_URL"

Example:

    SOURCE="git::https://github.com/chazzam/tc-ext-tools.git"

The download tool will check out the master branch however if you wish another branch set GIT_FLAGS

    GIT_FLAGS="-b<BRANCH>"

##hg (mercurial)##

Set SOURCE in package common

    SOURCE="hg::REPOSITORY_URL"

The download tool will check out the head revision however if you wish an older revision set HG_FLAGS

    HG_FLAGS="-r<REV>"

##bzr (bazaar)##

Set SOURCE in package common

    SOURCE="bzr::REPOSITORY_URL"

The download tool will check out the head revision however if you wish an older revision set BZR_FLAGS

    BZR_FLAGS="-r<REV>"