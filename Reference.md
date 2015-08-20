# Composer reference

This page documents the methods provided by the Composer class.  It assumes that you are familiar with the basic concepts introduced in the [[Basics]] page.

## Method parameters

In the description of the methods, the following standard parameter names are used.

Parameter | Description
--------- | -----------
patch | An integer specifying a MIDI patch number in the range 1..128
fileName | A string specifying a filename (generally, to specify a soundfont file)
note | An integer specifying a [MIDI note number](http://newt.phys.unsw.edu.au/jw/notes.html)

## Specifying tempo and scale

Method | Description
------ | -----------
tempo(beatsPerMinute, beatsPerMeasure) | Specify the composition's beats per minute (absolute tempo) and beats per measure
major(note) | Use a major scale with the specified note as the root
naturalMinor(note) | Use a natural minor scale with the specified note as the root
harmonicMinor(note) | Use a harmonic minor scale with the specified note as the root
melodicMinor(note) | Use a melodic minor scale with the specified note as the root

## Creating Instruments

The variants of the `instr` and `percussion` methods are used to create Instruments.

Method | Description
------ | -----------
instr(patch) | Create an Instrument from specified MIDI patch using the default Gervill instrument sounds
instr(fileName) | Create an Instrument by loading a soundfont specified by the specified filename, using the soundfont's default instrument
instr(fileName,patch) | Create an Instrument by loading a soundfont specified by the given filename, using specified MIDI patch
percussion() | Create a percussion Instrument using Gervill's default percussion sounds
percussion(fileName) | Create a percussion Instrument by loading a soundfont specified by the given filename

For the methods that load a soundfont, if the soundfont file is not found, the default Gervill instrument sounds are used.

Percussion Instruments work differently than normal Instruments: for a percussion Instrument, note numbers specify different percussion sounds rather than pitches of a single instrument.  See the [GM1 Percussion Keymap](http://www.midi.org/techspecs/gm1sound.php#percussion) for details.

Examples:

```java
String ARACHNO =
  "/home/dhovemey/SoundFonts/arachno/Arachno SoundFont - Version 1.0.sf2";
String M1 =
  "/home/dhovemey/SoundFonts/m1/HS M1 Drums.sf2";

// use built-in Gervill instrument sounds, using patch 12
Instrument vibes = instr(12);

// load a soundfont, using patch 39
Instrument bass = instr(ARACHNO, 39);

// use built-in Gervill percussion sounds
Instrument kick = percussion();

// use percussion sounds from a soundfont
Instrument hihat = percussion(M1);
```