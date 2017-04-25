This page provides build instructions for the Magic Lantern Android Studio plugin, **studio-plugin**.

# Build Instructions for Android Studio

These instructions may be used for building Android Studio using the IntelliJ Community Edition IDEA using the Ubuntu 14.04 LTS 64-bit host development platform.

## Dependencies

    $ sudo apt-get install git

## Install Google "repo"

To install the Google repo tool, do the following:

    $ mkdir ~/bin
    $ curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
    $ chmod a+x ~/bin/repo
    $ export PATH=~/bin:$PATH

Do not forget to add _~/bin_ permanently to your **PATH** environment variable.

## Set up IntelliJ for developing Android Studio

Download IntelliJ Community Edition from https://www.jetbrains.com/idea/#chooseYourEdition

### Expand Package

    $ tar -xvzf ideaIC-2016.3.4-no-jdk.tar.gz

### Install Package

    $ cd idea-IC-163.12024.16
    $ ./idea.sh

Follow dialog panels presented while running "idea.sh" script. This will install version 2016.3.4 of the IntelliJ IDEA.

## Run IntelliJ

Configure IntelliJ for platform SDKs.

### Add JDK 1.6

* For Ubuntu, downlaod JDK 1.6 from http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase6-419409.html; select version jdk1.6.0_45.
* Install JDK 1.6

        chmod +x jdk-6u45-linux-x64.bin<br>
        ./jdk-6u45-linux-x64.bin<br>
        mv jdk1.6.0_45 /opt/java/jdk1.6.0_45

* In IntelliJ, open "File→Project Structure..."; this brings up "Project Structure" dialog panel. Select "SDKs" under "Platform Settings" located on the left-hand side of the dialog panel.
* Select green "+" in upper left-hand corner to add a new SDK. Select "JDK" from "Add New SDK" drop down menu. Navigate to home of JDK in file browser and select it (i.e. /opt/java/jdk1.6.0_45).
* Add tools.jar from your JDK to the IDEA jdk's classpath. (located in /opt/java/jdk1.6.0_45/lib/tools.jar).
* Rename new SDK from "1.6" to "IDEA jdk".

### Add JDK 1.8

TBD