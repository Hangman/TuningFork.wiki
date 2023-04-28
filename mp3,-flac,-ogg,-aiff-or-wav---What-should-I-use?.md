This article exists because many people still rely on mp3. We'll take a look at why using mp3 is not a good idea when you have alternatives, and what advantages or disadvantages the other formats have.

I advise everyone not to use mp3 if you can avoid it. It's still a great format, but unfortunately a bit outdated nowadays and the alternatives simply have fewer problems and win in comparison in file size, quality and decoding speed. Mp3 also adds gaps to the start and the end of each file which makes looping and perfect duration resolution difficult/problematic.

Ogg for example is smaller than mp3 at the same quality and faster to decode. Or the other way around, ogg has a higher quality at the same file size and is faster to decode. Note that we're talking about the decoders included in TuningFork here, so this is not a statement that is true in general.

## Benchmark
Let's take a look at a few benchmark values of the different formats and decoders to then decide which format is particularly well suited for what.
The benchmark sound file includes both noise and a single tone to have a potentially easy and a hard to compress part. The sound is 4 min long and I use a NVMe SSD to load it from, therefore results may differ completely on slower disks. It may not be the most scientific approach, but it should suffice for this test.  
You can run this benchmark on your hardware with `.\gradlew jmh`, it's included in this repository and the results will show up in `core\build\reports\jmh`.

| Format | Quality            | Load Time / CPU Usage | File Size |
|--------|--------------------|-----------------------|-----------|
| wav    | perfect (lossless) | 4 ms/op               | 41.4 MB   |
| aiff   | perfect (lossless) | 7 ms/op               | 41.4 MB   |
| flac   | perfect (lossless) | 37.876 ms/op          | 26.9 MB   |
| ogg    | good (lossy)       | 58.868 ms/op          | 5 MB      |
| mp3    | good (lossy)       | 73.796 ms/op          | 5.49 MB   |

Here you can easily see that Ogg outperforms Mp3 in all respects by a tiny bit, which basically makes it obsolete. Flac offers a nice compromise between file size and decoding speed with lossless compression.
And wav is the undefeated king in terms of file size in the negative sense and loading time in the positive sense. aiff is almost on par with wav but due to Apples decision to write audio samples in little-endian byte order, the decoder needs to convert it to big-endian for OpenAL, so that's where the difference comes from.

![benchmark graph](https://github.com/Hangman/TuningFork/blob/master/pageBin/benchmark_comparison.png)

## Conclusion
A good rule of thumb from my point of view is to take ogg for long sounds like music that is streamed. If the focus is more on quality and file size is less important, flac is a perfect alternative.<br><br>
For everything else, go wav. And again Flac is a good alternative if the focus is more on file size and loading time is less of an issue.