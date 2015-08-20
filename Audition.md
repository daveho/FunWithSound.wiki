# Auditioning a live part

If you have a MIDI keyboard connected to your computer, you can play a live part along with your composition.  Simply create an Instrument for the live part (by calling either the `instr` or `percussion` methods), and then add the following call to your composition code:

```java
audition(liveInstr); // where liveInstr is the instrument you want to play live
```

As the composition plays, you can use the MIDI keyboard to play along.  When the program finishes, you should see program output similar to the following:

```
Rhythm rhythm = r(
    s(0.000,2.365,79), s(2.1,0.709,101), s(3.5,0.7,110), s(4.45,0.184,118), s(4.95,0.375,110), s(5.95,1.040,110), s(6.95,0.873,106));
Melody melody = m(
    an(29), an(34), an(32), an(32), an(32), an(32), an(34));
```

You can cut and paste these lines into your composition code.  You will probably want to rename the variables `rhythm` and `melody` to something more descriptive.  Once these lines have been added, you can use the captured Rhythm and Melody to create a Figure that you can add to the composition.

## What MIDI keyboards can I use?

Any MIDI keyboard that is recognized by your operating system should work fine.  I have had good success with the [Acorn Masterkey 25](http://www.acorn-instruments.com/usb-keyboards/Masterkey-25-Portable-USB-Keyboard) and the [Korg nanoKEY2](http://www.korg.com/us/products/controllers/nanokey2/).