# Auditioning a live part

If you have a MIDI keyboard connected to your computer, or if you are using Processing without a MIDI keyboard, you can play a live part along with your composition.  Simply create an Instrument for the live part (by calling either the `instr` or `percussion` method), and then add the following call to your composition code:

```java
// liveInstr is the Instrument you want to play live
audition(liveInstr);
```

As the composition plays, you can use your MIDI keyboard (or in Processing, the computer keyboard) to play along.  When the program finishes, you should see program output similar to the following:

```
Rhythm rhythm = r(
    s(0.000,2.365,79), s(2.1,0.709,101), s(3.5,0.7,110), s(4.45,0.184,118), s(4.95,0.375,110), s(5.95,1.040,110), s(6.95,0.873,106));
Melody melody = m(
    an(29), an(34), an(32), an(32), an(32), an(32), an(34));
```

You can cut and paste these lines into your composition code.  You will probably want to rename the variables `rhythm` and `melody` to something more descriptive.  Once these lines have been added, you can use the captured Rhythm and Melody to create a Figure that you can add to the composition.

## Using the computer keyboard with Processing

When you run a Processing sketch using FunWithSound, you will see a piano keyboard at the top of the sketch window.  A one-octave range of the keyboard will be highlighted in green: this is the current octave.  If your composition includes an audition instrument, the following keyboard keys will play notes in the current octave.

As a concrete example, here is a Processing sketch that has a simple hi-hat rhythm, and an audition part with a lead synthesizer sound:

```processing
import io.github.daveho.funwithsound.*;

FunWithSound fws = new FunWithSound(this);

class MyComp extends Composer {
  void create() {
    tempo(150, 8);
    
    Instrument drumkit = percussion();
    Instrument synth = instr(95);

    // Create a simple hihat rhythm figure
    Rhythm hihatr = rr(p(0), 1, 8);
    Figure hihatf = pf(hihatr, 42, drumkit);
    
    // play hihats for 8 measures
    add1n(8, hihatf);
    
    // play the synth part live
    audition(synth);
  }
}

MyComp c = new MyComp();

void setup() {
  smooth();
  background(235);
  size(600,200);
  c.create();
}

void draw() {
  textSize(24);
  text("Click to start playback", 160, 130);
}

void mouseClicked() {
  fws.play(c);
}
```

When you run this sketch, you should see a window that looks like this:

[[img/p5keyboard.png]]

You can use the up and down arrow keys to move the current octave up or down.  For example, if you move down one octave, the window will look like this:

[[img/p5keyboard2.png]]

In this sketch, the composition will not start playing until you click the mouse in the window.  Once you do, you can use the following keyboard keys to play notes in the current octave:

[[img/p5keys.png]]

Make sure that you do not have Caps Lock on when you are using the computer keyboard to play notes.

### Limitations

Key presses and releases are currently not detected with 100% accuracy.  In particular, playing chords involving multiple notes is problematic.  Playing simple melodies should work reasonably well.  However, if you have access to a MIDI keyboard, that is a better option.

## What MIDI keyboards can I use?

Any MIDI keyboard that is recognized by your operating system should work fine.  I have had good success with the [Acorn Masterkey 25](http://www.acorn-instruments.com/usb-keyboards/Masterkey-25-Portable-USB-Keyboard) and the [Korg nanoKEY2](http://www.korg.com/us/products/controllers/nanokey2/).