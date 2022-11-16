# Direct Loading
This loading mode will block the main thread until it's done.
## BufferedSoundSources
There's three loaders you can use, one for ogg files, one for wav files and one for flac files.
```java
SoundBuffer wavSound = WaveLoader.load(Gdx.files.internal("sound.wav"));
SoundBuffer oggSound = OggLoader.load(Gdx.files.internal("sound.ogg"));
SoundBuffer flacSound = FlacLoader.load(Gdx.files.internal("sound.flac"));
```
Make sure to dispose sounds when you're done using them.
```java
wavSound.dispose();
oggSound.dispose();
flacSound.dispose();
```
## StreamedSoundSources
It's a bit different for streamed sounds. There's no SoundBuffer you can put into a StreamedSoundSource like it's done with SoundBuffer and BufferedSoundSources. Instead you create a StreamedSoundSource with a FileHandle directly, so the source comes bundled with it's audio data.
```java
StreamedSoundSource soundSource = new StreamedSoundSource(Gdx.files.internal("sound.ogg"));
```
A StreamedSoundSource must be disposed as well, if you don't need it anymore:
```java
soundSource.dispose();
```
# Loading via AssetManager
In case you don't know how to use the libGDX AssetManager, please read this wiki entry first: [AssetManager](https://libgdx.com/wiki/managing-your-assets)\
Asynchronous loading is supported only for SoundBuffer as the other sources are async by nature.\
First, you need to tell the AssetManager about the loader:
```java
assetManager.setLoader(SoundBuffer.class, new SoundBufferLoader(new InternalFileHandleResolver()));
```
Afterwards, you can queue sound files for loading and retrieve SoundBuffers when the AssetManager finished loading:
```java
assetManager.load("sound.wav", SoundBuffer.class);
assetManager.load("sound.ogg", SoundBuffer.class);
assetManager.load("sound.flac", SoundBuffer.class);

// ...

SoundBuffer sound = assetManager.get("sound.wav", SoundBuffer.class);
```
Here's a full example: [AsyncLoadTest](https://github.com/Hangman/TuningFork/blob/master/core/src/test/java/de/pottgames/tuningfork/test/AsyncLoadTest.java)