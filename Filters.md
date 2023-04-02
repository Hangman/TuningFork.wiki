Filters provide a simple way to filter out high or low frequencies.  
This is what the sound path would look like if both possible filter types were active:  

***

![sound path](https://github.com/Hangman/TuningFork/blob/master/pageBin/sound_path.png)

***

## Direct Filters
To create a filter:
```java
Filter filter = new Filter(1f, 0f);
```
The first parameter is the volume for low frequencies, the second is for high frequencies. If you want to simulate a sound coming through a wall, you could for example apply a filter that has a high value for low frequencies and a low value for the high frequencies. As usual the range for volume parameters is 0 - 1.\
Once created, the filter can be applied to as many sound sources as needed. Though each sound source can only be affected by a single filter. Applying a new filter, removes the old one.
```java
soundSource1.setFilter(filter);
soundSource2.setFilter(filter);
```
When no longer needed, don't forget to dispose the filter:
```java
filter.dispose();
```
**Note:** It is **not** required to keep the filter object alive as long as the sound plays. Once applied, you can dispose the filter and the sound source will still be affected by it.\
So this is legit:
```java
Filter filter = new Filter(0.5f, 1f);
soundSource.setFilter(filter);
filter.dispose();

// when you play the sound source, the filter effect is still present
soundSource.play();
```
### Remove Filter
```java
soundSource.setFilter(null);
```
## Effect Filters
It's also possible to apply a filter to an effect instead of the source directly.
```java
SoundEffect effect = new SoundEffect(EaxReverb.domeSaintPauls());
Filter filter = new Filter(1f, 0.3f);

soundSource.attachEffect(effect, filter);
```