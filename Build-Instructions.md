This page provides build instructions for the Magic Lantern Android Studio plugin, **studio-plugin**. Version 3.4.2 of the Android Studio is the platform we'll be targeting.

These instructions are specifically tailored for version 3.4.2 of the Android Studio. A more general discussion about creating plugins for Android Studio can be found on the wiki, [[Android Plugin Development Overview]].

Table of Contents
=================

- [Build Instructions for Android Studio](#build-instructions-for-android-studio)
  * [Dependencies](#dependencies)
    + [Install Git](#install-git)
    + [Install Google "repo"](#install-google-repo)
    + [Install Java JDK 1.6](#install-java-jdk-16)
  * [Set up IntelliJ for developing Android Studio](#set-up-intellij-for-developing-android-studio)
    + [Expand Package](#expand-package)
    + [Install Package](#install-package)
    + [Run IntelliJ](#run-intellij)
    + [Configure IntelliJ for platform SDKs.](#configure-intellij-for-platform-sdks)
      - [Add JDK 1.6](#add-jdk-16)
      - [Add JDK 1.8](#add-jdk-18)
    + [Download Android Studio Source](#download-android-studio-source)
    + [Open Android Studio Project](#open-android-studio-project)
    + [Run New Android Studio](#run-new-android-studio)
- [How to target version studio-3.4](#how-to-target-version-studio-34)
  * [Run New IntelliJ IDEA](#run-new-intellij-idea)
    + [Add Java SDKs](#add-java-sdks)

# Build Instructions for Android Studio

These instructions may be used for building Android Studio using the IntelliJ Community Edition IDEA using the Ubuntu 14.04 LTS 64-bit host development platform.

## Dependencies
The following dependencies are required:

### Install Git

```
$ sudo apt-get install git
```

### Install Google "repo"

To install the Google repo tool, do the following:

```
$ mkdir ~/bin
$ curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
$ chmod a+x ~/bin/repo
$ export PATH=~/bin:$PATH
```

Do not forget to add _~/bin_ permanently to your **PATH** environment variable.

### Install Java JDK 1.6

The Java JDK 1.6 is required for building Android Studio ([see below](#configure-intellij-for-platform-sdks)). Use the following links to install the JDK 1.6 for their respective platforms:

* [[JDK 1.6 Ubuntu 14.04 Installation]]
* [[JDK 1.6 Mac High Sierra Installation]]

## Set up IntelliJ for developing Android Studio

Download IntelliJ Community Edition from https://www.jetbrains.com/idea/download/other.html. The version of IntelliJ CE should be 2018.3.6.

### Expand Package

```
$ tar -xvzf ideaIC-2018.3.6-no-jdk.tar.gz
```

### Install Package

Installation instructions can be found in the _Install-Linux-tar.txt_ file. Essentially,

```
$ cd idea-IC-183.6156.11/bin
$ ./idea.sh
```

Follow dialog panels presented while running "idea.sh" script. This will install version 2018.3.6 of the IntelliJ IDEA.

### Run IntelliJ

Use the _"idea-IC-183.6156.11/bin/idea.sh"_ script to execute the IDE.

### Configure IntelliJ for platform SDKs

According to [Android Studio Project Site](http://tools.android.com/build/studio), the build requires JDK 1.6.

#### Add JDK 1.6

* Make sure that the Java JDK 1.6 has been installed (see [above instructions](#install-java-jdk-16)).
* In IntelliJ, open "File→Project Structure..."; this brings up "Project Structure" dialog panel. Select "SDKs" under "Platform Settings" located on the left-hand side of the dialog panel.
* Select green "+" in upper left-hand corner to add a new SDK. Select "JDK" from "Add New SDK" drop down menu. Navigate to home of JDK in file browser and select it (i.e. /opt/java/jdk1.6.0_45).
* Add tools.jar from your JDK to the IDEA jdk's classpath. (located in /opt/java/jdk1.6.0_45/lib/tools.jar).
* Rename new SDK from "1.6" to "IDEA jdk".

#### Add JDK 1.8

TBD

### Download Android Studio Source

Follow instructions at https://android.googlesource.com/platform/tools/base/+/studio-master-dev/source.md.

```
$ mkdir studio-master-dev
$ cd studio-master-dev
$ repo init -u https://android.googlesource.com/platform/manifest -b studio-master-dev
$ repo sync
```

Android Studio 3.4.2 is based on the tagged source code, **studio-3.4.0**. For release tag studio-3.4.0, use

```
$ mkdir studio-3.4.0
$ cd studio-3.4.0
$ repo init -u https://android.googlesource.com/platform/manifest -b studio-3.4.0
$ repo sync
```

### Open Android Studio Project

In IntelliJ, open the Android Studio project by choosing Open Project and selecting the folder "tools/idea/" under the studio-3.4.0 directory.

> You may get a message indicating a limitation with Inotify. Use these instructions to remove this error condition
> https://confluence.jetbrains.com/display/IDEADEV/Inotify+Watches+Limit

### Run New Android Studio

To run the newly built Android Studio, select "Run 'Android Studio'" from the main Run menu.

When the "Complete Installation" dialog panel pops up, check the "I do not have a previous version of Studio or I do not want to import my settings" selection.

Android Studio will launch and bring up the "Android Studio Setup Wizard". Select "Next". Select "Standard" for "Install Type". Select "Next" in "Verify Settings". Select "Finish". Components will be downloaded (but where???). Select "Finish" from "Downloading Components".

"Welcome to Android Studio" dialog pops up. Use "Start a new Android Studio project" to begin.

# How to target version studio-3.4

This section outlines how to build the IntelliJ Community Edition IDEA such that it matches plugin development for studio-3.4.

1. In the studio-3.4 directory, determine where the AndroidStudioApplicationInfo.xml file is so you can extract the build number.
    ```
    $ find . -name AndroidStudioApplicationInfo.xml
    ```
2. Open the AndroidStudioApplicationInfo.xml file
    ```
    $ less \`find . -name AndroidStudioApplicationInfo.xml\`
    ```
3. Determine branch from AndroidStudioApplicationInfo.xml. Look for an entry like
    ```
    <build number="__BUILD_NUMBER__" date="__BUILD_DATE__" apiVersion="141.178"/>
    ```
    Version appears to be AI-162.2228.14, for studio-2.3
4. Retrieve IntelliJ source (on Github: https://github.com/JetBrains/intellij-community)
    ```
    $ git clone git://git.jetbrains.org/idea/community.git idea
    $ cd idea
    $ git branch -a # Should show remotes/origin/162.2228.14
    $ git checkout 162.2228.14
    ```
    Documentation for IntelliJ download: http://www.jetbrains.org/pages/viewpage.action?pageId=983225
5. Retrieve plugins
    ```
    $ cd idea
    $ ./getPlugins.sh
    $ cd android
    $ git checkout 162.2228.14
    $ cd tools-base
    $ git checkout 162.2228.14
    ```
    Make sure that the android and android/tools-base projects reference the same version as the idea project (162.2228.14)
6. Open project<br>
Use IntelliJ Community Edition 2016.3.4 to open idea project (just navigate to "idea" directory that was used to clone the source).
7. Fix Kotlin plugin issue: Change the Kotlin version requirements.<br>
Use File->Settings->"Build, Execution, Deployment"->"Required Plugins" to show the list of project plugins. Double-click on the Kotlin plugin to bring up dialog panel  for setting the version. In the "Maximum version" field, change to "1.1.1-release-IJ2016.3-1".  Select "Ok". Then select "OK" again to apply the changes.
8. Fix apple.awt.CImage issue (see https://intellij-support.jetbrains.com/hc/en-us/community/posts/115000002144-Unable-to-build-community-eddition-master-branch).
9. Disable 'Use compiler from module target JDK' option in File->Settings->"Build, Execution, Deployment"->Compiler->"Java Compiler".<br>
From main menu, select "Build->Rebuild Project"

## Run New IntelliJ IDEA

To run the newly built IDEA, select "Run IDEA'" from the main Run menu.

### Add Java SDKs

TBD - describe how to add JDK 1.6
TBD - describe how to add JDK 1.8
TBD - describe how to add "IDE jdk"