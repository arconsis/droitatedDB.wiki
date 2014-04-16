First create a new project. Then you need the following configuration in your _build.gradle_ files:

1. Add the Dependency for `com.neenbedankt.gradle.plugins:android-apt` in your top level _build.gradle_ file.

 ```Groovy
buildscript {
  repositories {
    mavenCentral()
    mavenLocal()// Only if you want to use your local maven repo
  }
  dependencies {
    classpath 'com.android.tools.build:gradle:0.8.+'
    classpath 'com.neenbedankt.gradle.plugins:android-apt:1.2+'
  }
}
allprojects {
  repositories {
    mavenCentral()
    mavenLocal()// Only if you want to use your local maven repo
  }
}
 ```

2. Configure the annotation processing in your _app/build.gradle_ file.

 ```Groovy
apply plugin: 'android'
//add the apt plugin
apply plugin: 'android-apt' 
// the normal android section
android { ... } 
// configuration for the annotation prossecor
apt {
   arguments {
     manifest 'your/path/to/manifest/app/src/main/AndroidManifest.xml'
   }
}
// add the datarobot dependencies
dependencies {
  apt 'com.arconsis.android.datarobot:datarobot.processor:X.X.X'
  compile 'com.arconsis.android.datarobot:datarobot.api:X.X.X'
  ... more dependencies
}
 ```

You should find your generated sources in _/app/build/source/apt/debug/your/package/generated/_.