The main entry point and utility class.
# Initialization
Before any function of TuningFork can be called, the Audio class must be initialized. Only one Audio instance may exist at any time.
## Unsafe Inits
These initialization methods won't throw any exception, you'll need to take care of error handling yourself. The returned Audio instance is null in case of initialization failure.
### Default Configuration
```java
Audio audio = Audio.init();
```
### Custom Configuration
```java
AudioConfig config = new AudioConfig();
config.setDistanceAttenuationModel(DistanceAttenuationModel.INVERSE_DISTANCE);
config.setIdleTasks(numberOfIdleTasks); 
config.setSimultaneousSources(numberOfSimultaneousSources);
config.setLogger(new YourLogger());
config.getDeviceConfig().deviceSpecifier = "yourAudioDevice";
Audio audio = Audio.init(config);
```
## Safe Inits
These initialization methods throw exceptions. It's a matter of taste how you want to deal with errors. Therefore you can freely choose between the safe and unsafe inits.
### Default Configuration
```java
try {
    audio = Audio.initSafe();
} catch (OpenDeviceException e) {
    // handle exception
} catch (UnsupportedAudioDeviceException e) {
    // handle exception
}
```
### Custom Configuration
```java
AudioConfig config = new AudioConfig();
config.setDistanceAttenuationModel(DistanceAttenuationModel.INVERSE_DISTANCE);
config.setIdleTasks(numberOfIdleTasks); 
config.setSimultaneousSources(numberOfSimultaneousSources);
config.setLogger(new YourLogger());
config.getDeviceConfig().deviceSpecifier = "yourAudioDevice";
try {
    audio = Audio.initSafe(config);
} catch (OpenDeviceException e) {
    // handle exception
} catch (UnsupportedAudioDeviceException e) {
    // handle exception
}
```
# Attenuation
Acoustic attenuation is a measure of the energy loss of sound propagation in media. The farther the listener is from the sound source, the quieter it appears. How attenuation is calculated can be changed.
### Changing The Attenuation Model
Changing the attenuation model will take effect immediately, it also overwrites the current default values for the attenuation factor as well as the min and max attenuation distance. However, obtained audio sources and existing StreamedSoundSources stay unaffected by these new default values.
```java
audio.setDistanceAttenuationModel(DistanceAttenuationModel.INVERSE_DISTANCE)
```
### Setting The Min & Max Distance
The min distance value defines how far away the listener must be from the sound source for the attenuation to kick in.
```java
audio.setDefaultAttenuationMinDistance(1f);
```
The max distance value defines how far away the listener must be from the sound source for the attenuation to stop. With almost all DistanceAttenuationModels this does not mean that the sound is no longer audible from there on. The volume of the sound merely remains the same. With the linear model, however, it means that the sound is no longer audible.
```java
audio.setDefaultAttenuationMaxDistance(100f);
```
### The Attenuation Factor
This factor determines how slowly or how quickly the sound source loses volume as the listener moves away from the source. A factor of 0.5 reduces the volume loss by half. With a factor of 2, the source loses volume twice as fast.
```java
audio.setDefaultAttenuationFactor(0.5f);
```
# Master Volume
A general volume value that affects all sound sources and is therefore global.\
Range: 0.0 - 1.0
```java
audio.setMasterVolume(1f);
```
# Doppler Effect
Changing the doppler factor exaggerates or deemphasizes the doppler effect. Physically accurate doppler calculation might not give the desired result, so changing this to your needs is fine. The default doppler factor is 1. Values < 0 are ignored, 0 turns the doppler effect off, values greater than 1 will increase the strength of the doppler effect.
```java
audio.setDopplerFactor(1f);
```
# Obtain BufferedSoundSources
In order to manipulate a sound while playing, you must obtain a sound source instance first.
```java
BufferedSoundSource mySource = audio.obtainSource(sound);

// now you can call whatever you need on the sound source
mySource.setRelative(true);
mySource.setVolume(0.5f);
mySource.play();
...
```
After you're done using the sound source, you must call "free" on it, in order to release it back to the pool of available sound sources.
```java
mySource.free();
```
# Controlling All Sounds
Audio offers methods to stop, pause and resume all sound sources (except PcmSoundSources) at once. This can be helpful if you want to switch to a pause mode, for example. Resume will only make sound sources play again, that were paused earlier.
```java
audio.stopAll();
audio.pauseAll();
audio.resumeAll();
```
There are also methods to stop, pause or resume only buffered or streamed sound sources.
```java
audio.stopAllStreamedSources();
audio.stopAllBufferedSources();

audio.pauseAllStreamedSources();
audio.pauseAllBufferedSources();

audio.resumeAllStreamedSources();
audio.resumeAllBufferedSources();
```
# Fire & Forget
Fire & Forget sounds are sounds you want to play but not modify while they play. Audio offers a wide range of methods to play those sounds.\
**Reminder:** Stereo sounds ignore spatiality. Use Mono sounds to call play3D methods.
```java
// available 2D sound playback methods
audio.play(sound);
audio.play(sound, filter);
audio.play(sound, effect);
audio.play(sound, volume);
audio.play(sound, volume, filter);
audio.play(sound, volume, effect);
audio.play(sound, volume, pitch);
audio.play(sound, volume, pitch, filter);
audio.play(sound, volume, pitch, pan);
audio.play(sound, volume, pitch, pan, effect);

// available 3D sound playback methods
audio.play3D(sound, position);
audio.play3D(sound, position, filter);
audio.play3D(sound, position, effect);
audio.play3D(sound, position, filter, effect);
audio.play3D(sound, volume, position);
audio.play3D(sound, volume, position, filter);
audio.play3D(sound, volume, position, effect);
audio.play3D(sound, volume, pitch, position);
audio.play3D(sound, volume, pitch, position, effect);
```
# Create StreamedSoundSources
StreamedSoundSources behave the same like their buffered counterparts but stream audio data from disk.
```java
StreamedSoundSource sound = new StreamedSoundSource(Gdx.files.internal("mySound.wav"));
```
When done with using the StreamedSoundSource, don't forget to dispose it.
```java
sound.dispose();
```
# Disposal
If you want to shutdown TuningFork, you have to call dispose() on Audio. Note that you should have all sound resources disposed before calling dispose on audio.
```java
// clean up resources first
mySoundBuffer.dispose();
myStreamedSoundSource.dispose();
...

// finally close TuningFork
audio.dispose();
```