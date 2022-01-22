# 1.1.0
This version adds features for sound recording. For games, this seems to be primarily relevant for ingame voice. Also in combination with the PcmSoundSource from the 1.0.0 release, cool things are now possible, such as putting sound effects on your own voice in real time.
### Non-breaking changes
* CaptureDevice added<br>
This class allows you to record audio. Check out the related wiki entry: [Recording Audio](https://github.com/Hangman/TuningFork/wiki/Recording-Audio)
### New examples
* [Procedural Sound Test](https://github.com/Hangman/TuningFork/blob/master/core/src/test/java/de/pottgames/tuningfork/test/ProceduralSoundTest.java)
* [Recording Test](https://github.com/Hangman/TuningFork/blob/master/core/src/test/java/de/pottgames/tuningfork/test/CaptureTest.java)
# 1.0.0
<details>
<summary>Click to expand!</summary>

In the last few days I have prepared everything for a 1.0.0 release. At this point the API should be stable enough to call it like that.
### Breaking changes
* **StreamedSoundSource**<br>
Previously you instantiated a StreamedSoundSource by a call to `createStreamedSoundSource(FileHandle)` in the Audio class. This method was removed.<br>
You can create an instance via the constructor now.
```java
StreamedSoundSource source = new StreamedSoundSource(myFileHandle);
```
* **Play method on all sound sources**<br>
Previously, calling `play()` on an already playing BufferedSoundSource also rewinded it, while calling the same on a StreamedSoundSource did nothing. This was never intended and only due to the native behavior of OpenAL Soft, which I haven't noticed until now. The new behavior of TuningFork is the latter, it does nothing on **all** sources.
### Non-breaking changes
* **PcmSoundSource added**<br>
This sound source is fed by raw PCM data to provide low level control over sound.<br>
A few possible applications: creation of live sounds/effects, playback of sounds from other sources (streams over network, microphone inputs, etc.)
* **SoundBuffer constructor visibility changed to public**
### New examples
[PcmSoundSource Test](https://github.com/Hangman/TuningFork/blob/master/core/src/test/java/de/pottgames/tuningfork/test/PcmSoundSourceTest.java)

</details>