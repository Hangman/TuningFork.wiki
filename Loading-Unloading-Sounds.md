# BufferedSoundSources
There's two loaders you can use, one for ogg files and one for wav files.
```java
SoundBuffer wavSound = WaveLoader.load(Gdx.files.internal("sound.wav"));
SoundBuffer oggSound = OggLoader.load(Gdx.files.internal("sound.ogg"));
```
Make sure to dispose sounds when you're done using them.
```java
wavSound.dispose();
oggSound.dispose();
```
# StreamedSoundSources
It's a bit different for streamed sounds. There's no SoundBuffer you can put into a StreamedSoundSource like it's done with SoundBuffer and BufferedSoundSources. Instead you create a StreamedSoundSource with a FileHandle directly, so the source comes bundled with it's audio data.
```java
StreamedSoundSource soundSource = audio.createStreamedSoundSource(Gdx.files.internal("sound.ogg"));
```
StreamedSoundSources must be disposed as well, if you don't need them anymore:
```java
soundSource.dispose();
```