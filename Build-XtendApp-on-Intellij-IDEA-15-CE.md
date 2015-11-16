Update 12 nov 2015

How to build [XtendApp](https://github.com/tobykurien/XtendApp) for Intellij IDEA 15 CE
---------------------------------------------------------------------------------------

**Gradle command-line**

* Build apks with gradle (i.e. `sh ./gradlew clean build`). Due to a bug with the gradle-android-xtend plugin you have do this twice, e.g. `sh ./gradlew clean build && sh ./gradlew build`

**Intellij IDEA 15 CE + Android deps**

* To make the project build with Intellij, you need to import v7-{appcompat, design, recyclerview} (design depends on recyclerview) jars, and the corresponding source module of appcompat, design, recycleview to the XtendApp for the styles.xml dependency on supportlib v7 base theme (like we used to do in Eclipse), pre-aar. Mental note: let's do this later with aar files.

**Xtend plug-in**

* Mark the `xtend-gen` path as _sources root_. All the xtend source files are transpiling and importing, including the ones using active annotations.

