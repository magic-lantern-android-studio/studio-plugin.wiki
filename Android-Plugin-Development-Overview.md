Creating a plugin for [Android Studio](https://developer.android.com/studio) is pretty much the same as [creating a plugin](http://www.jetbrains.org/intellij/sdk/docs/basics/getting_started.html) for [IntelliJ IDEA](https://www.jetbrains.com/idea/), with a few additional steps that are documented here.

# Before Starting

Please read the ["Getting Started"](http://www.jetbrains.org/intellij/sdk/docs/basics/getting_started.html) guide to become familiar with IDEA plugin development. Then follow the steps below.

# Get Android Studio's Source Code

You need [Android Studio's source code](https://android.googlesource.com/platform/tools/base/+/studio-master-dev/source.md) for several reasons. The most important reason is that, by looking into Android Studio's code, you will find out which IDEA git branch Android Studio is using. This branch name will tell you what version of IDEA you need and what branch of IDEA's source to fetch. To ensure that your plugin works well in Android Studio, you must use the same version of IDEA's source code as Android Studio.

In addition, you need Android Studio's source code to navigate through IDEA's source code (sounds strange, isn't it?) Android Studio's source code is basically IDEA's source plus the Android plugin, meaning that you can find any IDEA class or any reference to that class, in Android Studio's source code. On the other hand, IDEA SDK does not contain all of IDEA's plugins (it doesn't contain the android plugin, for example). If you try to open the definition of a class that is not included in the SDK, you'll get the decompiled version instead. 

The downside of this approach is that you may end up working with two IDEA projects simultaneously: one project where you build your plugin and the other project containing Android Studio's code, used for navigating and reading IDEA's source code.

# Determine the IDEA branch that Android Studio is using

The IDEA branch that the Android Team uses to develop Android Studio is in the file _AndroidStudioApplicationInfo.xml_, in the _adt-branding_ module. Look for this line:

~~~~
<build number="__BUILD_NUMBER__" date="__BUILD_DATE__" apiVersion="141.178"/>
~~~~

The _apiVersion_ attribute has the information you are looking for: the branch is 141 (this is the source code for Android Studio 1.2). With this number you will know

1. The branch to use to download IDEA's source code from JetBrains' [git repositories](http://www.jetbrains.org/pages/viewpage.action?pageId=983225) or [Github](https://github.com/JetBrains/intellij-community)
2. The version of IDEA to download ([this document](http://www.jetbrains.org/intellij/sdk/docs/basics/getting_started/build_number_ranges.html) maps branch names to version/build numbers).

# Download IDEA

You will need IDEA to develop your plugin (the [Community Edition](https://www.jetbrains.com/idea/download/#section=linux) is all you need). Android Studio does not include the wizards for creating a "IntelliJ Platform Plugin" project (in fact, Android Studio only has wizards for creating Android-related projects and artifacts). 

You may be able to open an existing "IntelliJ Platform Plugin" project in Android Studio, but since you already started plugin development in IDEA, I can't find a strong enough reason to switch IDEs.

# Get IDEA's source code that matches the branch Android Studio uses

Now that you know the IDEA branch that Android Studio uses (see step #2), you can get IDEA's source code. This step is documented [here](http://www.jetbrains.org/pages/viewpage.action?pageId=983225).