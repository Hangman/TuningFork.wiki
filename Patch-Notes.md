# 1.0.0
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