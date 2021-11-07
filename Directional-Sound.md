Directional sound is a spatial sound that extends in a specified direction. Directionality works on all types of sound sources (BufferedSoundSource, StreamedSound).\
To illustrate, here's a video:\
[![Youtube Video](http://img.youtube.com/vi/jA2BBG8_QNk/0.jpg)](https://youtu.be/jA2BBG8_QNk "TuningFork - Directional Sound Sources")\
## Make It Directional
```java
source.makeDirectional(direction, coneInnerAngle, coneOuterAngle, outOfConeVolume);
```
Sound is emitted from a directional source in a cone shape.
* Within coneInnerAngle the full volume of the source can be heard.
* Outside coneOuterAngle the volume set with outOfConeVolume is heard.
* Between coneInnerAngle (full volume) and coneOuterAngle (coneOutOfVolume) the volume is interpolated.
### Update Direction
Once you made it directional, you can update the direction the source is facing. To also update the cone angles, you can simply call makeDirectional again. That's probably a rare use case, hence there's no extra method for it.
```java
source.setDirection(direction);
```
## Make It Omni-Directional
It's the opposite of directional, so it simply turns off the directionality again.