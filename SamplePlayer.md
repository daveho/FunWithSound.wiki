# Sample player reference

The `samplePlayer` Composer method creates a sample player instrument.  Once created, you will need to add samples to the sample player by calling one of the variants of the `addSample` method and specifying the name of the sample, the gain, and (optionally) start and end times.

Here is an example:

```java
String filename = "/home/dhovemey/Samples/torvalds/torvalds-says-linux-noclip.wav";

Instrument sp = samplePlayer();

// Sample 0 is the entire sample from start to finish with a gain of .35
sp.addSample(0, "samples/torvalds-says-linux-noclip.wav", 0.35);

// Sample 1 starts at 3.162 seconds and ends at 3.6 seconds, with a gain of .7
sp.addSample(1, "samples/torvalds-says-linux-noclip.wav", 3162, 3600, 0.7);
```