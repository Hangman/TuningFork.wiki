For projects created by Liftoff, you only need to do three things.\
\
**Step 1:** Add the version number of TuningFork to your gradle.properties file. It's located in the project's root folder.\
```groovy
tfVersion=master-SNAPSHOT
```
\
**Step 2:** Add the dependency `implementation 'com.github.Hangman:TuningFork:$tfVersion'` to the build.gradle file located in the lwjgl3 subfolder.
```groovy
dependencies {
    ...
    implementation 'com.github.Hangman:TuningFork:$tfVersion'
    ...
}
```
\
**Step 3:** Now click on Gradle refresh in your IDE and you should be ready to code.