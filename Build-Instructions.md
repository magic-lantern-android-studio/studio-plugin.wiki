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