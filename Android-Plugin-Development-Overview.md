Creating a plugin for [Android Studio](https://developer.android.com/studio) is pretty much the same as [creating a plugin](http://www.jetbrains.org/intellij/sdk/docs/basics/getting_started.html) for [IntelliJ IDEA](https://www.jetbrains.com/idea/), with a few additional steps that are documented here.

# Before Starting

Please read the ["Getting Started"](http://www.jetbrains.org/intellij/sdk/docs/basics/getting_started.html) guide to become familiar with IDEA plugin development. Then follow the steps below.

# Get Android Studio's Source Code

You need [Android Studio's source code](https://android.googlesource.com/platform/tools/base/+/studio-master-dev/source.md) for several reasons. The most important reason is that, by looking into Android Studio's code, you will find out which IDEA git branch Android Studio is using. This branch name will tell you what version of IDEA you need and what branch of IDEA's source to fetch. To ensure that your plugin works well in Android Studio, you must use the same version of IDEA's source code as Android Studio.

In addition, you need Android Studio's source code to navigate through IDEA's source code (sounds strange, isn't it?) Android Studio's source code is basically IDEA's source plus the Android plugin, meaning that you can find any IDEA class or any reference to that class, in Android Studio's source code. On the other hand, IDEA SDK does not contain all of IDEA's plugins (it doesn't contain the android plugin, for example). If you try to open the definition of a class that is not included in the SDK, you'll get the decompiled version instead. 

The downside of this approach is that you may end up working with two IDEA projects simultaneously: one project where you build your plugin and the other project containing Android Studio's code, used for navigating and reading IDEA's source code.