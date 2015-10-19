# Sample player reference

The `samplePlayer` Composer method creates a sample player instrument.  Once created, you will need to add samples to the sample player by calling one of the variants of the `addSample` method and specifying the note number, sample filename, the gain, and (optionally) start and end times.

Here is an example:

```java
// "Hello, this is Linus Torvalds, and I pronounce 'Linux' as 'Linux'"
String filename =
  "/home/dhovemey/Samples/torvalds/torvalds-says-linux-noclip.wav";

Instrument sp = samplePlayer();

// Sample 0 is the entire sample from start to finish with a gain of .35
sp.addSample(0, filename, 0.35);

// Sample 1 starts at 3.162 seconds and ends at 3.6 seconds,
// with a gain of .7.  This is just the word "Linux".
sp.addSample(1, filename, 3162, 3600, 0.7);
```

Samples should be WAV files with a sample rate of 44.1 KHz, and may be either mono or stereo.  [Audacity](http://audacityteam.org/) is very useful for editing samples, converting them to WAV format and adjusting the sample rate, finding ranges of a sample to play back, adding effects and fixing artifacts such as clipping, etc.

Each sample that you add must have a different note number.  You can use any note number in the range 0..127.

Once you have defined a sample player instrument and added some samples to it, you can define rhythms and melodies as usual, and create figures where the sample player is the instrument.

One important consideration when playing samples is that if the sample player is asked to start playing a sample that is already playing, it will terminate the previous request to play the sample, and start playing the sample again from the beginning.  This is useful for creating "stutter" playback patterns.

An example:

```java
Rhythm samp1r = r(p(0));  // play on beat 0
Melody samp1m = m(an(0)); // play sample 0
Figure samp1f = f(samp1r, samp1m, sp);

Rhythm samp2r = rr(p(0), .5, 5); // "stutter" pattern: "Li-Li-Li-Li-Linux"
Melody samp2m = m(an(1),an(1),an(1),an(1),an(1)); // play sample 1 5 times
Figure samp2f = f(samp2r, samp2m, sp);
```