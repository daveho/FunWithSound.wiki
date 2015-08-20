# Introduction

FunWithSound is a library that makes it easy to create music compositions using Java or [Processing](https://processing.org/).  The idea is that the Java or Processing program creates a composition consisting of rhythms and melodies, and the library plays the composition using the [Gervill](https://java.net/projects/gervill/pages/Home) software synthesizer.

The main user-visible component of the library is the Composer class, which provides methods to create the elements of the composition.  These methods form a simple domain-specific language for music composition.

This page provides an overview of FunWithSound, and provides some example code.  See the [[Reference]] page for more details on the composition methods provided by FunWithSound.

# Basics

Each composition has a tempo and a scale.  The tempo specifies the composition's number of beats per minute and number of beats per measure.  The scale specifies a starting note and a scale type (major, natural minor, harmonic minor, or melodic minor.)

The main elements of a FunWithSound composition are Rhythm, Melody, Instrument, and Figure.

A Rhythm is a sequence of Strikes.  Each Strike specifies a beat number, a duration, and (optionally) a velocity.  The beat number is relative to the start of a measure, and specifies when the strike starts.  The duration specifies how long the strike lasts.  The velocity specifies how forcefully the played note is struck (higher velocity means a louder note.)

A Melody is a sequence of Chords.  Each Chord consists of one or more notes.  Notes are generally selected from the composition's scale, but could also indicate absolute pitches.

An Instrument represents a synthesized musical instrument that will play sounds corresponding to a combination of Rhythm and Melody.  Currently, Instruments are selected from the [GM1 Sound Set](http://www.midi.org/techspecs/gm1sound.php), which is a standard set of instrument sounds supported by MIDI synthesizers.  By default, instruments are rendered using Gervill's built-in "emergency" soundbank.  Optionally, instruments may be loaded from a soundfont (SF2 file).

A Figure combines Rhythm, Melody, and Instrument, specifying that the notes and chords in the Melody are to be played by the Instrument according the the specified Rhythm.

## Why are Rhythm and Melody separate?

Rhythm and Melody are represented separately because there are many situations in which it is convenient to treat them separately.  For example: specifying a rhythm pattern, and then a series of notes, without having to think about them at the same time.  Also, when using a MIDI keyboard to audition parts for the composition, a new figure can be created by playing the melody without the rhythm, and then (as a separate step) "tapping" the correct rhythm (without regard to which notes are played), and then combining the intended melody with the intended rhythm.  Other possibilities include using the same rhythm to play different melodies, or playing the same melody with different rhythms.

# A simple example

FunWithSound programs can be written using Java or Processing.  In either case, the program will consist mainly of the method calls which build the composition, with a small amount of boilerplate code to play the composition.

As an example, here is some code to create a composition with the opening figure of [Wachet auf, ruft uns die Stimme](https://en.wikipedia.org/wiki/Wachet_auf,_ruft_uns_die_Stimme,_BWV_140):

```java
tempo(200, 8);
major(51); //  E flat major

Instrument organ = instr(20);

Rhythm tr = r(
  s(0,2), s(2,1), s(3,1), s(4,1),
  s(6, 2), s(8,2), s(10,2), s(12,2), s(14, 2), s(16,2),
  s(18,1), s(19,1), s(20,1), s(22,2), s(24,2),
  s(26,2), s(28,2)
);
Melody tm = m(
  4, 7, 8, 9,
  9, 8, 10, 9, 4, 3,
  9, 7, 8, 3, 2,
  6, 7
);
Figure tf = f(tr, tm, organ);

add1(tf);
```

Let's analyze this code.

```java
tempo(200, 8);
```

This call sets the tempo of the composition.  The first value, 200, specifies the number of beats per minute.  The second number, 8, specifies the number of beats per measure.

```java
major(51); //  E flat major
```

This call sets the scale of the composition to E flat major.  The value 51 is the [MIDI note number](http://newt.phys.unsw.edu.au/jw/notes.html) for E flat.  Minor scales can also be specified using the methods `naturalMinor`, `harmonicMinor`, and `melodicMinor`.

```java
Instrument organ = instr(20);
```

This line creates an instrument.  The value 20 is the MIDI patch number for church organ in the [GM1 sound set](http://www.midi.org/techspecs/gm1sound.php).  By default, instruments will use the Gervill synthesizer's built-in "emergency" patch set, which is a default set of instrument sounds.  Variations of the `instr` method are available to create instruments loaded from soundfonts.

```java
Rhythm tr = r(
  s(0,2), s(2,1), s(3,1), s(4,1),
  s(6, 2), s(8,2), s(10,2), s(12,2), s(14, 2), s(16,2),
  s(18,1), s(19,1), s(20,1), s(22,2), s(24,2),
  s(26,2), s(28,2)
);
```

This part creates a Rhythm pattern, and assigns it to the variable `tr`.  The `r` method constructs a Rhythm from a sequence of Strikes.  Each strike is specified by a call to the `s` method, which takes two values: a starting beat number, and a duration in beats.  All start beats are relative to the start of a measure.

```java
Melody tm = m(
  4, 7, 8, 9,
  9, 8, 10, 9, 4, 3,
  9, 7, 8, 3, 2,
  6, 7
);
```

This part creates a Melody, and assigns it to the variable `tm`.  A Melody is a sequence of Chords, where each Chord consists of one or more notes.  As a special case, single integer values can be used to specify single notes.  The notes are chosen from the composition's scale: 0 is the root note of the scale, 1 is the note following the root note, etc.  Because scales have seven notes, note number 7 is one octave above the root note.  Negative values are possible: -1 is the note preceding the root note.

```java
Figure tf = f(tr, tm, organ);
```

This part creates a Figure from the Rhythm, Melody, and Instruments previously specified, and assigns it to the variable `tf`.  Figures are the basic playable elements of compositions.

```java
add(tf);
```

This part adds the Figure `tf` to the composition, and advances the current measure counter by the length (in measures) of the Figure or Figures added to the composition.

# Putting together a complete program

The code in the previous section demonstrates the use of the methods provided by the Composer class.  To create a complete program, some boilerplate is needed.

Here is how to create a Java program to play a composition:

```java
import java.io.IOException;

import javax.sound.midi.MidiUnavailableException;

import io.github.daveho.funwithsound.*;

public class WachetAuf extends Composer {
  public void create() {
    // Composition code, as shown above
  }

  public static void main(String[] args) throws MidiUnavailableException, IOException {
    WachetAuf demo = new WachetAuf();
    demo.create();
    Player player = new Player();
    player.setComposition(demo.getComposition());
    player.play();
  }
}
```

Here is how to create a Processing sketch to play a composition:

```processing
import io.github.daveho.funwithsound.*;

FunWithSound fws = new FunWithSound(this);

class WachetAuf extends Composer {
  void create() {
    // Composition code, as shown above
  }
}

WachetAuf c = new WachetAuf();

void setup() {
  size(400,400);
  c.create();
  fws.play(c);
}

void draw() {
}
```

Here are links to the full source code for both programs: [WachetAuf.java](https://github.com/daveho/FunWithSound/blob/master/FunWithSound/demo/io/github/daveho/funwithsound/demo/WachetAuf.java) (Java), [WachetAuf.pde](https://github.com/daveho/FunWithSound/blob/master/FunWithSoundProcessingLib/examples/WachetAuf/WachetAuf.pde) (Processing).

Note that in your own program, you don't need to name the class "WachetAuf".