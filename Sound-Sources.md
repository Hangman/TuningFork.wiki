## Obtain BufferedSoundSources
```java
BufferedSoundSource soundSource = audio.obtainSource(sound);
```
After you're done using the sound source, you must call "free" on it, in order to release it back to the pool of available sound sources.
```java
soundSource.free();
```
## Create StreamedSoundSources
StreamedSoundSources behave the same like their buffered counterparts but stream audio data from disk.
```java
StreamedSoundSource streamedSoundSource = audio.createStreamedSoundSource(Gdx.files.internal("sound.wav"));
```
When done with using the StreamedSoundSource, don't forget to dispose it.
```java
streamedSoundSource.dispose();
```
## What Can I Do With A Sound Source?
**Here's a full list:**\
This is just to provide an overview. All methods are well documented in javadoc.
* set volume
* set pitch
* play, stop, pause, is paused, is playing
* set relative
* set/get position
* set speed
* make directional
* set direction
* make omni directional
* is directional
* enable attenuation
* disable attenuation
* set/get attenuation factor
* set/get attenuation min distance
* set/get attenuation max distance
* set looping
* get duration
* attachEffect, detachEffect, detachAllEffects

<!-- end of the list -->

**BufferedSoundSources only:**
* free

<!-- end of the list -->

**StreamedSoundSources only:**
* set/get playback position (coming soon for BufferedSoundSources)
* dispose

<!-- end of the list -->